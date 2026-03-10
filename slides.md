---
theme: dracula
title: Holistic Revisit of ATLAS Navigational Metadata
author: Maciej Szymanski
transition: slide-left
mdc: true
---

# Holistic Revisit of ATLAS Navigational Metadata

Inventory, Shortcomings, Unification

[Maciej Szymański](mailto:maciej.szymanski@cern.ch)

[Core I/O Software Fortnightly Meeting](https://indico.cern.ch/e/1659505), Mar 10, 2026

---
layout: center
class: text-center
---

# Inventory

What navigational metadata structures exist in POOL files today

---

## What's in a POOL file?

Out of 10 containers, only 1 holds event data — the rest is various kinds of metadata, including navigation

<!---Example file from [DerivationFrameworkPHYS/test_data23PHYSLITE](https://atlas-art-data.web.cern.ch/atlas-art-data/grid-output/main/Athena/x86_64-el9-gcc14-opt/2026-03-05T2100/DerivationFrameworkPHYS/:test_data23PHYSLITE/):-->

```
=== DAOD_PHYSLITE.art.pool.root (12 MB, 2012 events) ===
  CollectionTree:      2012 entries, 515 branches  ← event data
  MetaData:               1 entry,   29 branches   ← in-file metadata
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

Such a structural overhead seems *excessive*.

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
- Loaded at file open; queried per-object via [`objectShape()`](https://gitlab.cern.ch/atlas/athena/-/blob/f826bf7e560/Database/APR/StorageSvc/src/DbDatabaseObj.cpp#L186) during deserialization; written on each new type via [`addShape()`](https://gitlab.cern.ch/atlas/athena/-/blob/f826bf7e560/Database/APR/StorageSvc/src/DbDatabaseObj.cpp#L222)
- Text-serialized container — one entry per C++ class used in the file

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

Example entry:
```
{ID=7BF0F163-B227-434C-86A6-16130E005E6C}{CL=InDet::PixelClusterContainer_p3}
{NCOL=1}{CNT=0}{COL={{NAME=InDet::PixelClusterContainer_p3}
{CLASS=InDet::PixelClusterContainer_p3}{TYP=21}{OPT=0}{OFF=0}{SIZ=0}{CNT=1}}}
```

---

## **##Links**

- Text-serialized `Token` table — each entry encodes `{file GUID, container path, POOL GUID, technology, OID}`
- Deduplicated at write time on an MD5 hash of `{DB, CNT, CLID}`
- Loaded at file open; token OIDs index into this table to look up container name and type
- Data is redundant with **DataHeaderForm** — but all APR container-access methods depend on it directly

Example entry:
```
[DB=00000000-0000-0000-0000-000000000000]      ← file GUID (zeroed = self-reference)
[CNT=CollectionTree(METAssoc_AntiKt4EMPFlow)]
[CLID=E2EAA116-F03E-430E-B4EF-216AAF7DEEE8]    ← POOL GUID (128-bit, not Gaudi ClassID)
[TECH=00000203]
[OID=000E1DE40000000C-FFFFFFFFFFFFFFFF]  ← {link index, INVALID} — container-level entry
```

---

## **DataHeader** + **DataHeaderForm** (persistent)

<style scoped>
table { font-size: 0.57em; }
th, td { padding: 3px 8px; }
p, li { font-size: 0.85em; }
</style>

**`DataHeader`** — per-event record; one entry per event in `POOLContainer`

| Field | What it stores | Example |
|-------|---------------|---------|
| `m_commonDbIndex` | DHForm DB record index shared by all short elements | `0` |
| `m_commonOID2` | event-level OID (entry number in the container) | `7` |
| `m_shortElements` | indices into DHForm object records (4 B each) | `[0, 1, 2, 3, ...]` |
| `m_provenanceSize` | number of provenance entries at the tail of `m_shortElements` | `3` |
| `m_fullElements` | full refs for cross-file provenance (16 B each) | `{dbIdx=1, objIdx=5, oid2=42}` |
| `m_dhFormToken` | reference to its `DataHeaderForm` | `[DB=...][CNT=POOLContainerForm...]` |

**`DataHeaderForm`** — per-file dictionary (one or more entries) in `POOLContainerForm`

| Field | What it stores | Example |
|-------|---------------|---------|
| `m_objRecords` | per object type: POOL GUID, container, SG key, ClassID (`uint32_t`) | `{guid, "CollectionTree(...)", "AntiKt4EMTopoJets", 1244316195}` |
| `m_objAlias` | per-object StoreGate aliases | `{["MyJets", "Jets"]}` |
| `m_objSymLinks` | symlinked ClassIDs per object | `{[40774348, 222376821]}` |
| `m_objHashes` | ElementLink host container hashes | `{[0x1a2b3c4d]}` |
| `m_dbRecords` | referenced databases (file GUIDs + tech) | `{fid="A1B2...", tech=0x203}` |
| `m_processTag` | stream tag | `"StreamAOD"` |

- New `DHForm` entry only when container set changes (`m_modified` flag)
- `OneDataHeaderForm` mode guarantees single `DHForm` per stream, written at end-of-job

---

## **##Params**, **EventStreamInfo**, **EventFormat**, **EventTag**

<style scoped>
li { font-size: 0.95em; }
</style>

- **`##Params`** (per-file)
  - `FID`, `PFN`, `POOL_VSN`, `FORMAT_VSN`
  - `FID` duplicated in **DHForm**, `PFN` not stored elsewhere in the file
- **EventStreamInfo** (per-file)
  - event count, run/LB sets, processing tags, item list
  - derived from **DH** + `xAOD::EventInfo`
  - run↔LB associations lost (stored as separate sets)
- **EventFormat** (per-file)
  - `{branchName, className, parentName, hash}` per object type
  - `className` from `IClassIDSvc`
  - needed for standalone xAOD access (`TEvent`/`REvent`)
- **EventTag** (per-event)
  - `Token` + `EventInfo` attributes
  - TAG-based event selection not used in production

---
layout: center
class: text-center
---

# Analysis

Redundancy, storage cost, and reliability concerns

---

## Redundancy matrix

<style scoped>
table { font-size: 0.83em; }
th, td { padding: 2px 5px; }
p, li { font-size: 0.75em; }
</style>

| Information | DHForm | DH only | ##Shapes | ##Links | ##Params | EventTag | ESI | EF | Origin |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|---|
| Gaudi ClassID | **●** | | | | | | ○ | | `CLASS_DEF` macro |
| SG key | **●** | | | | | | ○ | ○ | `CLASS_DEF` macro |
| SG hash | **●** | | | | | | | ○ | `CLASS_DEF` macro |
| C++ class name | | | **●** | | | | | ○ | ROOT reflection |
| Object schema (column layout) | | | **●** | | | | | | ROOT reflection |
| POOL GUID | **●** | | ○ | ○ | | | | | ROOT reflection |
| File GUID | **●** | | | ○ | ○ | ○ | | | file creation |
| Physical filename | | | | | **●** | | | | POOL catalog (ext.) |
| Container path | **●** | | | ○ | | | | | stream config |
| Technology | **●** | | | ○ | | | | | stream config |
| Per-event OID | | **●** | | | | | | | write position |
| Provenance chain | | **●** | | | | | | | upstream DH |
| Run / LB / SimFlag | | | | | | ○ | ○ | | `xAOD::EventInfo` |
| Event / MC / Weight | | | | | | ○ | | | `xAOD::EventInfo` |

**●** = present &ensp; ○ = redundant copy &ensp; **DH only** = per-event data not in DHForm

---

## Storage overhead (measurements)

<style scoped>
table { font-size: 0.8em; }
th, td { padding: 2px 6px; }
p, a { font-size: 0.92em; }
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

**`DH/evt`** = raw DataHeader size per event. 

**`Nav zip`** = total compressed size of all navigation containers (`##Shapes` + `##Links` + `##Params` + `DH` + `DHForm` + `MetaDataHdr/Form` + `EventTag`). 

In production files with many input files (e.g. after merging or with full provenance chains), the nav zip fraction can reach a few percent.

---

## Storage overhead (scaling)

- **`##Links` scales with input file count**
  - Each input file's provenance DataHeader carries Tokens with a unique file GUID
  <!-- - [`makeLink()`](https://gitlab.cern.ch/atlas/athena/-/blob/f826bf7e560/Database/APR/StorageSvc/src/DbDatabaseObj.cpp#L137) deduplicates by `{DB, CNT, CLID}` hash — different GUIDs create new entries -->
- Provenance chain grows with cascade depth
  - e.g. **simulation**: EVGEN → HITS → RDO → ESD → AOD
  - each step adds upstream DH references via [`propagateProvenance()`](https://gitlab.cern.ch/atlas/athena/-/blob/f826bf7e560/Control/AthenaServices/src/AthenaOutputStreamTool.cxx)
  - `Overlay` doubles provenance (signal + background)
- **`DataHeaderForm`** does **not** scale with events
  - Only with the "shape" of the `DataHeader` (new entry when containers, hashes, or symlinks change)

---

## Reliability concerns

- **Synchronization issues** — same information populated by different tools at different times can diverge across structures (e.g. event counts, class names, GUIDs)
- **No cross-validation** — no runtime check that `##Links`, `DHForm`, and `##Shapes` agree
- **Hardcoded CLIDs** — [`MetaDataSvc`](https://gitlab.cern.ch/atlas/athena/-/blob/f826bf7e560/Control/AthenaServices/src/MetaDataSvc.cxx#L61) maps class names to CLIDs by hand
- **FID assumption** — [`DbDatabaseObj`](https://gitlab.cern.ch/atlas/athena/-/blob/f826bf7e560/Database/APR/StorageSvc/src/DbDatabaseObj.cpp#L435) assumes last FID is correct after merging
- **Crash behavior** — if a job crashes mid-run, which navigational structures survive?
- **`index_ref`** — extra branch in every data container
  - is there a collision risk after merging?
  - post-hoc [`checkIndexRefs.py`](https://gitlab.cern.ch/atlas/athena/-/blob/f826bf7e560/Database/APR/RootStorageSvc/scripts/checkIndexRefs.py) required?

---
layout: center
class: text-center
---

# Toward Run 4

What to change and how

---
layout: center
---

## Why revisit now?

- **Maintenance burden** — ~60 source files, ~8,900 LOC, ~42 classes across 7 packages
- **Run 4 opportunity** — store navigation metadata in a simpler, unified form
- **RNTuple transition** — an opportunity to rethink rather than carry forward
  - [RNTuple attributes](https://indico.cern.ch/event/1488410/contributions/6562809/): self-contained, self-describing, mergeable metadata

---

## What navigational metadata do we actually need?

<style scoped>
li { font-size: 0.96em; }
</style>

Regardless of naming or historical layers, three logical categories seem to cover all use cases:

- **Object Registry** — file-level type catalogue
  - class name, CLID, SG key, POOL GUID, container path, hashes, symlinks
  - written once per new type; used for deserialization, ElementLink resolution, standalone xAOD access
- **Event Table** (per event) — per-event object list + event addressing
  - references Object Registry entries (indices into it)
  - written incrementally per event
- **File Summary** (per file) — high-level aggregates
  - FID, PFN; event count; run/LB ranges; simulation flag
  - provenance chain (input file GUIDs/PFNs); processing tag

Current structures map onto all three — but with overlapping writers, no clear ownership, and significant redundancy

---

## Toward a single source of truth

<style scoped>
li { font-size: 0.9em; }
</style>

- **DataHeaderForm** already contains most of the needed navigation data — extend into **Object Registry**
  - in-file metadata object?
- POOL **`##` containers** — drop
  - `##Shapes` derivable from storage backend (see next slide)
  - `##Links` redundant with **DataHeaderForm**
  - `##Params` — static key-value pairs, trivially relocatable to **File Summary**
- **EventStreamInfo** — drop?
  -  derivable from **DataHeader** + `xAOD::EventInfo`
- **EventTag** — drop
  - TAG selection not used in production
- **EventFormat** — keep?
  - needed for standalone xAOD access (`TEvent`/`REvent`)
- **`xAOD::FileMetaData`** — extend into **File Summary** (absorb FID, PFN, ESI, provenance)
- **Content-based event addressing**?
  - replace PID-encoded `index_ref` with `{run, event}` keys

---

## **##Shapes** derivation prototype

<style scoped>
pre { font-size: 0.58em; }
li { font-size: 0.78em; }
</style>

All class/type information in `##Shapes` is derivable from the `RNTupleDescriptor` — so for `RNTuple` output, shapes can be computed in-memory from native field descriptors instead of stored on disk.

[Prototype](https://gitlab.cern.ch/maszyman/athena/-/commit/347b2c5ec0c35bb532451b7dd909aa9de474bf9e): adds `ISchemaProvider` interface + `RNTupleSchemaProvider`
- `objectShape()` queries the provider first, falls back to `##Shapes`:

```cpp
// RNTupleSchemaProvider: derive DbTypeInfo from RNTuple field descriptors (in-memory only)
for (const auto& field : reader->GetDescriptor().GetTopLevelFields()) {
  TypeH typeH = DbReflex::forTypeName(normalizeTypeName(field.GetTypeName()));
  Guid guid = DbReflex::guid(typeH);
  m_shapeIdCache[DbTypeInfo::create(guid)->shapeID()] = shape;
}
```

- `RNTuple` **write**: `##Shapes` not written for new `RNTuple` output files
- `RNTuple` **read**: shapes derived on-the-fly from `RNTupleDescriptor` — no `##Shapes` needed
- `TTree` (read or write): unchanged — `##Shapes` still written and read as before

---

## Summary

- Navigation metadata grew organically over 20+ years — significant redundancy across ~8 structures
  - structural and storage overhead, maintenance burden, reliability concerns
- Observations from the inventory:
  - **DataHeaderForm** already contains most needed navigation data
  - `##Links` container is redundant with `DHForm`
  - `##Shapes` container may be derivable from storage backend
- Three logical structure types seem sufficient:
  - per-file **Object Registry** (e.g. extended `DHForm`)
  - per-event **Event Table** (with content-based addressing?)
  - per-file **File Summary** (extend `xAOD::FileMetaData`?)
- This could help reducing overhead and make files _pure_ ROOT files: `EventData` + `MetaData`
- Clearly, it's a significant and risky change — but needed
  - Run 4 / `RNTuple` transition is the right (and only) moment
