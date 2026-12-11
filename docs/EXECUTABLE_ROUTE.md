# Executable Alignment-To-Concordance Route

This document defines FAIR PhyloFlow's first authoritative executable route.
It operates on prepared,
curated locus alignments and does not
claim to perform upstream genome retrieval, orthology inference, or biological
species delimitation.

## Route Contract

```mermaid
flowchart LR
    A[Prepared alignments] --> B[Readiness]
    B --> C[Locus metrics]
    C --> D{Selection decision}
    D -->|selected| E[Concatenated alignment]
    D -->|excluded| X[Exclusion evidence]
    E --> F[Reference IQ-TREE]
    D --> G[Per-locus IQ-TREE tasks]
    G --> H[Verified gene-tree set]
    F --> I[gCF]
    H --> I
    F --> J[sCF]
    E --> J
    I --> K[Normalized evidence]
    J --> K
    K --> L[Report and FAIR package]
    X --> L
```

The route is complete only when every required task has status `verified`.
Process exit code zero is necessary but insufficient: expected artifacts must
exist and pass format and taxon validation.

This contract builds a concatenated reference for concordance. If
`analysis.allow_concatenation` is `false`, `execute` fails before planning or
execution. An explicitly requested species-tree or conflict route is not
implemented by this contract. The older `run --execute` command only runs a
concatenated tree and refuses a different recommended route; `run --no-execute`
remains available for command preparation.

## Backend Contract

- Authoritative backend for the `0.x` route: IQ-TREE 2.
- Supported version range: `>=2.2.2,<3`.
- Default executable: `iqtree2`, configurable in `project.yaml`.
- IQ-TREE 3 requires a future separately tested compatibility profile.
- Random operations use the configured fixed seed.
- External commands execute as argument arrays without a command shell.

FAIR PhyloFlow does not install scientific tools or launch environment
runtimes. A pinned BioContainer is the strongest reproducibility option; a
pinned Conda/Pixi environment is recommended for local and HPC use; an
expert-provided executable is supported when its version passes validation.
In version 0.1.0, activate or enter that environment first and keep
`execution.mode: local`; the workflow invokes the exposed executable directly.

## Plan And State

`execute --plan-only` writes:

```text
08_runs/<run-id>/run-plan.json
```

The plan includes exact arguments, inputs, checksums, expected outputs,
dependencies, resource settings, seeds, and stable task fingerprints.
Selected loci are copied into `inputs/loci/`; `input-manifest.tsv` maps each
privacy-safe source label to its run-relative immutable staged copy and SHA-256
digest.

Execution writes:

```text
08_runs/<run-id>/run-state.json
08_runs/<run-id>/logs/
08_runs/<run-id>/outputs/
```

`<run-id>` is derived from the configuration, all candidate and selected
input checksums, execution-contract schema, resolved backend identity,
resources, and random seed. The backend identity records the executable path,
version banner, and SHA-256 checksum. External task records retain the identity
used to execute them, checked before and after each task. Provenance separates
that execution identity from tools detected when a report is generated.
Identical work maps to the same resumable run; changed
evidence or backend maps to a new directory. A plan-only run created while the
backend is unavailable is separate from a later run with an installed backend.

Tasks transition through explicit states:

```
planned -> running -> verified
                   -> failed
                   -> invalid_output
         -> blocked
```

An identical resumed plan skips verified tasks whose outputs remain valid.
Before reuse, recorded output checksums are compared with current files. Any
change invalidates the affected task and every downstream dependent task.
Only one process may execute a run ID at a time; `.run.lock` records the active
process and host.
IQ-TREE checkpoint files are retained, allowing IQ-TREE to continue interrupted
work when the command and inputs are unchanged. FAIR PhyloFlow never adds
IQ-TREE's destructive `-redo` option automatically.

## Validation Rules

Locus input uses the IUPAC DNA symbols `ACGTRYSWKMBDHVN`, plus `?` and `-`.
Case is ignored. Other characters cause the locus to be excluded; two files
with the same filename stem are both rejected as duplicate locus IDs. Alphabet
validation cannot prove that a sequence is DNA: a protein made entirely from
overlapping symbols can still pass. Input origin and homology remain the
researcher's responsibility. Missing fraction counts `N`, `?`, and `-`, not
all ambiguity symbols.

The configured outgroup is a locus-selection requirement. This execution route
does not pass it as an IQ-TREE rooting argument; interpret the resulting trees
as unrooted unless they are explicitly rooted in a separate, verified step.

Reference and locus trees must:

- exist and be nonempty;
- parse as one Newick tree;
- contain unique terminal labels;
- contain at least three labelled taxa;
- contain no taxa absent from their alignment;
- retain every alignment taxon.

Gene trees are combined in manifest order, never filesystem enumeration order.
The combined file and its source manifest are checksummed.

Concordance tasks must produce the IQ-TREE concordance tree, branch-ID tree, and
branch statistics table. gCF, sCF, and traditional branch support remain
separate evidence types in reports. A required normalization task joins gCF and
sCF by IQ-TREE branch ID into `outputs/concordance/branch-summary.tsv`; it never
interprets one measure as the other.

## Failure And Exit Codes

| Code | Meaning |
| ---: | --- |
| 0 | Successful command or plan creation |
| 2 | Configuration, readiness, or input-selection failure |
| 3 | Missing or incompatible IQ-TREE executable |
| 4 | Active run lock, mismatched run state, or incomplete task dependency |
| 5 | External-task or output-validation failure |

No missing tool is downloaded automatically. Planning and non-executing
commands remain available without IQ-TREE; if it is available, plan creation
probes its version and hashes its executable without running tree inference.

## FAIR Package

Packaging includes reports, provenance, a portable configuration snapshot, locus
decisions, tree and concordance outputs, structured plan, run state, logs, a
SHA-256 manifest, and RO-Crate-compatible metadata.

Package verification requires the Markdown report, HTML report, provenance,
and portable configuration snapshot; validates every manifest checksum and
byte count; and requires every packaged file to have a matching RO-Crate file
entity. Verification fails for missing, altered, unlisted, duplicated, or
unsafe-path entries.

The report rejects a structured run if the configuration, candidate input
files, selection tables, recorded backend identity, or verified output
checksums no longer match its plan. The package checks that its report evidence
has not changed since reporting, and its verifier compares the packaged run,
selection tables, configuration snapshot, and provenance identities. Legacy
`run` output requires a matching evidence record; older or mixed outputs need a
fresh output directory. These consistency checks do not establish biological
correctness or independently validate RO-Crate profile conformance.

The live run retains exact execution paths. Its packaged copy replaces the run
root with `${RUN_DIR}` and reduces unrelated absolute paths to basenames to
avoid disclosing workstation directory layouts. Original execution and task
fingerprints remain recorded as provenance identifiers; the packaged plan is an
evidence snapshot, not a directly resumable plan.
For verified outputs whose embedded paths are redacted during packaging, the
packaged run state preserves the original execution checksum and separately
records a checksum for the redacted packaged file.

The current example alignments are deterministic workflow fixtures. Genuine
biological validation data remain a separate future milestone.
