# collabtext

A C++20 CRDT engine for two shared sequences: a Unicode text buffer addressed in
UTF-16 code units and an ordered `uint64` list. Both run the same FugueMax
placement code, so text and structure cannot disagree about ordering. Operations
and positions are opaque, versioned values. The engine decides ordering;
authorization, durability, routing and transport policy stay with the consumer.

Package `0.2.0-alpha.5`, capability manifest v17. C++ API/ABI is alpha: pin an
exact commit and rebuild.

```mermaid
flowchart LR
  C["Consumer<br/>canonical log · auth · UI"] --> E["CollabText::Core<br/>CrdtEngine · IdListEngine"]
  E --> O["OpStream<br/>opaque payloads · recovery points"]
  O --> F["FileOpStream<br/>CTDL/1 deliveries · CTRC/1 receipts"]
  F --> S[("Shared folder<br/>Syncthing, Dropbox, USB")]
```

Core needs no Qt, zstd or crypto provider and performs no transport I/O.
`FileTransport` adds a file-backed session; `QtAdapter` and `Widgets` add
optional Qt integration.

## What is actually different

The ordering algorithm is not ours. Production placement is Algorithm 1 of
Weidner and Kleppmann's *The Art of the Fugue* (arXiv 2305.00583) plus the two
FugueMax modifications, checked against an independent model in
`tst_fuguemax_model` and `tst_sequence_differential`. The engineering around it
is where this engine departs from typical libraries.

**One ordering law, two primitives.** `Buffer` stores text runs; `IdList` stores
atomic entries. Both are integrated by the same `SequenceOrder::mint_link` /
`integrate` functions through a shared run interface, so a text insert and a
list insert cannot be ordered differently. This is a type-system guarantee, not
a convention: there is one ordering implementation rather than one per
collection type.

**Positions are artifacts, not offsets.** A position is an immutable token
(`TextBoundary`, `TextAttachment`, `TextMarker`, `ListBoundary`,
`ListElement`) that binds document, stream, primitive and membership epoch,
carries left/right affinity, records the mint causal frontier and holds two
fence identities. Resolution returns a typed offset with `lost_left` /
`lost_right`, or a typed refusal (`history_unavailable`,
`awaiting_state`, wrong scope). Tokens serialize through the library-owned
`CTPT` codec with permanent reader obligations; decoding never mutates document
state and never creates a pin. Yjs relative positions, Loro cursors and
Automerge cursors establish the concept; scope binding, causal coverage and
explicit collapse reporting are stricter than the usual API.

**Undo is a replicated operation.** Undo and redo mint new compensating
operations. An item is visible only while the maximum `undo_count` recorded for
it is even, so concurrent undos from different replicas converge instead of
fighting over a local stack. Selective historical-group compensation lets a
consumer undo one earlier group without rewinding the ones above it. Actor-local
history is persisted separately and restored only after its operations replay;
the engine refuses references outside that replayed history. Local-only undo
managers are the norm; this one is a CRDT participant.

**Refusal is a first-class outcome.** Applying an operation returns `applied`,
`duplicate`, `deferred` with the identity it is waiting for, or `rejected` with
a typed error and no state change. Range checks, Unicode scalar boundaries,
identity validity, scope and counter-interval conflicts are enforced before
mutation. Deferral is bounded (4096 operations / 8 MiB by default), and
overflow is reported, never silently dropped. "Apply bytes, hope" is the usual
CRDT interface.

**Markers are sequence elements.** A typed zero-width marker lives in the text
sequence itself, not in a side table of formatting attributes. Deleting the
surrounding text preserves it; deleting the marker detaches its token; a
compensating undo restores it. Markers share the text ordering, causal stream
and undo semantics, which makes comment and annotation anchors survive
concurrent edits without a second coordination mechanism. Peritext-style
formatting marks solve a related problem; markers as durable sequence identities
with their own operation family (`CTBO/0003`, `CTPT/2`) are less common.

**Allocation evidence is durable.** Counters are reserved as persisted intervals
before use. A terminal counter gap is host-committed evidence (`CTGP/0001`) that
an interval will never be reused, applied like an operation through both
facades. After a device is restored from backup, reuse of its own past interval
is therefore detected and refused instead of silently colliding. Many
actor-plus-counter schemes rely only on counter persistence, which cannot
express that evidence.

**Transport receipts are not reclamation authority.** `OpStream` distinguishes
queued from durable pushes and commits a delivery only at an application
recovery point (`commit`, `retry`, `quarantine`). Receipts are per stream,
epoch and producer. A receipt never authorizes garbage collection, undo
retirement, or membership change; those are separate evidence domains
(`CTDL/1`, `CTRC/1`, membership certificates, pin frontiers). File sync is an
ordinary deployment pattern, but the separation of delivery, application and
reclamation evidence is deliberate and unusually explicit.

**Independent oracles.** The sequence, boundary, marker and counter-gap models
are written independently of the production implementations. Differential tests
compare the two on seeded histories, and fuzz suites cover duplicate delivery,
partition/merge, undo storms and ten-replica chaos. This is verification
discipline, not novelty, but it is why the claims above are testable.

### What this is not

Not a new sequence algorithm, a rich-text formatting CRDT, a nested document
model, or a server. There is no `Map`, `Counter`, register or JSON CRDT; `IdList`
is the only structural primitive and document shape is the consumer's
composition. There is no `move` operation (it is remove plus insert, and the
intent loss is explicit). Physical reclamation, log pruning and epoch
transitions are disabled in the supported adoption profile until the
certification tasks complete. Editing cost is linear in retained runs; no
logarithmic or broadly certified performance claim is made.

## How ordering works

Each inserted run carries one link describing its first element:

