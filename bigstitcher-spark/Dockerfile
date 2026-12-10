# BigStitcher-Spark 0.1.6 with the e11bio fixes, built against the e11bio multiview-reconstruction (9.1.4) and mpicbg
# (1.6.7) forks, on Spark 4.1.2 and Java 21 (e11bio preprocessing pipeline, pp-i51n4.1). Every upstream
# BigStitcher-Spark release from 0.1.0 needs Java 21 and Spark 4.1 (spark-core_2.13 4.1.2, provided by this base).

# The Spark base, pinned by digest: its tag is mutable, and a rebuild must not move it silently. It is the build of
# JaneliaSciComp/containers' ome-zarr branch, spark/4.1.2-scala2.13-java21-ubuntu24.04 (an OCI index digest, read from
# GHCR on 2026-12-10).
ARG SPARK_BASE=ghcr.io/janeliascicomp/spark:4.1.2-scala2.13-java21-ubuntu24.04@sha256:58cbd733449ed058e17ff81b517f2c7226b99969307531615cde2f14fb0bf669

# Each fork is fetched at a full commit (CI: from GitHub). A local build points the *_REPO args at file:// URLs of
# local clones mounted into the build (podman build -v <clones>:/src:ro), so nothing has to be pushed first. Declared
# before the first FROM so that the runtime stage can label the image with the commits it was built from.
ARG MPICBG_REPO=https://github.com/e11bio/mpicbg.git
ARG MPICBG_REF=715a4d705997351e9d2e4a1d46863c859cb9445b
ARG MVRECON_REPO=https://github.com/e11bio/multiview-reconstruction.git
ARG MVRECON_REF=14c00eacbde5fc4e73b52d2ab02bb1a825100764
ARG BIGSTITCHER_SPARK_REPO=https://github.com/e11bio/BigStitcher-Spark.git
ARG BIGSTITCHER_SPARK_REF=35e9564e616333c60ec66a3a5aee8b3998aae20a

