---
theme: dracula
title: 'Navigational Metadata Redesign'
info: |
  Holistic revisit of ATLAS navigational metadata for Run 4
author: Maciej Szymanski
transition: slide-left
mdc: true
---

# Navigational Metadata Redesign

Holistic revisit for Run 4

<br>

Maciej Szymanski

---
layout: center
class: text-center
---

# Inventory

What navigational metadata structures exist in POOL files today

---

## What's in a POOL file?

Out of 10 containers, only 1 holds physics event data — the rest is navigation and metadata

```
=== DAOD_PHYSLITE.art.pool.root (12 MB, 2012 events) ===
  CollectionTree:      2012 entries, 515 branches  ← physics data
  MetaData:               1 entry,   29 branches  ← physics metadata
  ─────────────────────────────────────────────────────────
  ##Shapes:              39 entries,  2 branches   POOL internal
  ##Links:               96 entries,  2 branches   POOL internal
  ##Params:               4 entries,  2 branches   POOL internal
  POOLContainer:       2012 entries,  2 branches   DataHeader
  POOLContainerForm:      3 entries,  2 branches   DataHeaderForm
  MetaDataHdr:            1 entry,    2 branches   MetaData DH
  MetaDataHdrForm:        1 entry,    2 branches   MetaData DHForm
  POOLCollectionTree:  2012 entries, 14 branches   EventTag
```

