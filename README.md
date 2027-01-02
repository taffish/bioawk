# bioawk

bioawk extends awk with named fields for sequence, alignment, variant and annotation records.

bioawk is developed by the [bioawk project](https://github.com/lh3/bioawk). [TAFFISH](https://taffish.com) maintains this package and its container images.

> If you find TAFFISH useful in your research, please [cite our paper](https://doi.org/10.1093/bioinformatics/btag825).

**TAFFISH Tool** · `bioawk` · `1.0-r1`

📖 **Usage guide** — See how to install and use this version on [TAFFISH Hub](https://taffish.github.io/en/apps/bioawk/1.0-r1/).\
📦 **Container images** — Available on [Docker Hub](https://hub.docker.com/r/taffish/bioawk) and [GHCR](https://github.com/taffish/bioawk/pkgs/container/bioawk).

**[Installation](#installation) · [Quick Start](#quick-start) · [Usage](#usage) · [Inputs and Outputs](#inputs-and-outputs) · [Technical Details](#technical-details) · [Citation](#license-and-citation)**

## What's Included

bioawk 1.0 provides `bioawk` for awk-style processing of biological text files, including gzip input. Use `bioawk -f program.awk` for complex programs because the launcher can alter special characters in inline code.

## Installation

New to TAFFISH? [Install TAFFISH](https://github.com/taffish/taffish-docs/blob/main/en/quick-start.en.md#install-taffish) and prepare a supported container backend first.

Container platforms: `linux/amd64`, `linux/arm64`.

```sh
taf update
taf install bioawk 1.0-r1
```

## Quick Start

Start with `reads.fa` in a fresh working directory. Both `lengths.awk` and `lengths.tsv` will be written here.

```sh
printf '{print $name "\t" length($seq)}\n' > lengths.awk
taf-bioawk-v1.0-r1 bioawk -c fastx -f lengths.awk reads.fa > lengths.tsv
```

Open `lengths.tsv` to check the sequence name and length for each FASTA record.

## Usage

Show TAFFISH wrapper help:

```bash
taf-bioawk --help
```

Show the packaged upstream tag through TAFFISH package metadata:

```bash
taf-bioawk --version
```

Run the upstream executable explicitly:

```bash
taf-bioawk bioawk --version
taf-bioawk bioawk -c help
```

For awk programs, use an awk program file with upstream `-f`. This preserves
the program text exactly through the current TAFFISH generated-shell boundary:

```bash
printf '{print $name "\t" length($seq)}\n' > lengths.awk
taf-bioawk bioawk -c fastx -f lengths.awk reads.fa > lengths.tsv
```

Because this tool app enables TAFFISH command mode, use the explicit upstream
command for ordinary bioawk invocations:

```bash
taf-bioawk bioawk -c fastx -f lengths.awk reads.fq
```

Option-leading calls also work with the wrapper `--` separator:

```bash
taf-bioawk -- -c fastx -f lengths.awk reads.fq
```

Important wrapper boundary: current TAFFISH joins raw wrapper arguments into
generated shell. Inline awk one-liners such as `'{print $name, length($seq)}'`
are therefore not reliable through `taf-bioawk`, because spaces, `$`, braces,
parentheses, and quotes may be reinterpreted by the generated shell before
`bioawk` sees them. This is a wrapper argument-boundary issue, not an upstream
bioawk limitation. Put non-trivial awk programs in a file and pass that file
with `-f`.

The upstream `bioawk --version` output reports the underlying BWK awk core
version (`awk version 20110810`) rather than the bioawk release tag. The
TAFFISH package version and `/opt/bioawk/share/doc/bioawk/source.txt` bind this
container to upstream tag `v1.0` and source checksum
`5cbef3f39b085daba45510ff450afcf943cfdfdd483a546c8a509d3075ff51b5`.

### Examples

FASTA sequence lengths:

```bash
printf '{print $name "\t" length($seq)}\n' > lengths.awk
taf-bioawk bioawk -c fastx -f lengths.awk genome.fa > lengths.tsv
```

Reverse complement FASTA:

```bash
printf '{print ">"$name; print revcomp($seq)}\n' > revcomp.awk
taf-bioawk bioawk -c fastx -f revcomp.awk input.fa > rc.fa
```

Read compressed FASTA/Q directly:

```bash
taf-bioawk bioawk -c fastx -f lengths.awk reads.fq.gz
```

Extract unmapped SAM records:

```bash
printf 'and($flag, 4)\n' > unmapped.awk
taf-bioawk bioawk -c sam -f unmapped.awk alignments.sam > unmapped.sam
```

Use VCF header-derived sample fields:

```bash
printf '{print $_CHROM, $POS, $sampleA}\n' > sample-column.awk
grep -v '^##' variants.vcf | taf-bioawk bioawk -tc hdr -f sample-column.awk
```

### Verification

The container build and TAFFISH smoke checks verify:

- source archive checksum and upstream tag binding;
- `bioawk --version` and `bioawk -c help`;
- dynamic library completeness with `ldd`;
- FASTA/FASTQ parsing and `revcomp()`;
- gzip FASTA input in `-c fastx` mode;
- SAM named fields;
- VCF named fields and header-derived table fields;
- wrapper-level use of upstream `-f` program files, which is the recommended
  TAFFISH invocation style for awk programs.

These smoke checks validate packaging and basic runtime behavior. They do not
replace scientific validation of a full downstream workflow.

### TAFFISH help

```sh
taf-bioawk-v1.0-r1 --help
```

See [this release on TAFFISH Hub](https://taffish.github.io/en/apps/bioawk/1.0-r1/) for the original help and, where available, structured guides, parameters and command previews.

## Inputs and Outputs

Bioawk reads text files or standard input. It supports gzip input in biological format modes. The awk program determines which fields go to standard output or to files.

## Technical Details

Release: [v1.0-r1](https://github.com/taffish/bioawk/tree/v1.0-r1) · [Package manifest](https://github.com/taffish/bioawk/blob/cfd78f88447c7dc31c4d9c62d7d8e9207f2f915f/taffish.toml) · Image: `ghcr.io/taffish/bioawk:1.0-r1`

<details>
<summary>Package overview</summary>

TAFFISH wrapper for [`lh3/bioawk`](https://github.com/lh3/bioawk), a BWK
awk-derived command-line tool with built-in parsing support for common
biological text formats.

</details>

<details>
<summary>Package</summary>

- name: `bioawk`
- command: `taf-bioawk`
- upstream: `lh3/bioawk`
- packaged upstream version: `v1.0`
- TAFFISH package version: `1.0-r1`
- platforms: `linux/amd64`, `linux/arm64`
- wrapper license: Apache-2.0
- upstream license: Lucent permissive notice in the bundled BWK awk source;
  the upstream repository does not provide a separate SPDX-style LICENSE file

</details>

<details>
<summary>What Is Included</summary>

This app builds bioawk from the upstream `v1.0` source archive and installs the
single `bioawk` executable together with upstream README/FIXES/awk manual
materials and the Lucent notice extracted from the bundled BWK awk source.

Bioawk extends BWK awk with:

- `-c fastx` for FASTA/FASTQ records with `$name`, `$seq`, `$qual`, and
  `$comment`;
- `-c sam`, `-c vcf`, `-c bed`, and `-c gff` with named biological fields;
- `-c hdr` / `-c header` for table columns named by the first input line;
- `-t`, equivalent to tab input/output delimiters;
- biological helper functions such as `revcomp()`;
- gzip input support when `-c` mode is used.

There is no external database, reference bundle, model, service, or interpreter
required at runtime.

</details>

<details>
<summary>Boundaries</summary>

This package is intentionally a thin bioawk runtime. It does not bundle
samtools, bcftools, bedtools, reference genomes, annotation databases, workflow
scripts, or large example datasets. If a pipeline needs to transform BAM to SAM
or pre-filter VCF/BED/GFF inputs, use the relevant TAFFISH tool app upstream of
bioawk.

Bioawk can read gzip-compressed biological inputs only when `-c` mode is active,
matching the upstream README. Plain awk mode falls back to the original BWK awk
line reader.

</details>

## License and Citation

TAFFISH packaging: `Apache-2.0`.

Upstream license information: Lucent permissive license in bundled BWK awk source; upstream repository has no separate SPDX LICENSE file.

### Upstream

- homepage: <https://github.com/lh3/bioawk>
- release: <https://github.com/lh3/bioawk/releases/tag/v1.0>
- README/manual: <https://github.com/lh3/bioawk#readme>

### License

The TAFFISH app packaging files are licensed under Apache-2.0.

The packaged upstream bioawk source is derived from BWK awk and carries the
Lucent Technologies permissive notice in the source tree. The upstream
repository does not provide a separate SPDX-style `LICENSE` file; the extracted
notice is preserved in the image under
`/opt/bioawk/share/licenses/bioawk/LICENSE.Lucent`.

### Citing TAFFISH

Han K et al. [TAFFISH: shell-native command-level reproducibility for bioinformatics](https://doi.org/10.1093/bioinformatics/btag825). *Bioinformatics*. 2026;42(12):btag825.
