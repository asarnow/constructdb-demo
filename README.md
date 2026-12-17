# ConstructDB demo library

92 entirely fictional plasmid construct records, generated
deterministically by `app/scripts/make_demo_library.mjs`. Nothing here is
real: every target protein, sequence, vector combination, and order number is
invented for this demo. No real gene, no real sequence, and no real person's
name appears anywhere in this tree — that is what makes it safe to commit.

Run it with:

```
constructdb serve --workspace examples/demo-library
```

## Collections

- **Membrane Transporters** (`membrane-transporters`) — 18 records
- **Fluorescent Reporters** (`fluorescent-reporters`) — 11 records
- **Enzyme Engineering** (`enzyme-engineering`) — 25 records
- **Receptor Ectodomains** (`receptor-ectodomains`) — 24 records
- **Antibody Scaffolds** (`antibody-scaffolds`) — 14 records

`antibody-scaffolds` is nested under `receptor-ectodomains` via the optional
`parent` field in `collections.json` — the demo's demonstration of collection
depth. Clicking a collection in the sidebar filters the entry list to that
collection *and everything nested beneath it*, so selecting Receptor
Ectodomains also shows the Antibody Scaffolds records.

## What this demonstrates

Each line below names a real record and a real query you can run against it
once the server is up, to see the corresponding search behavior in
`app/public/app.js` (see `app/docs/search-ranking.md` for the ranking
rules themselves).

- **Fuzzy search** (Damerau-Levenshtein, including adjacent transpositions):
  `cdb-000007` is named "Nectivin receptor ectodomain"; the query
  `Ncetivin` (a transposed typo) still finds it.
- **Location search** (whitespace-insensitive): `cdb-000021` has
  `location.position` set to `"2E 14"`; both `2E14` and `2E 14` find it.
- **Location history**: `cdb-000045` was re-boxed twice and
  lists `1A 07` and `4C12` in `previousLocations`. Searching either former
  position still finds it — the question you have when you are holding a tube
  with an old label — ranked below whatever occupies that box now.
- **Motif search, amino acid**: cdb-000010, cdb-000024, cdb-000032, cdb-000042 all carry the
  TEV cleavage site motif `ENLYFQG` in their amino-acid sequence.
- **Motif search, nucleotide**: cdb-000001, cdb-000013, cdb-000051, cdb-000085 carry the
  `GGATCC` (BamHI) motif in their nucleotide sequence.
- **ProtParam, cysteine-rich**: `cdb-000056` ("Odaline VHH-like
  scaffold") carries 4 cysteines, so the detail panel shows both the reduced
  and the cystine-oxidized extinction coefficient.
- **ProtParam, no Trp/Tyr**: `cdb-000059` ("Rendrolin structural
  loop domain") uses only the 18 non-aromatic-tag standard residues, so its
  A280 extinction is a clean, sensible zero rather than an error.
- **Duplicate-sequence flagging**: {cdb-000018, cdb-000019, cdb-000020} share
  one amino-acid sequence (group of 3, "Vestigo
  nanocage scaffold I3-09" re-cloned across vectors); {cdb-000016, cdb-000017}
  share a second, independent sequence (group of 2,
  "Solenon kinase domain").
- **Weak-field dimming**: the word "chimeric" appears only in `description`
  (a low-signal field) on cdb-000027, cdb-000070, cdb-000079, cdb-000087; searching
  `chimeric` finds them but dims them, exactly as it would dim an incidental
  `description`/`codonOpt` match on any other field-weighted search.
- **Absent vs. empty**: `cdb-000001` omits `notes` entirely
  (absent), while `cdb-000064` stores `notes: ""` (present,
  explicitly empty) — the same distinction holds for `mutations` on
  `cdb-000001` (absent) vs. `cdb-000040`
  (empty).
- **Blank lab ids**: cdb-000004 and cdb-000037 both store `id: ""`,
  which `Snapshot::new` permits as long as it is not repeated.

## What is missing on purpose

There is no `uid-map.json`. That ledger exists to remap pre-migration
annotations for records that came from a spreadsheet import (see
`crates/constructdb-core/src/model.rs`'s `Ledger` doc comment). Every
record in this library was created directly — none was imported — so there
is no import ledger to carry, and every record omits `provenance` for the
same reason.