Source: [DerivationFrameworkPHYS/test_data23PHYSLITE](https://atlas-art-data.web.cern.ch/atlas-art-data/grid-output/main/Athena/x86_64-el9-gcc14-opt/2026-03-05T2100/DerivationFrameworkPHYS/test_data23PHYSLITE/)

Each must be opened, decompressed, and parsed.

---

## How did we get here?

These structures grew organically over 20+ years

| Layer | Era | Purpose |
|-------|-----|---------|
| [**##Shapes**, **##Links**, **##Params**](https://gitlab.cern.ch/atlas/athena/-/blob/f826bf7e560/Database/APR/StorageSvc/src/DbDatabaseObj.cpp) | ~2003 | POOL persistency internals |
| [**DataHeader** / **DataHeaderForm**](https://gitlab.cern.ch/atlas/athena/-/blob/f826bf7e560/Database/PersistentDataModelTPCnv/PersistentDataModelTPCnv/DataHeader_p6.h) | ~2005 | Per-event table of contents |
| [**EventTag**](https://gitlab.cern.ch/atlas/athena/-/blob/f826bf7e560/Database/AthenaPOOL/OutputStreamAthenaPool/src/EventInfoAttListTool.cxx) | ~2005 | Flat per-event `TTree` for browsing |
| [**EventStreamInfo**](https://gitlab.cern.ch/atlas/athena/-/blob/f826bf7e560/Event/EventInfo/EventInfo/EventStreamInfo.h) | ~2008 | File/stream-level summary (run/LB sets) |
| [**EventFormat**](https://gitlab.cern.ch/atlas/athena/-/blob/f826bf7e560/Event/xAOD/xAODEventFormat/xAODEventFormat/versions/EventFormat_v1.h) | ~2013 | xAOD standalone branch→class map |

Each was added to address a specific need — but without consolidating with what already existed.

---

## **##Shapes**

- Maps each POOL class GUID to its C++ class name and column layout (schema)
- Used by APR to identify the persistent class type when deserializing objects
- Text-serialized container; one entry per C++ class used in the file

[`DbTypeInfo::toString()`](https://gitlab.cern.ch/atlas/athena/-/blob/f826bf7e560/Database/APR/StorageSvc/src/DbTypeInfo.cpp#L218):

```cpp
const std::string DbTypeInfo::toString() const {
  rep = "{ID=" + shapeID().toString() + "}";       // POOL GUID
  rep += "{CL=" + DbReflex::fullTypeName(cls) + "}"; // C++ class name
  sprintf(txt,"{NCOL=%ld}{CNT=%d}", m_columns.size(), m_mult);
  for (auto& col : m_columns) rep += "{COL={" + col->toString() + "}}";
  return rep;
}
```

```bash
python -c "import ROOT; f=ROOT.TFile.Open('myAOD.pool.root'); \
  t=f.Get('##Shapes'); l=t.GetBranch('db_string').GetLeaf('db_string'); \
  [t.GetEntry(i) or print(l.GetValueString()) for i in range(t.GetEntries())]"
```
Example entry:
```
{ID=7BF0F163-B227-434C-86A6-16130E005E6C}{CL=InDet::PixelClusterContainer_p3}
{NCOL=1}{CNT=0}{COL={{NAME=InDet::PixelClusterContainer_p3}
{CLASS=InDet::PixelClusterContainer_p3}{TYP=21}{OPT=0}{OFF=0}{SIZ=0}{CNT=1}}}
```

---

## **##Links**

- Text-serialized Token table; one entry per unique `{file GUID, container path, POOL GUID, technology}` tuple
- Used by APR internally for container enumeration, token lookup by name, and shape lookup by name
- Data is redundant with **DataHeaderForm** — but APR methods (`containers()`, `cntToken()`, `contShape()`) depend on it

```bash
python -c "import ROOT; f=ROOT.TFile.Open('myAOD.pool.root'); \
  t=f.Get('##Links'); l=t.GetBranch('db_string').GetLeaf('db_string'); \
  [t.GetEntry(i) or print(l.GetValueString()) for i in range(t.GetEntries())]"
```
Example entry:
```
[DB=00000000-0000-0000-0000-000000000000]      ← file GUID (zeroed = self-reference)
[CNT=CollectionTree(DataVector<xAOD::TrigMissingET_v1>/HLT_MET_cell)]
[CLID=3EA0678D-5DCA-4BA8-BB29-775CB9A246AC]    ← POOL GUID (128-bit, not Gaudi ClassID)
[TECH=00000203]
```

---

## **DataHeader** + **DataHeaderForm** (persistent)

<style scoped>
table { font-size: 0.65em; }
th, td { padding: 2px 6px; }
</style>

**DataHeader** — per-event record of all DataObjects written by `AthenaOutputStream`. One entry per event in `POOLContainer`.

| Field | What it stores | Example |
|-------|---------------|---------|
| `m_shortElements` | indices into DHForm object records (4 B each) | `[0, 1, 2, 3, ...]` |
| `m_fullElements` | full references for cross-file provenance (16 B) | `{dbIdx=1, objIdx=5, oid2=42}` |
| `m_commonOID2` | event-level OID (which entry in the container) | `7` |
| `m_provenanceSize` | separates current objects from provenance chain | `3` (first 3 are provenance) |
| `m_dhFormToken` | reference to its DataHeaderForm | `[DB=...][CNT=POOLContainerForm...]` |

**DataHeaderForm** — per-file dictionary (one or more entries) shared by all DataHeaders. Stored in `POOLContainerForm`.

| Field | What it stores | Example |
|-------|---------------|---------|
| `m_objRecords` | one per object type: POOL GUID, container, SG key, ClassID | `{guid, "CollectionTree(...)", "Jets", 1234}` |
| `m_objSymLinks` | symlinked ClassIDs per object | `{[40774348, 222376821]}` |
| `m_objHashes` | ElementLink host container hashes per object | `{[0x1a2b3c4d]}` |
| `m_dbRecords` | referenced databases (file GUIDs + technology) | `{fid="A1B2...", tech=0x203}` |
| `m_processTag` | stream tag | `"StreamAOD"` |

- New DHForm entry written only when container set changes (`m_modified` flag)
- `OneDataHeaderForm` mode (new): guarantees a single DHForm per stream, written at end-of-job

---

## **##Params**, **EventStreamInfo**, **EventFormat**, **EventTag**

<style scoped>
table { font-size: 0.75em; }
th, td { padding: 4px 10px; }
p { font-size: 0.72em; }
</style>

| Structure | Granularity | Content | Redundant with |
|-----------|------------|---------|----------------|
| **##Params** | per-file | 4 key-value pairs: `FID`, `PFN`, `POOL_VSN`, `FORMAT_VSN` | **DHForm** (FID) |
| **EventStreamInfo** | per-file | event count, run/LB sets¹, processing tags, item list | **DH** + `xAOD::EventInfo` |
| **EventFormat** | per-file | `{branchName, className², parentName, hash}` per type | **DHForm** (partial) |
| **EventTag** | per-event | Token + EventInfo attributes + `index_ref` | **DH** + `xAOD::EventInfo` |

1. run↔LB associations lost (stored as separate sets)
2. `className` from `IClassIDSvc`, not from ##Shapes; needed for standalone xAOD access (`TEvent`/`REvent`)
3. TAG-based event selection not used in production

---
layout: center
class: text-center
---

# Analysis

Redundancy, storage cost, and reliability concerns

---

## Redundancy matrix

<style scoped>
table { font-size: 0.58em; }
th, td { padding: 2px 5px; }
p, li { font-size: 0.75em; }
</style>

| Information | DHForm | DH only | ##Shapes | ##Links | ##Params | EventTag | ESI | EF | Origin |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|---|
| Gaudi ClassID | **●** | | | | | | ○ | | `CLASS_DEF` macro |
| SG key | **●** | | | | | | ○ | ○ | `CLASS_DEF` macro |
| SG hash | **●** | | | | | | | ○ | `CLASS_DEF` macro |
| C++ class name | | | **●** | | | | | ○ | ROOT reflection |
| POOL GUID | **●** | | ○ | ○ | | | | | ROOT reflection |
| File GUID | **●** | | | ○ | ○ | ○ | | | file creation |
| Container path | **●** | | | ○ | | | | | stream config |
| Technology | **●** | | | ○ | | | | | stream config |
| Per-event OID | | **●** | | | | | | | write position |
| Provenance chain | | **●** | | | | | | | upstream DH |
| Run / LB / SimFlag | | | | | | ○ | ○ | | `xAOD::EventInfo` |
| Event / MC / Weight | | | | | | ○ | | | `xAOD::EventInfo` |

**●** = present &ensp; ○ = redundant copy &ensp; **DH only** = per-event data not in DHForm

- **##Links** is nearly a subset of **DHForm** (same POOL GUID, container, technology)
- **EventFormat** `className` from [`IClassIDSvc`](https://gitlab.cern.ch/atlas/athena/-/blob/f826bf7e560/Event/xAOD/xAODEventFormatCnv/src/EventFormatStreamHelperTool.cxx#L88), not from **##Shapes**

---

## Storage overhead (measurements)

<style scoped>
table { font-size: 0.62em; }
th, td { padding: 2px 6px; }
p, a { font-size: 0.72em; }
</style>

Measured on [ART nightly](https://atlas-art-data.web.cern.ch/atlas-art-data/grid-output/main/Athena/x86_64-el9-gcc14-opt/2026-03-05T2100/) outputs:

| Format | Size | Evts | ##Shapes | ##Links | DH/evt | Nav zip |
|--------|------|------|----------|---------|--------|---------|
| HITS | 21 MB | 50 | 27 | 74 | 495 B | 18 KB (0.08%) |
| ESD (data) | 102 MB | 100 | 171 | 861 | 3,604 B | 106 KB (0.10%) |
| AOD (data) | 457 MB | 1000 | 154 | 655 | 2,738 B | 221 KB (0.05%) |
| DAOD_PHYS (data) | 37 MB | 2012 | 48 | 148 | 711 B | 119 KB (0.31%) |
| DAOD_PHYS (MC) | 38 MB | 1000 | 49 | 591 | 968 B | 117 KB (0.30%) |
| DAOD_PHYSLITE (data) | 12 MB | 2012 | 41 | 98 | 510 B | 108 KB (0.87%) |
| DAOD_PHYSLITE (MC) | 14 MB | 1000 | 45 | 527 | 712 B | 92 KB (0.66%) |
| DAOD_PHYSLITE + trig match | 8 MB | 1000 | 38 | 510 | 2,178 B | 138 KB (1.63%) |

**##Shapes** = class types in file. **DH/evt** = raw DataHeader size per event. **Nav zip** = total compressed size of all navigation containers (##Shapes + ##Links + ##Params + DH + DHForm + MetaDataHdr/Form + EventTag).

Source: [ART nightly tests](https://atlas-art-data.web.cern.ch/atlas-art-data/grid-output/main/Athena/x86_64-el9-gcc14-opt/2026-03-05T2100/)

---

## Storage overhead (scaling)

- **##Links scales with input file count** — each input file's provenance DataHeader carries Tokens with a unique file GUID; `makeLink()` deduplicates by `{DB, CNT, CLID}` hash, so different GUIDs create new entries
- **Simulation**: provenance chain grows with cascade depth (EVGEN→HITS→RDO→ESD→AOD); each step adds upstream **DataHeader** references via [`propagateProvenance()`](https://gitlab.cern.ch/atlas/athena/-/blob/f826bf7e560/Control/AthenaServices/src/AthenaOutputStreamTool.cxx); overlay doubles provenance (signal + background)
- **DataHeaderForm** does **not** scale with events — only with the "shape" of the DataHeader (new entry when containers, hashes, or symlinks change)

---

## Reliability concerns

- **Sync issues** — same information populated by different tools at different times can diverge across structures (e.g. event counts, class names, GUIDs)
- **Hardcoded CLIDs** — [`MetaDataSvc`](https://gitlab.cern.ch/atlas/athena/-/blob/f826bf7e560/Control/AthenaServices/src/MetaDataSvc.cxx#L61) maps 24 class names to CLIDs by hand
- **FID assumption** — [`DbDatabaseObj`](https://gitlab.cern.ch/atlas/athena/-/blob/f826bf7e560/Database/APR/StorageSvc/src/DbDatabaseObj.cpp#L435) assumes last FID is correct after merging

---
layout: center
class: text-center
---

# Toward Run 4

What to change and how

---

## Why revisit now?

- **Maintenance burden** — ~60 source files, ~8,900 LOC, ~42 classes across 7 packages
- **Run 4 opportunity** — store navigation metadata in a simpler, unified form
- **RNTuple transition** — an opportunity to rethink rather than carry forward; new features like [RNTuple attributes](https://indico.cern.ch/event/1488410/contributions/6562809/) (self-contained, self-describing, mergeable metadata) could be leveraged

---

## Single source of truth

<style scoped>
table { font-size: 0.65em; }
li { font-size: 0.82em; }
</style>

- **DataHeaderForm** already contains most of the needed navigation data — extend it with C++ class name + hash into a unified **in-file metadata object**
- Removing `##` containers → output files become pure ROOT files (`CollectionTree` + `MetaData`)

| Structure | Action | Rationale |
|-----------|--------|-----------|
| **##Shapes** | Drop | Derivable from storage backend ([`ISchemaProvider` prototype](https://gitlab.cern.ch/maszyman/athena/-/commit/c3edbf81997a43084d8e45cd9d17a3ab531a8787)) |
| **##Links** | Drop | Redundant with **DataHeaderForm**; `getLink()` unused |
| **##Params** | Drop | 4 static key-value pairs |
| **EventStreamInfo** | Drop | Derived from **DataHeader** + EventInfo |
| **EventFormat** | Keep? | Needed by standalone xAOD access (`TEvent`/`REvent`) |
| **EventTag** | Drop | TAG selection not used in production; `index_ref` in every data container |

---

## ##Shapes derivation prototype

<style scoped>
pre { font-size: 0.62em; }
li { font-size: 0.78em; }
</style>

A [prototype](https://gitlab.cern.ch/maszyman/athena/-/commit/c3edbf81997a43084d8e45cd9d17a3ab531a8787) derives shapes in-memory from RNTuple field descriptors via `ISchemaProvider` — no `##Shapes` TTree needed:

```cpp
// RNTupleSchemaProvider: derive shapes from RNTuple metadata at file open
const auto& descriptor = reader->GetDescriptor();
for (const auto& field : descriptor.GetTopLevelFields()) {
  TypeH typeH = DbReflex::forTypeName(normalizeTypeName(field.GetTypeName()));
  Guid guid = DbReflex::guid(typeH);
  const DbTypeInfo* shape = DbTypeInfo::create(guid);
  m_shapeIdCache[shape->shapeID()] = shape;     // in-memory only
}
```

```cpp
// DbDatabaseObj::objectShape(): query provider first, fall back to ##Shapes
const DbTypeInfo* DbDatabaseObj::objectShape(const Guid& id) {
  if (m_info) {
    ISchemaProvider* provider = m_info->schemaProvider();
    if (provider && provider->canProvideSchema()) {
      const DbTypeInfo* schema = provider->getSchemaByShapeId(id);
      if (schema) return schema;
    }
  }
  ShapeMap::const_iterator i = m_shapeMap.find(id);  // ##Shapes fallback
  if (i != m_shapeMap.end()) return (*i).second;
```

- Backward compatible: TTree files still read `##Shapes`; RNTuple files derive shapes on-the-fly
- Validates that `##Shapes` is **derivable** and can be dropped from the file

---

## Further ideas

<style scoped>
li { font-size: 0.78em; }
</style>

- **Drop EventTag** — TAG-based event selection not used in production; all info already in `xAOD::EventInfo` + **DataHeader**
- **Content-based event addressing** — replace PID-encoded `index_ref` (branch in every data container, added by `RootTreeIndexContainer`) with `{run, event}` keys; eliminates PID collision risk and need for [`checkIndexRefs.py`](https://gitlab.cern.ch/atlas/athena/-/blob/f826bf7e560/Database/APR/RootStorageSvc/scripts/checkIndexRefs.py)
- **Event Table** — per-event index with `{run, event}` keys pointing into Object Registry; written incrementally for crash safety
- **File Summary** — event count, run→LB map, simulation flag; overlaps with `xAOD::FileMetaData` — could extend it rather than create a new structure

---

## Summary

- Navigation metadata grew organically over 20 years — significant redundancy across ~8 structures
- **DataHeaderForm** already contains most needed navigation data; `##Links` is redundant, `##Shapes` is derivable (prototype proven)
- Proposed: extend DHForm into **Object Registry**, add **Event Table** with `{run, event}` keys, extend **FileMetaData** for file-level summary
- `EventFormat` may need to stay for standalone xAOD access
- Output files become pure ROOT: `CollectionTree` + `MetaData`

---

## References

- ATL-SOFT-PROC-2013-020: "Next-Generation Navigational Infrastructure and the ATLAS Event Store" (van Gemmeren, Malon, Nowak, 2013)
- [`Database/APR/StorageSvc/`](https://gitlab.cern.ch/atlas/athena/-/tree/f826bf7e560/Database/APR/StorageSvc) — DbDatabaseObj (**##Shapes**, **##Links**, **##Params**)
- [`Database/PersistentDataModelTPCnv/`](https://gitlab.cern.ch/atlas/athena/-/tree/f826bf7e560/Database/PersistentDataModelTPCnv) — DataHeader_p3–p6, converters
- [`Database/PersistentDataModelAthenaPool/`](https://gitlab.cern.ch/atlas/athena/-/tree/f826bf7e560/Database/PersistentDataModelAthenaPool) — DataHeaderCnv
- [`Event/EventInfo/`](https://gitlab.cern.ch/atlas/athena/-/tree/f826bf7e560/Event/EventInfo) — **EventStreamInfo**
- [`Event/xAOD/xAODEventFormat/`](https://gitlab.cern.ch/atlas/athena/-/tree/f826bf7e560/Event/xAOD/xAODEventFormat) — **EventFormat**
- [Prototype: derive shapes from RNTuple](https://gitlab.cern.ch/maszyman/athena/-/commit/c3edbf81997a43084d8e45cd9d17a3ab531a8787)
- ART tests: [Tier0ChainTests](https://atlas-art-data.web.cern.ch/atlas-art-data/grid-output/main/Athena/x86_64-el9-gcc14-opt/2026-03-05T2100/Tier0ChainTests/), [DerivationFrameworkPHYS](https://atlas-art-data.web.cern.ch/atlas-art-data/grid-output/main/Athena/x86_64-el9-gcc14-opt/2026-03-05T2100/DerivationFrameworkPHYS/), [RNTupleART](https://atlas-art-data.web.cern.ch/atlas-art-data/grid-output/main--dev3LCG/Athena/x86_64-el9-gcc15-opt/2026-02-25T2100/RNTupleART/)

---

## Appendix: Object Registry — detail

<style scoped>
li { font-size: 0.78em; }
</style>

Extends **DataHeaderForm** with `className` (from `IClassIDSvc`) and `hash` (from `DataHeaderElement`). Per entry: `{clid, poolGuid, className, sgKey, containerPath, tech, hash, symLinks}` — see next appendix slide for full struct.

- **Appendable**: deduplicates by `{clid, sgKey}` — new entries only when new object types appear
- **Write**: `MakeObjectRegistry` (`IAthenaOutputTool`) iterates transient DataHeader per event, inserts new entries into ObjectRegistry in MetaDataStore
- **Copy/merge**: `CopyObjectRegistry` (`IMetaDataTool`) merges ObjectRegistry from input files — same pattern as `CopyEventStreamInfo`
- **Read**: `AthenaPoolCnvSvc` reads ObjectRegistry from MetaData TTree, populates shape/link caches (replaces `##Shapes` + `##Links` reading in `DbDatabaseObj`)
- Prototype implemented in `Database/PersistentDataModel` + `OutputStreamAthenaPool`

---

## Appendix: Event Table and File Summary

<style scoped>
li { font-size: 0.78em; }
</style>

**Event Table** — per-event index with content-based keys: `{runNumber, eventNumber, entryIndex, presentObjects[]}`

- **Written incrementally** per event — crash-safe (unlike `OneDataHeaderForm` mode)
- `presentObjects` are indices into ObjectRegistry — compact per-event table of contents
- Replaces PID-encoded `index_ref` with `{run, event}` — merge-safe by construction

**File Summary** — event count, run→LB map, simulation flag

- `xAOD::FileMetaData` already stores overlapping info — could extend it rather than create a separate structure

---

## Appendix: Content-based event addressing

<style scoped>
table { font-size: 0.65em; }
li { font-size: 0.78em; }
</style>

Replace `index_ref` (`getpid() << 32 | offset`, branch in every data container via `RootTreeIndexContainer`) with `{run, event}`:

| | Current (`index_ref`) | Proposed (`{run, event}`) |
|---|---|---|
| Key source | `getpid()` — OS-assigned, wraps | Physics content — immutable |
| Merge safety | PID collision risk | Unique by construction |
| Cross-file refs | Token with file GUID + OID | `{run, event}` — file-independent |
| Random access | Rebuild TTree index on miss | Hash lookup in Event Table |

- Currently PID collisions after merging require post-hoc validation with [`checkIndexRefs.py`](https://gitlab.cern.ch/atlas/athena/-/blob/f826bf7e560/Database/APR/RootStorageSvc/scripts/checkIndexRefs.py) — content-based keys eliminate this
- **MC caveat**: may need MC channel or dataset ID for uniqueness

---

## Appendix: ##Links ≈ DataHeaderForm

**##Links** entry (plain text, readable with ROOT alone):
```python
import ROOT; f = ROOT.TFile.Open("myAOD.pool.root")
links = f.Get("##Links"); leaf = links.GetBranch("db_string").GetLeaf("db_string")
links.GetEntry(5); print(leaf.GetValueString())  # just entry 5 for comparison
```
```
[CNT=CollectionTree(xAOD::JetAuxContainer_v1/AntiKt4EMTopoJetsAux.)]
[CLID=FF777FDA-721C-4756-813C-D589B2636E5D][TECH=00000203]
```

**DataHeaderForm** `ObjRecord` fields (from [`DataHeader_p6.h`](https://gitlab.cern.ch/atlas/athena/-/blob/f826bf7e560/Database/PersistentDataModelTPCnv/PersistentDataModelTPCnv/DataHeader_p6.h#L39)):
```cpp
struct ObjRecord {
   Guid guid;           // ← same as ##Links [CLID=...]  (POOL GUID)
   std::string cont;    // ← same as ##Links [CNT=...]   (container path)
   std::string key;     // ← SG key (not in ##Links)
   unsigned clid;       // ← Gaudi ClassID (not in ##Links)
   long long oid1;      // ← OID (not in ##Links)
};
```

Note: **DataHeaderForm** cannot be read with plain ROOT (needs `libPersistentDataModelTPCnvDict`). Equivalence established from code analysis + matching POOL GUIDs in **##Links** text. [`getLink()`](https://gitlab.cern.ch/atlas/athena/-/blob/f826bf7e560/Database/APR/StorageSvc/src/DbDatabaseObj.cpp#L570) has **zero callers** in the codebase.

---

## Appendix: inspecting POOL file internals

List TTrees, dump **##Shapes** and **##Links** content:

```python
import ROOT; f = ROOT.TFile.Open("myAOD.pool.root")

# List all TTrees
for key in f.GetListOfKeys():
    obj = key.ReadObj()
    if isinstance(obj, ROOT.TTree):
        print(f"{key.GetName()}: {obj.GetEntries()} entries, "
              f"{obj.GetNbranches()} branches, zip={obj.GetZipBytes()} B")

# Dump ##Shapes entries (plain text, no dictionary needed)
shapes = f.Get("##Shapes")
leaf = shapes.GetBranch("db_string").GetLeaf("db_string")
for i in range(shapes.GetEntries()):
    shapes.GetEntry(i); print(leaf.GetValueString())

# Dump ##Links entries (plain text, no dictionary needed)
links = f.Get("##Links")
leaf = links.GetBranch("db_string").GetLeaf("db_string")
for i in range(links.GetEntries()):
    links.GetEntry(i); print(leaf.GetValueString())
```

See also: [`inspect_pool_file.py`](https://gitlab.cern.ch/atlas/athena/-/blob/f826bf7e560/Database/APR/doc/inspect_pool_file.py), [`compare_pool_files.py`](https://gitlab.cern.ch/atlas/athena/-/blob/f826bf7e560/Database/APR/doc/compare_pool_files.py)

---

## Appendix: reading **DataHeader**, **DataHeaderForm**, and metadata

<style scoped>
pre { font-size: 0.75em; }
</style>

**DH** / **DHForm** are ROOT-serialized objects — explore branch structure, then use Athena:

```python
# Explore POOLContainerForm branch structure (works with plain ROOT + dictionary)
import ROOT; ROOT.gSystem.Load("libPersistentDataModelTPCnvDict")
f = ROOT.TFile.Open("myAOD.pool.root")
dhf_tree = f.Get("POOLContainerForm")
for b in dhf_tree.GetListOfBranches():
    print(b.GetName(), b.GetClassName())   # shows branch name + C++ type

# Read DH, DHForm, ESI, EventFormat via Athena interactive (recommended)
# athena --interactive myAOD.pool.root
dh = svcMgr.StoreGateSvc["DataHeader"]
for elem in dh:
    print(f"  CLID={elem.getPrimaryClassID()}, key={elem.getKey()}")
esi = svcMgr.MetaDataStore["StreamAOD"]
print(f"Events: {esi.getNumberOfEvents()}, Runs: {esi.getRunNumbers()}")
ef = svcMgr.MetaDataStore["EventFormatStreamAOD"]
for elem in ef:
    print(f"  {elem.branchName()} -> {elem.className()}")
```

Or use `checkFile.py` / `checkxAOD.py` from ART nightly validation.

---

## Appendix: how Origin reaches each structure

<style scoped>
table { font-size: 0.55em; }
th, td { padding: 2px 4px; }
</style>

| Origin | Code path | Lands in |
|--------|-----------|----------|
| `CLASS_DEF(T, CLID, V)` | → `CLIDRegistry` → `ClassIDSvc` → `DataHeaderElement` ctor | **DHForm** `ObjRecord::clid` |
| `CLASS_DEF(T, CLID, V)` | → `DataHeaderElement::getKey()` → `DHForm::insertObj()` | **DHForm** `ObjRecord::key` |
| `CLASS_DEF(T, CLID, V)` | → `addHash(IStringPool*)` → `DHForm::insertObj()` | **DHForm** `ObjRecord` hashes |
| `CLASS_DEF(T, CLID, V)` | → `ClassIDSvc::getTypeInfoNameOfID()` → `EventFormatStreamHelperTool` | **EventFormat** `className` |
| ROOT reflection | → `DbReflex::guid(typeH)` → `DbTypeInfo::toString()` | **##Shapes** `{ID=...}{CL=...}` |
| ROOT reflection | → `Token::classID()` → `DbDatabaseObj::makeLink()` | **##Links** `[CLID=...]` |
| ROOT reflection | → `Token::classID()` → `DataHeaderCnv_p6::transToPers()` | **DHForm** `ObjRecord::guid` |
| File creation | → `DbDatabaseObj::open()` → `Guid::create()` | **##Params** `[FID=...]` |
| File creation | → `DbDatabaseObj::open()` → `DHForm::insertDb()` | **DHForm** `DbRecord::fid` |
| Stream config | → `AthenaOutputStream` → container name | **##Links** `[CNT=...]`, **DHForm** `ObjRecord::cont` |
| `xAOD::EventInfo` | → `EventInfoAttListTool` | **EventTag** columns |
| `xAOD::EventInfo` | → `EventStreamInfoCnv` | **ESI** run/LB/event sets |

---

## Appendix: `ISchemaProvider` — deriving ##Shapes from RNTuple

<style scoped>
pre { font-size: 0.68em; }
li { font-size: 0.78em; }
</style>

A [prototype](https://gitlab.cern.ch/maszyman/athena/-/commit/c3edbf81997a43084d8e45cd9d17a3ab531a8787) derives shapes in-memory from RNTuple field descriptors — no `##Shapes` TTree needed:

```cpp
// RNTupleSchemaProvider: derive shapes from RNTuple metadata at file open
const auto& descriptor = reader->GetDescriptor();
for (const auto& field : descriptor.GetTopLevelFields()) {
  TypeH typeH = DbReflex::forTypeName(normalizeTypeName(field.GetTypeName()));
  Guid guid = DbReflex::guid(typeH);
  const DbTypeInfo* shape = DbTypeInfo::create(guid);
  m_shapeIdCache[shape->shapeID()] = shape;     // in-memory only
}

// DbDatabaseObj: query provider before falling back to ##Shapes
const DbTypeInfo* DbDatabaseObj::objectShape(const Guid& id) {
  if (m_info) {
    ISchemaProvider* provider = m_info->schemaProvider();
    if (provider && provider->canProvideSchema()) {
      const DbTypeInfo* schema = provider->getSchemaByShapeId(id);
      if (schema) return schema;
    }
  }
  ShapeMap::const_iterator i = m_shapeMap.find(id);  // ##Shapes fallback
  if (i != m_shapeMap.end()) return (*i).second;
```

- Backward compatible: TTree files still read `##Shapes` as before
- Validates that shape info is **derivable** — on-disk `##Shapes` can be eliminated

---

## Appendix: Object Registry — full structure

<style scoped>
pre { font-size: 0.68em; }
li { font-size: 0.78em; }
</style>

```cpp
struct ObjectRegistryEntry {
    CLID clid;                     // from DataHeaderElement::getPrimaryClassID()
    Guid poolGuid;                 // from Token::classID()
    std::string className;         // from IClassIDSvc::getTypeInfoNameOfID() — NEW
    std::string sgKey;             // from DataHeaderElement::getKey()
    std::string containerPath;     // from Token::contID()
    unsigned int tech;             // from Token::technology()
    uint32_t hash;                 // from DataHeaderElement::getHashes() — NEW
    std::vector<CLID> symLinks;    // from DataHeaderElement::getClassIDs()
};
class ObjectRegistry {
    std::vector<ObjectRegistryEntry> m_entries;  // appendable, dedup by {clid, sgKey}
    Guid m_fileGuid;
    std::string m_processTag;
};
```

- `MakeObjectRegistry` (`IAthenaOutputTool`): iterates DataHeader per event, inserts new `{clid, sgKey}` entries
- `CopyObjectRegistry` (`IMetaDataTool`): merges ObjectRegistry across input files via `ObjectRegistry::merge()`
- Prototype: `Database/PersistentDataModel/ObjectRegistry.h` + `OutputStreamAthenaPool/src/MakeObjectRegistry.cxx`

---

## Appendix: Event Table + File Summary — full structures

<style scoped>
pre { font-size: 0.68em; }
li { font-size: 0.78em; }
</style>

```cpp
struct EventTableEntry {
    uint32_t runNumber;                        // content-based key (part 1)
    uint64_t eventNumber;                      // content-based key (part 2)
    uint64_t entryIndex;                       // TTree entry / RNTuple row
    std::vector<uint16_t> presentObjects;      // indices into ObjectRegistry
};
class EventTable {
    std::vector<EventTableEntry> m_entries;     // written incrementally per event
};
```

- File Summary fields (event count, run/LB map, simulation flag) may be absorbed into `xAOD::FileMetaData` — no separate class needed

---

## Appendix: Object Registry integration within Athena

<style scoped>
pre { font-size: 0.72em; }
li { font-size: 0.78em; }
</style>

**Write path** — `MakeObjectRegistry` attached to `AthenaOutputStream` as `IAthenaOutputTool`:
```
AthenaOutputStream::execute()
  → builds transient DataHeader (as today)
  → MakeObjectRegistry::postExecute()
    → iterates DataHeader elements
    → for each new {clid, sgKey}: creates ObjectRegistryEntry
       (className from IClassIDSvc, poolGuid/containerPath/tech from Token,
        hash from getHashes(), symLinks from getClassIDs())
    → inserts into ObjectRegistry in MetaDataStore
  → at file close: ObjectRegistry written to MetaData TTree
```

**Read path** — replaces `DbDatabaseObj::getLinks()` + `##Shapes` reading:
```
AthenaPoolCnvSvc opens file
  → reads ObjectRegistry from MetaData (single object)
  → populates DbDatabaseObj shape/link caches from ObjectRegistry entries
  → DataHeaderCnv decodes per-event DH using ObjectRegistry indices
  → EventSelector uses Event Table for {run, event} → entry lookup
```

- **Backward compat**: reader falls back to `##Links` + `##Shapes` + `DHForm` if no ObjectRegistry found
- **Packages**: `Database/PersistentDataModel` (class), `OutputStreamAthenaPool` (tools)
