FROM debian:12-slim AS builder

ARG BIOAWK_VERSION=1.0
ARG BIOAWK_SHA256=5cbef3f39b085daba45510ff450afcf943cfdfdd483a546c8a509d3075ff51b5
ENV DEBIAN_FRONTEND=noninteractive

RUN set -eux; \
    apt-get -o Acquire::Retries=5 update; \
    apt-get -o Acquire::Retries=5 install -y --no-install-recommends \
        bison \
        ca-certificates \
        curl \
        gcc \
        libc6-dev \
        make \
        zlib1g-dev; \
    rm -rf /var/lib/apt/lists/*

WORKDIR /tmp/bioawk-build

RUN set -eux; \
    curl -fsSL -o bioawk.tar.gz "https://github.com/lh3/bioawk/archive/refs/tags/v${BIOAWK_VERSION}.tar.gz"; \
    echo "${BIOAWK_SHA256}  bioawk.tar.gz" | sha256sum -c -; \
    mkdir src; \
    tar -xzf bioawk.tar.gz -C src --strip-components=1

WORKDIR /tmp/bioawk-build/src

RUN set -eux; \
    make bioawk; \
    strip bioawk; \
    install -Dm0755 bioawk /opt/bioawk/bin/bioawk; \
    install -Dm0644 README.md /opt/bioawk/share/doc/bioawk/README.md; \
    install -Dm0644 README.awk /opt/bioawk/share/doc/bioawk/README.awk; \
    install -Dm0644 FIXES /opt/bioawk/share/doc/bioawk/FIXES; \
    install -Dm0644 awk.1 /opt/bioawk/share/man/man1/bioawk.1; \
    mkdir -p /opt/bioawk/share/licenses/bioawk; \
    awk 'NR==1{p=1} p{print} p && index($0, "****************************************************************/"){exit}' main.c > /opt/bioawk/share/licenses/bioawk/LICENSE.Lucent; \
    { \
        echo "bioawk ${BIOAWK_VERSION}"; \
        echo "source=https://github.com/lh3/bioawk/archive/refs/tags/v${BIOAWK_VERSION}.tar.gz"; \
        echo "source_sha256=${BIOAWK_SHA256}"; \
        echo "upstream_tag=v${BIOAWK_VERSION}"; \
        echo "upstream_commit=5e8b41d099a0deae7a179d5a75a5f302835a233c"; \
        echo "build=source, gcc, bison/yacc, zlib"; \
        echo "upstream_license=Lucent permissive notice in bundled BWK awk source; no separate SPDX LICENSE file upstream"; \
    } > /opt/bioawk/share/doc/bioawk/source.txt

FROM debian:12-slim

LABEL org.opencontainers.image.title="bioawk" \
      org.opencontainers.image.description="TAFFISH wrapper for bioawk awk-style biological text processing" \
      org.opencontainers.image.source="https://github.com/lh3/bioawk" \
      org.opencontainers.image.licenses="Apache-2.0"

ARG BIOAWK_VERSION=1.0
ENV DEBIAN_FRONTEND=noninteractive

RUN set -eux; \
    apt-get -o Acquire::Retries=5 update; \
    apt-get -o Acquire::Retries=5 install -y --no-install-recommends \
        gzip \
        grep \
        libc-bin \
        zlib1g; \
    rm -rf /var/lib/apt/lists/*

COPY --from=builder /opt/bioawk /opt/bioawk

RUN set -eux; \
    ln -s /opt/bioawk/bin/bioawk /usr/local/bin/bioawk; \
    grep -F "source_sha256=5cbef3f39b085daba45510ff450afcf943cfdfdd483a546c8a509d3075ff51b5" /opt/bioawk/share/doc/bioawk/source.txt >/dev/null; \
    bioawk --version 2>&1 | grep -Fx "awk version 20110810" >/dev/null; \
    { bioawk -c help 2>&1 || true; } | grep -F "fastx:" >/dev/null; \
    tmp=/tmp/taf-bioawk-build-check; \
    rm -rf "$tmp"; \
    mkdir -p "$tmp"; \
    cd "$tmp"; \
    printf '>seq1 comment one\nACGTN\n>seq2\nNNAA\n' > seq.fa; \
    bioawk -c fastx '{print $name":"length($seq)":"revcomp($seq)}' seq.fa > fastx.txt; \
    grep -Fx 'seq1:5:NACGT' fastx.txt >/dev/null; \
    gzip -c seq.fa > seq.fa.gz; \
    bioawk -c fastx '{print $name}' seq.fa.gz > gz.txt; \
    grep -Fx 'seq2' gz.txt >/dev/null; \
    printf '@HD\tVN:1.6\n@SQ\tSN:chr1\tLN:100\nr001\t0\tchr1\t7\t60\t4M\t*\t0\t0\tACGT\tIIII\n' > aln.sam; \
    bioawk -c sam '{print $qname":"$rname":"$pos":"$seq}' aln.sam > sam.txt; \
    grep -Fx 'r001:chr1:7:ACGT' sam.txt >/dev/null; \
    ldd "$(command -v bioawk)" > /tmp/taf-bioawk-ldd.txt; \
    if grep -F "not found" /tmp/taf-bioawk-ldd.txt; then exit 1; fi; \
    rm -rf "$tmp" /tmp/taf-bioawk-ldd.txt

ENV TAFFISH_ENV=TAFFISH \
    TAFFISH_NAME=bioawk \
    TAFFISH_VERSION=${BIOAWK_VERSION} \
    TAFFISH_RELEASE=1

WORKDIR /work
