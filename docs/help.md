taf-bioawk 1.0-r1

Purpose:
  Bioawk v1.0 is BWK awk extended for common biological text formats,
  including FASTA/FASTQ, SAM, VCF, BED, GFF, header-named tables, and gzip
  input when -c mode is used.

Usage:
  taf-bioawk -- --help
  taf-bioawk --version
  taf-bioawk bioawk --version
  taf-bioawk bioawk -c help
  taf-bioawk bioawk -c fastx -f program.awk reads.fa

Command mode:
  command_mode is enabled. Use the explicit upstream executable form:

    taf-bioawk bioawk -c fastx -f program.awk reads.fq

  For option-leading arguments without the executable name, use --:

    taf-bioawk -- -c fastx -f program.awk reads.fq

  Put awk programs in files and pass them with upstream -f. Current TAFFISH
  generated-shell argv handling is not reliable for inline awk one-liners that
  contain spaces, $, braces, parentheses, or quotes.

Common formats:
  -c fastx   FASTA/FASTQ fields: $name, $seq, $qual, $comment
  -c sam     SAM fields: $qname, $flag, $rname, $pos, $mapq, $cigar, ...
  -c vcf     VCF fields: $chrom, $pos, $id, $ref, $alt, $qual, ...
  -c bed     BED fields: $chrom, $start, $end, $name, $score, ...
  -c gff     GFF fields: $seqname, $source, $feature, $start, $end, ...
  -c hdr     Name table columns from the first input line.
  -t         Use tab as both input and output delimiter.

Examples:
  List supported field names. Upstream prints the table and exits nonzero:
    taf-bioawk bioawk -c help

  FASTA lengths:
    printf '{print $name "\t" length($seq)}\n' > lengths.awk
    taf-bioawk bioawk -c fastx -f lengths.awk genome.fa

  Reverse complement FASTA:
    printf '{print ">"$name; print revcomp($seq)}\n' > revcomp.awk
    taf-bioawk bioawk -c fastx -f revcomp.awk in.fa

  Read gzip-compressed FASTQ:
    taf-bioawk bioawk -c fastx -f lengths.awk reads.fq.gz

  SAM filtering:
    printf 'and($flag, 4)\n' > unmapped.awk
    taf-bioawk bioawk -c sam -f unmapped.awk alignments.sam

  VCF header-derived sample columns:
    printf '{print $_CHROM,$POS,$sampleA}\n' > sample.awk
    grep -v '^##' variants.vcf | taf-bioawk bioawk -tc hdr -f sample.awk

Packaged commands:
  bioawk    upstream bioawk executable.

Inputs:
  Plain text FASTA/FASTQ, SAM, VCF, BED, GFF, tabular files, stdin streams,
  and gzip-compressed biological inputs in -c mode.

Outputs:
  Whatever the selected awk program prints to stdout or files.

Boundaries:
  This app packages bioawk only. It does not include samtools, bcftools,
  bedtools, reference genomes, annotation databases, or workflow scripts.
  Upstream bioawk --version reports the BWK awk core version; taf-bioawk
  --version reports the TAFFISH package version tied to upstream tag v1.0.
  Use -f program.awk for non-trivial awk code in TAFFISH wrapper calls.

Detailed documentation:
  https://github.com/lh3/bioawk#readme
  https://github.com/lh3/bioawk/releases/tag/v1.0

Wrapper options:
  taf-bioawk --help       Show this TAFFISH help.
  taf-bioawk --version    Show the TAFFISH package version.
  taf-bioawk --compile    Print the generated runner.
  taf-bioawk -- --help    Pass option-leading arguments to the default command.

License:
  TAFFISH app packaging: Apache-2.0.
  Upstream source: Lucent permissive notice in bundled BWK awk source; no
  separate SPDX-style LICENSE file is provided upstream.
