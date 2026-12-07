# Mendel's Herbarium 🌿

**A living herbarium on-chain, where plants are bred — not minted.**

Every specimen in Mendel's Herbarium carries real genes: allele pairs at four
loci, with dominant/recessive expression. Cross two specimens and the
offspring's traits are computed by an actual Punnett-square inheritance
engine — a pure Gno package does the genetics, a realm keeps the collection,
the lineage, and the family trees. No randomness theatre, no trait lottery:
the same Mendelian rules taught in a high-school biology classroom, running
as chain code.

> **Live on Gno.land testnet (Onyx):**
> https://latest.testnets.gno.land/r/g1datuk8hf830nterurtu0j5ky0rnf3xmlfhqvhg/herbarium

## Why this exists

Mendel's Herbarium was built by a biology teacher (Biologi XII, Indonesia)
who teaches heredity crosses — monohybrid, dihybrid, test crosses — to
students every semester. Most "breeding" mechanics in on-chain collectibles
are cosmetic: two parents go in, a random mashup comes out. This project
asks what happens if the genetics are *real*: genotypes that carry hidden
recessive alleles, phenotypes that follow actual dominance rules, and
offspring distributions that match the ratios on the classroom whiteboard —
3:1, 9:3:3:1, 1:1 — verified by the test suite through full enumeration.

## The genetics model

Every specimen carries a genotype of four loci, each with a dominant and a
recessive allele (complete dominance):

| Locus | Alleles | Dominant phenotype | Recessive phenotype |
|---|---|---|---|
| Flower colour | `P` / `p` | Purple | White |
| Height | `T` / `t` | Tall | Short |
| Leaf shape | `R` / `r` | Round leaves | Pointed leaves |
| Bloom season | `E` / `e` | Spring bloom | Autumn bloom |

- A genotype is written like `Pp Tt Rr Ee`. A specimen shows the dominant
  phenotype at a locus whenever at least one dominant allele is present;
  the recessive phenotype appears only when homozygous recessive (`pp`).
  Heterozygotes (`Pp`) are **carriers** — the specimen card says so, because
  that is exactly where interesting crosses come from.
- **Crossing** draws one allele per parent per locus — a true Punnett draw —
  so a cross of two carriers can produce the classic recessive surprise:
  two purple parents, a white-flowered child.
- Offspring selection is deterministic and chain-safe: a SplitMix64 PRNG
  seeded from both parents and the block height. Integer arithmetic only —
  no floats, no external entropy, no I/O in the genetics package.
- **Exact ratios, proven by enumeration.** The engine can enumerate all
  256 gamete combinations of a four-locus cross and count phenotypes
  exactly. The tests assert the textbook ratios over that full space:
  - `Aa × Aa` → **3:1** (192:64 of 256)
  - `AaBb × AaBb` → **9:3:3:1** (144:48:48:16)
  - Test cross `Aa × aa` → **1:1** (128:128)
  - plus homozygous crosses, allele-provenance checks over 50 seeds, and
    determinism checks — 13 genetics tests in all.
- Each specimen also gets a procedural Latin binomial (e.g. *Segregia
  purpurea*, *Punnettia regia*) and an ASCII portrait generated from its
  phenotype — petal character, height, and leaf shape all come from its
  genes.

## Architecture

```
p/genetics/    pure package — the inheritance engine (no state, no I/O)
r/herbarium/   realm        — collection state, rules, gnoweb pages
```

- **`gno.land/p/…/genetics`** is a pure package: locus definitions, genotype
  parsing/normalisation, phenotype resolution and carrier detection,
  Punnett cells and printable Punnett squares, exact expected counts by
  enumeration, the deterministic RNG, founder-genotype derivation, Latin
  names, ASCII portraits. Pure means fully unit-testable and reusable by
  any other realm.
