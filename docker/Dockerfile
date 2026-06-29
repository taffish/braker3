FROM teambraker/braker3:v3.0.8@sha256:9cc53f0990f87c026c17a09893a3e8fb076f67504ac659ee8c5708318f451660 AS pruned

SHELL ["/bin/bash", "-o", "pipefail", "-c"]
USER root

RUN set -eux; \
    find /opt /home -path '*/.git' -type d -prune -exec rm -rf '{}' +; \
    rm -rf \
      /home/jovyan/.cache \
      /home/jovyan/.conda \
      /home/jovyan/.ipython \
      /home/jovyan/.jupyter \
      /home/jovyan/.local/share/jupyter \
      /home/jovyan/.npm \
      /home/jovyan/.yarn \
      /opt/conda/conda-bld \
      /opt/conda/pkgs \
      /tmp/* \
      /var/cache/apt/* \
      /var/lib/apt/lists/* \
      /var/tmp/*; \
    find /opt /usr/local /home -type d -name '__pycache__' -prune -exec rm -rf '{}' +; \
    find /opt /usr/local /home -type f \( -name '*.pyc' -o -name '*.pyo' \) -delete; \
    mkdir -p /opt/taffish/braker3; \
    { \
      echo "TAFFISH app: braker3 3.0.8-r1"; \
      echo "Upstream source: https://github.com/Gaius-Augustus/BRAKER/releases/tag/v3.0.8"; \
      echo "Base image: docker://teambraker/braker3:v3.0.8@sha256:9cc53f0990f87c026c17a09893a3e8fb076f67504ac659ee8c5708318f451660"; \
      echo "Slimming: removed source-control directories, user caches, temporary files, conda package cache, and Python bytecode; runtime tools and upstream docs/examples remain."; \
      echo "Note: BRAKER is deprecated upstream; BRAKER4 is the current upstream-recommended route for new workflows."; \
      echo "License boundary: BRAKER scripts are Artistic License; GeneMark-ETP is CC BY-NC-SA 4.0; third-party tools retain their own terms."; \
    } > /opt/taffish/braker3/source.txt

FROM scratch

COPY --from=pruned / /

LABEL org.opencontainers.image.title="TAFFISH braker3"
LABEL org.opencontainers.image.description="TAFFISH wrapper image for legacy BRAKER3 braker.pl 3.0.8"
LABEL org.opencontainers.image.source="https://github.com/taffish/braker3"
LABEL org.opencontainers.image.url="https://github.com/Gaius-Augustus/BRAKER"
LABEL org.opencontainers.image.version="3.0.8-r1"
LABEL org.opencontainers.image.licenses="Apache-2.0 AND Artistic-1.0 AND CC-BY-NC-SA-4.0"

ENV DEBIAN_FRONTEND=noninteractive
ENV CONDA_DIR=/opt/conda
ENV SHELL=/bin/bash
ENV HOME=/home/jovyan
ENV LC_ALL=en_US.UTF-8
ENV LANG=en_US.UTF-8
ENV LANGUAGE=en_US.UTF-8
ENV AUGUSTUS_CONFIG_PATH=/opt/Augustus/config/
ENV AUGUSTUS_BIN_PATH=/opt/Augustus/bin/
ENV AUGUSTUS_SCRIPTS_PATH=/opt/Augustus/scripts/
ENV GENEMARK_PATH=/opt/ETP/bin
ENV PATH=/opt/conda/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/opt/seqstats:/opt/cdbfasta:/opt/MakeHub:/opt/Augustus/scripts/:/opt/Augustus/bin/:/opt/TSEBRA/bin:/opt/MakeHub:/opt/BRAKER/scripts:/opt/ETP/bin:/opt/ETP/tools:/opt/ETP/bin/gmes/ProtHint/bin:/opt/ETP/bin/gmes:/opt/compleasm_kit
ENV TAFFISH_ENV=TAFFISH
ENV TAFFISH_NAME=braker3

SHELL ["/bin/bash", "-o", "pipefail", "-c"]
USER root
WORKDIR /work

RUN set -eux; \
    braker.pl --version 2>&1 | grep -Fx "braker.pl version 3.0.8" >/dev/null; \
    { braker.pl --help 2>&1 || true; } | grep -F "Pipeline for predicting genes with GeneMark-EX and AUGUSTUS" >/dev/null; \
    { braker.pl --help 2>&1 || true; } | grep -F -- "--genome=genome.fa" >/dev/null; \
    prothint.py --version 2>&1 | grep -F "prothint.py 2.6.0" >/dev/null; \
    augustus --version 2>&1 | grep -F "AUGUSTUS" >/dev/null; \
    command -v gmetp.pl >/dev/null; \
    command -v tsebra.py >/dev/null; \
    samtools --version 2>&1 | grep -F "samtools" >/dev/null; \
    bamtools --version 2>&1 | grep -F "bamtools" >/dev/null; \
    diamond version 2>&1 | grep -F "diamond" >/dev/null; \
    hisat2 --version 2>&1 | grep -F "hisat2-align-s version 2.2.1" >/dev/null; \
    stringtie --version 2>&1 | grep -Fx "2.2.1" >/dev/null; \
    gffread --version 2>&1 | grep -Fx "0.12.7" >/dev/null; \
    test -d /opt/BRAKER/docs; \
    test -d /opt/BRAKER/example; \
    test -d /opt/Augustus/config; \
    test -d /opt/Augustus/docs; \
    tmp=/tmp/taf-braker3-builder-check; \
    rm -rf "$tmp"; \
    mkdir -p "$tmp"; \
    printf ">ctg1\nATGAAATAG\n" > "$tmp/tiny.fa"; \
    cdbfasta "$tmp/tiny.fa" >/dev/null; \
    cdbyank "$tmp/tiny.fa.cidx" -a ctg1 > "$tmp/out.fa"; \
    grep -F ">ctg1" "$tmp/out.fa" >/dev/null; \
    grep -F "ATGAAATAG" "$tmp/out.fa" >/dev/null; \
    rm -rf "$tmp"

CMD ["bash"]
