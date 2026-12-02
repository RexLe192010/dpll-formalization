# Formalizing DPLL-Based SAT Solving in Lean 4

**Author:** Xinyi (Rex) Le — xinyi6@gatech.edu  
**Project advisor:** Professor Suguman Bansal — suguman@gatech.edu

This project completes four Lean proofs within an existing formalization of
propositional logic and SAT solving:

| Proof | Result |
| --- | --- |
| `PropLogic.substitution_lemma` | Substitution preserves satisfaction when assignments agree away from the substituted variable. |
| `PropLogic.satisfiable_iff_substE` | Satisfiability is equivalent to satisfiability of at least one Boolean substitution branch. |
| `PropLogic.equiv_cnfFml` | The truth-table CNF construction is logically equivalent to its input formula. |
| `PropLogic.satisfiable_iff_tseitin` | Under the freshness condition, the Tseitin encoding and its input are equisatisfiable. |

The formula definitions, theorem statements, solver implementations, supporting
lemmas, and DPLL correctness proof scripts belong to the existing framework.
The contribution here is the four completed proof bodies. The DPLL correctness
proofs use the completed splitting theorem. The Tseitin theorem combines existing
model-extension and model-recovery results.

## Layout

- `lean/`: source modules, dependency manifest, and Lean configuration.
- `poster/`: full-size and letter-size poster PDFs, each with a LaTeX source.

The files under `lean/` are copied unchanged from the completed Project 3
submission. Its inherited `README.md` and `CHAPTER-MAPPING.md` describe a broader
development and include historical material; the four proofs listed above define
the scope of this repository.

## Build and check the proofs

Install Lean through elan. The project selects **Lean 4.15.0**, with **Mathlib
v4.15.0**. Keep `lake-manifest.json` so Lake uses the recorded dependency commits,
including the pinned arlib revision.

From this repository's root:

```sh
cd lean
lake exe cache get
lake build PropLogic.SAT.Simplify PropLogic.SAT.DPLL PropLogic.SAT.NormalForm PropLogic.SAT.Tseitin
```

The explicit module targets matter: the inherited `PropLogic.lean` umbrella
currently does not import the SAT modules, so `lake build` alone does not check
the four proofs. The cache command downloads prebuilt dependencies; an initial
setup requires network access.

Each of the four source files ends with a `#print axioms` command for its completed
theorem. To replay those checks directly:

```sh
lake env lean PropLogic/SAT/Simplify.lean
lake env lean PropLogic/SAT/DPLL.lean
lake env lean PropLogic/SAT/NormalForm.lean
lake env lean PropLogic/SAT/Tseitin.lean
```

The expected reports contain no `sorryAx`. The substitution theorem depends on
`propext` and `Quot.sound`; the other three also depend on `Classical.choice`.

Validated on December 2, 2026: the copied project modules compiled from source in
an isolated build directory, and all four axiom reports matched the expectations
above. This check reused the existing local dependency cache; it did not test a
fresh dependency download. The copied source and configuration files match the
original submission byte for byte.

## Poster

Edit `poster/mp3b-sat-poster.tex`. Compile the main poster before compiling the
letter-size wrapper, which embeds the generated full-size PDF:

```sh
cd poster
pdflatex mp3b-sat-poster.tex
pdflatex mp3b-sat-poster-letter.tex
```

## Provenance

The framework originates in Suguman Bansal's CS 8803 Logic in Computer Science
formalization. This snapshot was copied from the completed
`cs8803-lcs-submissions/project3/lean` project. Original source headers, supporting
documentation, and configuration are preserved. The headers credit Suguman
Bansal and declare Apache 2.0 licensing, but the source snapshot did not include
the `LICENSE` file referenced by those headers. No new license or ownership claim
has been added here.