# Stage 1: the three forks, with JDK 21. None needs JavaFX any more (multiview-reconstruction removed it in
# e29fbca60, so the Zulu FX JDK 8 of the 8.0.0 builds is gone). The official Maven image, pinned by digest (Maven
# 3.9.11 on Temurin 21, Ubuntu 24.04): pom-scijava-base 22 asks for Maven 3.6.3 or later and the parents for JDK 21.
FROM docker.io/library/maven:3.9.11-eclipse-temurin-21@sha256:6fdc855a6ed81d288ca7ca37ac6ff5e9308b612485c0801d70b25a858c83d237 AS builder
RUN apt-get update -y && apt-get install -y git \
    && rm -rf /var/lib/apt/lists/* \
    && git config --global --add safe.directory '*'

ARG MPICBG_REPO
ARG MPICBG_REF
ARG MVRECON_REPO
ARG MVRECON_REF
ARG BIGSTITCHER_SPARK_REPO
ARG BIGSTITCHER_SPARK_REF

# mpicbg 1.6.7-e11.1: release 1.6.7 + the disconnected-tile skip, the seeded and sorted tile order, the coloured
# schedule and insertion-ordered matches. Its own two tests run; -am installs the parent pom too, which the
# multiview-reconstruction build needs to resolve this version.
WORKDIR /build/mpicbg
RUN git init -q . \
    && git fetch -q --depth 1 ${MPICBG_REPO} ${MPICBG_REF} \
    && git checkout -q FETCH_HEAD \
    && mvn -B clean install -pl mpicbg -am \
        -Dtest='TileUtilConcurrentTest,TileUtilColoredTest' -Dsurefire.failIfNoSpecifiedTests=false -DfailIfNoTests=false

# multiview-reconstruction 9.1.4-e11.1: release 9.1.4 + the stable link removal, the stable stitching-results XML and
# the per-instance link-removal floor; its pom names mpicbg 1.6.7-e11.1.
WORKDIR /build/mvrecon
RUN git init -q . \
    && git fetch -q --depth 1 ${MVRECON_REPO} ${MVRECON_REF} \
    && git checkout -q FETCH_HEAD \
    && mvn -B clean install -DskipTests

# BigStitcher-Spark 0.1.6-e11.1: release 0.1.6 + --useWholeImage, the channel-extent fix, --minMaxError, the canonical
# pair order and the container check; its pom names the two forks above and n5-zarr 2.0.2. -Pfatjar attaches the
# Spark-free shaded jar with the classifier "cluster"; the plain jar beside it is NOT the one to ship.
WORKDIR /build/bigstitcher-spark
RUN git init -q . \
    && git fetch -q --depth 1 ${BIGSTITCHER_SPARK_REPO} ${BIGSTITCHER_SPARK_REF} \
    && git checkout -q FETCH_HEAD \
    && mvn -B clean package -Pfatjar \
        -Dtest='TestSparkFusionZarrChannelExtent' -Dsurefire.failIfNoSpecifiedTests=false -DfailIfNoTests=false \
    && cp target/BigStitcher-Spark-*-cluster.jar /build/app.jar

# The jar must carry OUR forks, not released builds that happen to resolve first: each check names a member only the
# e11bio code has. The coloured schedule and seed (mpicbg), the per-instance floor (multiview-reconstruction) and the
# Solver's --minMaxError (BigStitcher-Spark); and the renamed fusion class must be there.
RUN javap -p -cp /build/app.jar mpicbg.models.TileUtil | grep -q "optimizeColored" \
    && javap -p -cp /build/app.jar mpicbg.models.TileUtil | grep -q "defaultSeed" \
    && javap -p -cp /build/app.jar net.preibisch.mvrecon.process.interestpointregistration.global.convergence.SimpleIterativeConvergenceStrategy \
        | grep -q "getMinMaxError" \
    && javap -p -cp /build/app.jar net.preibisch.bigstitcher.spark.Solver | grep -q "minMaxError" \
    && javap -p -cp /build/app.jar net.preibisch.bigstitcher.spark.SparkFusion > /dev/null \
    && echo "fat jar carries the e11bio BigStitcher-Spark, multiview-reconstruction and mpicbg"

# Stage 2: the runtime image
FROM ${SPARK_BASE}

ARG MPICBG_REF
ARG MVRECON_REF
ARG BIGSTITCHER_SPARK_REF

LABEL \
    org.opencontainers.image.title="BigStitcher Spark (E11 prepipe)" \
    org.opencontainers.image.description="BigStitcher-Spark 0.1.6 built against the e11bio multiview-reconstruction and mpicbg forks, on Spark 4.1.2 / Java 21" \
    org.opencontainers.image.authors="andrewc@e11.bio" \
    org.opencontainers.image.source="https://github.com/e11bio/prepipe-containers" \
    org.opencontainers.image.licenses="GPL-2.0-or-later" \
    bio.e11.prepipe.mpicbg-ref="${MPICBG_REF}" \
    bio.e11.prepipe.mvrecon-ref="${MVRECON_REF}" \
    bio.e11.prepipe.bigstitcher-spark-ref="${BIGSTITCHER_SPARK_REF}"

USER root

RUN apt-get update -y || (sleep 30 && apt-get update -y) && \
    apt-get install -y --fix-missing \
        libblosc1 libblosc-dev \
        libzstd1 libzstd-dev libhdf5-dev && \
    rm -rf /var/lib/apt/lists/*

# /opt/scripts/runapp.sh (from the Janelia base image) expands ${additional_spark_config[@]} unquoted (still so in the
# 4.1.2 base, runapp.sh:83), so any --spark-conf value containing a space - two -D java options, say - is word-split
# and reaches spark-submit as stray arguments, which makes it print its usage and exit 1. That is how the solver's
# schedule/seed properties are passed, so quote it. The grep fails the build if the script changes shape and the sed
# silently stops matching.
RUN sed -i 's|^\( *\)${additional_spark_config\[@\]}$|\1"${additional_spark_config[@]}"|' /opt/scripts/runapp.sh \
    && grep -qF '"${additional_spark_config[@]}"' /opt/scripts/runapp.sh

WORKDIR /app
COPY --from=builder /build/bigstitcher-spark/LICENSE /app/LICENSE
COPY --from=builder /build/app.jar /app/app.jar
