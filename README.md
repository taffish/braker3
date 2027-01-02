# BRAKER3

BRAKER3 is a legacy pipeline that predicts eukaryotic genes using RNA-seq and protein evidence.

BRAKER is developed by the [BRAKER project](https://github.com/Gaius-Augustus/BRAKER). [TAFFISH](https://taffish.com) maintains this package and its container images.

> If you find TAFFISH useful in your research, please [cite our paper](https://doi.org/10.1093/bioinformatics/btag825).

**TAFFISH Tool** · `braker3` · `3.0.8-r1`

📖 **Documentation** — Find installation instructions and package help on [TAFFISH Hub](https://taffish.github.io/en/apps/braker3/3.0.8-r1/).\
📦 **Container images** — Available on [Docker Hub](https://hub.docker.com/r/taffish/braker3) and [GHCR](https://github.com/taffish/braker3/pkgs/container/braker3).

**[Installation](#installation) · [Data and Databases](#data-and-databases) · [Quick Start](#quick-start) · [Usage](#usage) · [Inputs and Outputs](#inputs-and-outputs) · [Technical Details](#technical-details) · [Citation](#license-and-citation)**

## What's Included

**BRAKER3 3.0.8** provides the legacy `braker.pl` entry point on Linux amd64. Select a program by name after the launcher.

- **Gene prediction and model selection** include `augustus`, `etraining`, `gmetp.pl`, `prothint.py` and `tsebra.py`.
- **Alignment and transcript tools** include `diamond`, `hisat2`, `stringtie`, `samtools`, `bamtools` and `gffread`.
- **Sequence indexing and retrieval** use `cdbfasta` and `cdbyank`.

Upstream has deprecated this generation. BRAKER4, production protein databases and BUSCO lineages are separate. Commercial use of GeneMark requires separate terms.

## Installation

New to TAFFISH? [Install TAFFISH](https://github.com/taffish/taffish-docs/blob/main/en/quick-start.en.md#install-taffish) and prepare a supported container backend first.

Container platforms: `linux/amd64`.

> **Before installation:** Check the [component and data terms](#license-and-citation) for this release. The packaging license does not replace those terms.

```sh
taf update
taf install braker3 3.0.8-r1
```

## Data and Databases

<details>
<summary>Resources, Databases, and Platform</summary>

The official BRAKER3 runtime is large, because it includes the legacy BRAKER
stack and its helper tools. This TAFFISH image is slimmed from the fixed
official runtime by removing non-runtime caches and source-control directories,
but it still keeps the packaged BRAKER command surface, helper tools,
documentation, examples, and runtime configuration. The upstream Docker Hub tag
used by this app is amd64-only, so this TAFFISH package publishes `linux/amd64`
only.

Docker and Podman runs embed `--platform linux/amd64` in `src/main.taf`. On
arm64 hosts this uses amd64 emulation. It is not native arm64 support.

Large data are not bundled:

- OrthoDB or other protein FASTA databases.
- RNA-seq FASTQ/BAM datasets.
- masked genome assemblies and references.
- BUSCO/compleasm lineage datasets.
- project-specific annotation resources.

Pass ordinary BRAKER paths when files are visible to the selected backend. If a
directory is outside the current working tree, mount it explicitly, for example:

```sh
TAFFISH_DOCKER_RUN_ARGS="-v /data/project:/data/project:rw" \
  TAFFISH_CONTAINER_BACKEND=docker \
  taf-braker3 -- \
    --genome=/data/project/genome.softmasked.fa \
    --bam=/data/project/rnaseq.bam \
    --prot_seq=/data/project/orthodb.fa \
    --species=my_species \
    --workingdir=/data/project/braker-etp \
    --threads=16
```

Use `TAFFISH_PODMAN_RUN_ARGS` for Podman and `TAFFISH_APPTAINER_RUN_ARGS` for
Apptainer.

</details>

## Quick Start

Provide a soft-masked `genome.softmasked.fa` and matching coordinate-sorted RNA-seq alignments in `rnaseq.bam`. Reserve `my_species` and `braker-et` for this run.

```sh
taf-braker3-v3.0.8-r1 --  --genome=genome.softmasked.fa  --bam=rnaseq.bam  --species=my_species  --workingdir=braker-et  --threads=16
```

Look in `braker-et/` for the predicted genes in `braker.gtf`, the run logs and `what-to-cite.txt`.

## Usage

Access upstream help:

```sh
taf-braker3 -- --help
taf-braker3 -- --version
```

Run BRAKER3 with RNA-seq BAM evidence:

```sh
taf-braker3 -- \
  --genome=genome.softmasked.fa \
  --bam=rnaseq.bam \
  --species=my_species \
  --workingdir=braker-et \
  --threads=16
```

Run BRAKER3 with protein evidence:

```sh
taf-braker3 -- \
  --genome=genome.softmasked.fa \
  --prot_seq=orthodb.fa \
  --species=my_species \
  --workingdir=braker-ep \
  --threads=16
```

Run BRAKER3 with RNA-seq and protein evidence:

```sh
taf-braker3 -- \
  --genome=genome.softmasked.fa \
  --bam=rnaseq.bam \
  --prot_seq=orthodb.fa \
  --species=my_species \
  --workingdir=braker-etp \
  --threads=16
```

Run an explicit packaged command:

```sh
taf-braker3 braker.pl --version
taf-braker3 augustus --version
taf-braker3 prothint.py --version
taf-braker3 tsebra.py --help
```

### Command Mode

TAFFISH tool apps normally support automatic command mode. For non-option
leading commands, `taf-braker3 <COMMAND> ...` runs that executable inside the
same container.

Use `taf-braker3 -- --help` or `taf-braker3 -- --version` when passing
option-leading arguments to the default `braker.pl` command.

### TAFFISH help

```sh
taf-braker3-v3.0.8-r1 --help
```

See [this release on TAFFISH Hub](https://taffish.github.io/en/apps/braker3/3.0.8-r1/) for the original help and, where available, structured guides, parameters and command previews.

## Inputs and Outputs

### Inputs

| Input | Meaning | Notes |
| --- | --- | --- |
| `--genome` | Genome FASTA | A high-quality soft-masked assembly is strongly recommended. |
| `--bam` | RNA-seq alignment BAM | Used by ET/ETP modes; should be coordinate-sorted where appropriate. |
| `--prot_seq` | Protein FASTA database | Used by EP/ETP modes; OrthoDB clade partitions are common. |
| `--species` | AUGUSTUS species/training name | Use a run-specific name to avoid collisions. |
| `--workingdir` | BRAKER run directory | Contains intermediate files, logs, predictions, and citation notes. |

### Output Notes

BRAKER writes its main predictions and intermediates under the selected
working directory. Important outputs commonly include:

- `braker.gtf`: final gene prediction set.
- `braker.gff3`: GFF3 representation when produced/requested by the run.
- `hintsfile.gff`: extrinsic evidence hints.
- `what-to-cite.txt`: run-specific citation guidance.
- logs and intermediate GeneMark/AUGUSTUS/TSEBRA files used to audit the run.

Exact output shape depends on ET, EP, ETP, BUSCO/compleasm, UTR, hub, and other
BRAKER options.

## Technical Details

Release: [v3.0.8-r1](https://github.com/taffish/braker3/tree/v3.0.8-r1) · [Package manifest](https://github.com/taffish/braker3/blob/c66b5bf3beb24846ffb2833f2e552c8b569f741a/taffish.toml) · Image: `ghcr.io/taffish/braker3:3.0.8-r1`

<details>
<summary>Package overview</summary>

`braker3` packages the legacy BRAKER3 `braker.pl` runtime for TAFFISH.

Package identity:

- name: `braker3`
- command: `taf-braker3`
- kind: `tool`
- version: `3.0.8-r1`
- TAFFISH app license: Apache-2.0
- upstream: <https://github.com/Gaius-Augustus/BRAKER>

</details>

<details>
<summary>What This App Packages</summary>

This app wraps BRAKER3, the monolithic Perl `braker.pl` pipeline for automated
eukaryotic gene prediction using GeneMark-ETP, AUGUSTUS, ProtHint, TSEBRA, and
supporting tools.

Upstream now marks the original BRAKER repository as deprecated and recommends
BRAKER4 for new Snakemake/Singularity workflows. This TAFFISH app intentionally
packages the legacy `braker.pl` line for reproducible BRAKER3-style runs, not
the BRAKER4 workflow.

The container is rebuilt from the official fixed Docker image:

```text
docker://teambraker/braker3:v3.0.8@sha256:9cc53f0990f87c026c17a09893a3e8fb076f67504ac659ee8c5708318f451660
```

The TAFFISH image applies conservative runtime slimming: source-control
directories, user caches, temporary files, the conda package cache, and Python
bytecode are removed. Runtime tools, upstream documentation, examples, AUGUSTUS
configuration, and the bundled helper command surface are retained.

</details>

<details>
<summary>Scope</summary>

This app supports:

- BRAKER3 `braker.pl` ET, EP, and ETP style command lines.
- Access to packaged helper commands in the same runtime, including
  `augustus`, `gmetp.pl`, `prothint.py`, `tsebra.py`, `samtools`, `bamtools`,
  `diamond`, `hisat2`, `stringtie`, `gffread`, `cdbfasta`, and `cdbyank`.
- Normal BRAKER input paths for genomes, BAM files, protein FASTA databases,
  working directories, and AUGUSTUS species/training names.

This app does not:

- Package or emulate BRAKER4's Snakemake/Apptainer workflow.
- Bundle production protein databases, OrthoDB partitions, RNA-seq datasets,
  BUSCO/compleasm lineages, masked genomes, or project-specific references.
- Claim native `linux/arm64` support.
- Replace full scientific validation of a genome annotation run.

</details>

<details>
<summary>Container Contents</summary>

- `braker.pl`: default upstream BRAKER3 command.
- `augustus`, `etraining`: AUGUSTUS prediction and training tools.
- `gmetp.pl`: GeneMark-ETP command used in ETP modes.
- `prothint.py`: protein evidence generation helper.
- `tsebra.py`: transcript selector for BRAKER output merging.
- `samtools`, `bamtools`: alignment utilities used by RNA-seq evidence paths.
- `diamond`: protein search dependency used by protein evidence paths.
- `hisat2`, `stringtie`, `gffread`: RNA-seq/annotation helper commands.
- `cdbfasta`, `cdbyank`: FASTA indexing helpers used by BRAKER components.

</details>

<details>
<summary>Boundaries</summary>

This is a legacy BRAKER3 tool app. It deliberately does not wrap BRAKER4's
Snakemake workflow, because that would create nested workflow/container
semantics that do not match a normal TAFFISH tool app.

If TAFFISH later provides a native eukaryotic genome annotation flow, that flow
should call explicitly versioned TAFFISH tools and document its own input/output
contract rather than pretending to be official BRAKER4.

</details>

<details>
<summary>Testing</summary>

The smoke test covers:

- `braker.pl` version binding to `3.0.8`.
- upstream help markers for core BRAKER options.
- key helper commands and runtime dependencies.
- a tiny offline `cdbfasta`/`cdbyank` FASTA indexing path.

It does not run a full genome annotation and does not download production
databases. Full scientific validation should be done with representative
project data and appropriate external resources.

</details>

## Troubleshooting

- If BRAKER cannot write AUGUSTUS config or species data, use a writable
  working directory and follow upstream guidance for `AUGUSTUS_CONFIG_PATH`.
- If input files are not visible, mount the host directory into Docker/Podman or
  Apptainer and pass the mounted path.
- If a production run needs online SRA, OrthoDB, BUSCO, or other downloads, do
  that explicitly outside smoke tests and record the database versions used.
- If you need current upstream workflow behavior, evaluate BRAKER4 directly
  rather than using this legacy `braker.pl` wrapper.

## License and Citation

TAFFISH packaging: `Apache-2.0`.

Upstream license information: BRAKER scripts: Artistic License; GeneMark-ETP: CC BY-NC-SA 4.0; bundled third-party tools keep their own licenses; GeneMark commercial use requires a separate license.

TAFFISH app packaging: Apache-2.0.

Upstream licensing is layered:

- BRAKER scripts: Artistic License.
- GeneMark-ETP: Creative Commons Attribution NonCommercial ShareAlike 4.0.
- GeneMark commercial use requires a separate license from the GeneMark authors.
- bundled third-party tools keep their own license terms.

BRAKER writes run-specific citation guidance to `what-to-cite.txt`. Relevant
upstream citations include BRAKER3, GeneMark-ETP, AUGUSTUS, TSEBRA, ProtHint,
and the tools actually used by a specific run.

Useful upstream links:

- BRAKER: <https://github.com/Gaius-Augustus/BRAKER>
- BRAKER v3.0.8 release: <https://github.com/Gaius-Augustus/BRAKER/releases/tag/v3.0.8>
- BRAKER4: <https://github.com/Gaius-Augustus/BRAKER4>

### Citing TAFFISH

Han K et al. [TAFFISH: shell-native command-level reproducibility for bioinformatics](https://doi.org/10.1093/bioinformatics/btag825). *Bioinformatics*. 2026;42(12):btag825.