- **`gno.land/r/…/herbarium`** is a thin realm on top: it owns the
  specimens, enforces the social rules, and renders the pages.
  - `Germinate(name)` — grow a founder specimen from seed; its genotype is
    derived deterministically from caller address + specimen count +
    block height.
  - `Cross(motherID, fatherID, name)` — the caller must keep the mother;
    the pollen parent must be open for pollination (or the caller's own).
    Self-crosses and closed foreign fathers are rejected.
  - `SetPollination(id, open)` — a keeper marks their specimen open or
    closed as a pollen parent for other keepers. This is the social
    mechanic: your prize carrier is only useful to the garden if you
    open it.
  - `Render(path)` — the realm is its own frontend (gnoweb): a gallery
    home page, per-specimen cards, per-specimen family trees (ancestors
    *and* descendants), and a `learn` page that explains heredity with
    worked Punnett squares rendered by the genetics package itself.

The split is deliberate: everything provable lives in the pure package
where tests can pin it down exactly; everything social lives in the realm.

## Deployed (Onyx testnet, chain `onyx-1`)

| Component | Path | Deploy tx | Height |
|---|---|---|---|
| genetics package | `gno.land/p/g1datuk8hf830nterurtu0j5ky0rnf3xmlfhqvhg/genetics` | `9UT5i/MfC/gvOSOE1LZGCxFGR4vvu6ZwG8iFPIofw3s=` | 1688021 |
| herbarium realm | `gno.land/r/g1datuk8hf830nterurtu0j5ky0rnf3xmlfhqvhg/herbarium` | `IGkF4ptRExTkKSiM1Gh1kwcHI8KIBvxe1kXIGBvXyyQ=` | 1688039 |

Deployer / keeper of the founders: `g1datuk8hf830nterurtu0j5ky0rnf3xmlfhqvhg`.
Both packages passed the chain's GPAS package-approver review on 7 Dec 2026.

## Try it live

No wallet or install needed to look — the realm renders its own pages:

- **The collection** — all specimens, generations, keepers:
  https://latest.testnets.gno.land/r/g1datuk8hf830nterurtu0j5ky0rnf3xmlfhqvhg/herbarium
- **A specimen card** — Mendel himself (#0): portrait, trait table, carrier notes:
  https://latest.testnets.gno.land/r/g1datuk8hf830nterurtu0j5ky0rnf3xmlfhqvhg/herbarium:specimen/0
- **A family tree** — Tertia (#6), third generation, full ancestry:
  https://latest.testnets.gno.land/r/g1datuk8hf830nterurtu0j5ky0rnf3xmlfhqvhg/herbarium:tree/6
- **How heredity works here** — the explainer page with worked Punnett squares:
  https://latest.testnets.gno.land/r/g1datuk8hf830nterurtu0j5ky0rnf3xmlfhqvhg/herbarium:learn

To grow your own (any Gno key with Onyx testnet funds from
https://faucet.gno.land):

```sh
REALM=gno.land/r/g1datuk8hf830nterurtu0j5ky0rnf3xmlfhqvhg/herbarium
RPC=https://rpc.onyx.testnets.gno.land:443

# germinate a founder specimen
gnokey maketx call -pkgpath $REALM -func Germinate -args "MyFirstPlant" \
  -gas-fee 1000000ugnot -gas-wanted 5000000 -chainid onyx-1 -remote $RPC <your-key>

# open one of your specimens as a pollen parent for other keepers
gnokey maketx call -pkgpath $REALM -func SetPollination -args 7 -args true \
  -gas-fee 1000000ugnot -gas-wanted 5000000 -chainid onyx-1 -remote $RPC <your-key>

# cross your specimen (mother) with an open one (father)
gnokey maketx call -pkgpath $REALM -func Cross -args 7 -args 0 -args "Offspring" \
  -gas-fee 1000000ugnot -gas-wanted 5000000 -chainid onyx-1 -remote $RPC <your-key>
```

## The seeding story — a family in three generations

The garden was seeded on 7 Dec 2026 with four founders named for the
founders of genetics itself — **Mendel**, **Punnett**, **Galton**, and
**Fisher** (all open for pollination) — and then actually bred on-chain:

| Specimen | How | Tx |
|---|---|---|
| #0 Mendel — *Segregia purpurea* | Germinate | `9ZR0JRBYlZvHH33tRPp9tO3sNfdDZDVOqtmrXBbZ8bU=` |
| #1 Punnett — *Dominia alba* | Germinate | `XyIQ7pfDvN0crPuGSyleewoUKFF9o2kDDLVI+UqetMk=` |
| #2 Galton — *Segregia regia* | Germinate | `rtFpY9LsmR89O8GdK7IjsOw1kcTPtcJztFijSH9whjk=` |
| #3 Fisher — *Punnettia regia* | Germinate | (landed once; hash not captured in the deploy log) |
| #4 Prima — generation 1 | Cross #0 × #1 | `058+ZiuueGZOGfGQdcDPrFAaTnko04zNyDpu7VH3nDM=` |
| #5 Secunda — generation 1 | Cross #2 × #3 | `TySD/xuIX0owfnut68tDuxa2dxlMPMui/C0K/R0aBNU=` |
| #6 Tertia — generation 2 | Cross #4 × #5 | `MReZyXmFS+uGaY3jOQbysQNKL7zNhGl3MKHqHuSR67U=` |

Seven specimens, generations 0–2, every one of them a real testnet
transaction — open Tertia's family tree and you can walk the whole pedigree.

## Run the tests locally

Requires the Gno toolchain (this repo was built with **v1.8.0**):

```sh
# if you use the precompiled binaries, point GNOROOT at a matching source tree —
# the binaries bake in a CI path and `gno test` fails without this:
export GNOROOT=/path/to/gno-v1.8.0-source

gno test ./...   # 19 tests: 13 genetics + 6 realm — all passing
gno lint ./...   # clean
```

The `gnowork.toml` at the repo root makes the realm resolve the genetics
package from this repo instead of the chain, so tests run fully offline.
For a local playground, `gnodev` will boot the realm with hot reload and
serve the same gnoweb pages on localhost.

## Repository layout

```
gnowork.toml            local workspace marker (not deployed)
p/genetics/             pure Mendelian inheritance engine + 13 tests
  genetics.gno
  genetics_test.gno
r/herbarium/            the realm: state, rules, pages + 6 tests
  herbarium.gno         Germinate / Cross / SetPollination / SpecimenCount
  render.gno            gallery, specimen cards, family trees, learn page
  herbarium_test.gno
```

Built for the **Gnome Tavern Hackathon** (Gno.land, on DoraHacks) —
December 2026. Testnet only; no real funds involved.