| Field | Meaning |
| --- | --- |
| `parent` | Element it hangs from; empty is the document start |
| `side` | `Left` or `Right` child of the parent |
| `right_origin` | Element that followed the insertion point at mint time, tombstones included; empty is the end |

The document is the in-order traversal of the tree these links form: left
children, the node, right children. Right siblings order by *later* right origin
first, then by identity (counter, then actor bytes); left siblings order by
identity. The tree depends only on the set of operations, so every delivery
order produces the same sequence. A local edit mints a link and integrates it
through the same function a peer runs. Splitting a run is a presentation
artifact: the tail derives its link from `link_at(k)` and no tree relation
changes.

Positions resolve through the same structures, which is why a token can report
the boundary it named even after the passage around it was replaced.

## Use the installed library

```sh
cmake -S . -B build-core \
  -DCMAKE_BUILD_TYPE=Release \
  -DCOLLABTEXT_BUILD_QT=OFF \
  -DCOLLABTEXT_BUILD_APPS=OFF \
  -DCOLLABTEXT_BUILD_TESTS=OFF \
  -DCOLLABTEXT_BUILD_FILE_TRANSPORT=OFF \
  -DCMAKE_INSTALL_PREFIX=/tmp/collabtext-install
cmake --build build-core -j 4
cmake --install build-core
```

```cmake
find_package(collabtext CONFIG REQUIRED COMPONENTS core)
target_link_libraries(my_consumer PRIVATE CollabText::Core)
```

| Component | Target | Adds | Dependency |
| --- | --- | --- | --- |
| `core` | `CollabText::Core` | engines, codecs, positions, identity, storage formats | C++20 |
| `file-transport` | `CollabText::FileTransport` | `FileOpStream`, sessions, checkpoints | zstd |
| `qt` | `CollabText::QtAdapter`, `CollabText::Widgets` | presence helper, `QTextDocument` facade, widgets | Qt 6.8 |

Use installed public headers; never add `src/` to a consumer include path. The
essential adoption rules are short: use checked `try_*` methods and inspect
every result, keep callbacks on one owner thread, persist original token bytes,
treat a token as a reference rather than a pin, and commit transport delivery
only after a durable recovery point. Detail:
[docs/USING_VNEXT.md](docs/USING_VNEXT.md) and
[consumer-adoption.md](docs/handoff/consumer-adoption.md).

## Develop and verify

```sh
cmake --preset dev
cmake --build build-dev -j
ctest --test-dir build-dev --output-on-failure

./tools/verify-changed.sh --all --mode debug
./tools/verify-consumer-package.sh --mode release --gate live --components core
```

Debug, Release, leak-enabled ASan/UBSan and relocated installed consumers are
acceptance gates. Empty test selections and unknown verification routes fail.
Benchmarks are opt-in standalone tools, never registered with CTest. Ordering
change policy: spec and independent model before a production algorithm; a
failing test before a fix; correctness before performance.

Read [AGENTS.md](AGENTS.md) first, then the roadmap's
[DIRECTION.md](docs/roadmap/2026-10-reliability/DIRECTION.md).
[TASKS.json](docs/roadmap/2026-10-reliability/TASKS.json) owns exact status;
[EXECUTION.md](docs/roadmap/2026-10-reliability/EXECUTION.md) defines
verification.

## Status

The reliability engine line is merged into `master`, tagged
`collabtext-integration-2026-10-19`. The newest checkpoint tag is
`collabtext-perf-checkpoint-2026-10-30` (`fd3c09e`), two documentation-only
commits behind `master`; the package label and manifest are unchanged from the
integration tag, so no consumer rebuild is required for API reasons. Markoff and
Corbomite track that checkpoint in their own status records. Markoff's recorded
production acceptance (M06) names the earlier `16cc48f` and does not extend to
this candidate.

X05 is complete: replacement and deletion splices cross retained-fragment
boundaries instead of rebuilding whole fragments. Five pinned Release pairs
against `16cc48f` measure 3.8× on the mixed 5-KB/50%-tombstone row (0.263 ratio,
worst pair 0.283), 0.342 at 3 KB and 0.177 at 8 KB, with no-history public rows
between 0.975 and 1.011. The same checkpoint routed 103/103 in Debug, Release
and sanitizer builds. X06 is next. These are per-row measurements, not a broad
performance certification.

Physical collection, log pruning and epoch transitions remain disabled in the
initial adoption profile. C++ ABI remains alpha. Do not infer acceptance from
upstream-shaped fixtures: Wave, Markoff and Corbomite own their adapter and
transaction gates.

## Documentation map

Current contracts:

- [ALPHA_CAPABILITIES.md](libs/collabtext/include/collabtext/ALPHA_CAPABILITIES.md) — installed capabilities, reader obligations, consumer rules
- [vnext-sequence-algorithm.md](docs/specs/vnext-sequence-algorithm.md) §0 — production FugueMax rule
- [vnext-external-position-contract.md](docs/specs/vnext-external-position-contract.md) — W1–W6 position requirements
- [vnext-transport.md](docs/specs/vnext-transport.md) — `OpStream`, delivery tokens, receipts
- [vnext-operation-codec.md](docs/specs/vnext-operation-codec.md) — `CTBO`/`CTLO`/`CTGV`/`CTGP` frames
- [vnext-design-constraints.md](docs/specs/vnext-design-constraints.md) — binding C1–C14 and R1–R10

Historical: `ARCHITECTURE.md`, `CRDT_ENGINE_SPEC.md`, `CRDT_IDLIST_SPEC.md`,
`CRDT_SYNC_SPEC.md` and `CRDT_TRANSPORT_SPEC.md` describe the superseded
locator-era and scalar-ack designs. They are kept for provenance, not as current
guidance.

License: GPL-3.0 ([LICENSE.txt](LICENSE.txt)).
