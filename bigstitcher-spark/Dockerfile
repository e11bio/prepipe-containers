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
ARG MPICBG_REF=688e571be0fc18ec558faf3376a3935abefd332d
# The determinism property tests (pp-i51n4.5): for each fix they cover, a side branch holding the fork's head and its
# tests with only that fix taken out by hand. The build runs that fix's tests there and requires them to fail on their
# own assertions, in an exact count, then runs every test at the fork's head, where they must pass.
ARG MPICBG_RED_265B553_REF=d55541d5210295813e1a002d32e45e68e0b5d7a6
ARG MPICBG_RED_EDB6FC2_REF=1d847284937dde9528683ca1f37958ece37d5003
ARG MPICBG_RED_FB14753_REF=d2fe0a14ab0977c6bc4da1c7f6cef7b07ea58e80
# pp-i51n4.6's: RANSAC drawing from a generator of its own.
ARG MPICBG_RED_BCEEAAD_REF=c00610888ac906f7dc9480467c412cc79a1d40b7
ARG MVRECON_REPO=https://github.com/e11bio/multiview-reconstruction.git
ARG MVRECON_REF=c5f4b8309d1da4c395e28385ff7929667e694075
# The two commits that add the fork's own tests without their fixes: the build runs each test there and requires it
# to fail on its own assertion, then runs both at MVRECON_REF, where they must pass.
ARG MVRECON_RANSAC_RED_REF=1791a7675e2d5d414aa8912b7a6b7325de1e2cdd
ARG MVRECON_FILL_RED_REF=25bb3ea7446e4f4c6af2e335f8528c73bdfe4f31
# pp-pm328's: the commit that adds the test of a used view with no interest point list, before the fix.
ARG MVRECON_NOLIST_RED_REF=3e2734e4d172b262d2f1ef57632dd8d30b31413b
# The determinism property tests' red refs, as for mpicbg above.
ARG MVRECON_RED_A6F72097C_REF=775f2e865aeca930b12c3972e816540a270533f0
ARG MVRECON_RED_383D4ADB4_REF=4b08c1b54603e626184e99b4370cc58c6b7c3a3a
ARG MVRECON_RED_C66DFF885_REF=151378dc65e0e3cb11cbdb061c02c890089965c5
# pp-i51n4.6's: computeRANSAC seeded per call from its candidates.
ARG MVRECON_RED_44B4B4226_REF=31915c5f39cb2a53345986cbc3c337fe2b042284
ARG BIGSTITCHER_SPARK_REPO=https://github.com/e11bio/BigStitcher-Spark.git
ARG BIGSTITCHER_SPARK_REF=b27dabb99e758cca28bac288542ba2a229e00435
# The commit that adds the fork's test of match's result order without its fix: the build runs the test there and
# requires it to fail on its own assertion, then runs it at BIGSTITCHER_SPARK_REF, where it must pass.
ARG BIGSTITCHER_SPARK_ORDER_RED_REF=0446e9d8b7e46f4e585332df6cb88ed4dd580511
# The determinism property tests' red refs, as for mpicbg above.
ARG BIGSTITCHER_SPARK_RED_B2DA21D_REF=a17c0a3d39bb8a5fac76f54e7bbb96e3b0bfa6cd
ARG BIGSTITCHER_SPARK_RED_96ADEA7_REF=8f4393de26d8989f604506828de1fb83c19f6208
# pp-i51n4.2.5's: the commit that adds the test of --zstdChecksum, where the option is declared and does nothing.
ARG BIGSTITCHER_SPARK_CHECKSUM_RED_REF=6d29a910db9c4209aa4e813d0632c0c48799245d
# pp-pddaq's: the commit that adds the test of --preserveAnisotropy on the world side, before the fix.
ARG BIGSTITCHER_SPARK_ANISO_RED_REF=1032e71503f9fde7a415292aea57a9b9f3c75baf
# The versions the fork heads above install. The red refs were made on earlier heads, and their poms name earlier
# versions of the forks they build on, which this build does not install: every red build, and each green, is pointed
# at these instead (a -D property overrides the pom's). None of the reds tests what those versions changed.
ARG MPICBG_VERSION=1.6.7-e11.2
ARG MVRECON_VERSION=9.1.4-e11.4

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
ARG MVRECON_RANSAC_RED_REF
ARG MVRECON_FILL_RED_REF
ARG MVRECON_NOLIST_RED_REF
ARG BIGSTITCHER_SPARK_REPO
ARG BIGSTITCHER_SPARK_REF
ARG BIGSTITCHER_SPARK_ORDER_RED_REF
ARG MPICBG_RED_265B553_REF
ARG MPICBG_RED_EDB6FC2_REF
ARG MPICBG_RED_FB14753_REF
ARG MPICBG_RED_BCEEAAD_REF
ARG MVRECON_RED_A6F72097C_REF
ARG MVRECON_RED_383D4ADB4_REF
ARG MVRECON_RED_C66DFF885_REF
ARG MVRECON_RED_44B4B4226_REF
ARG BIGSTITCHER_SPARK_RED_B2DA21D_REF
ARG BIGSTITCHER_SPARK_RED_96ADEA7_REF
ARG BIGSTITCHER_SPARK_CHECKSUM_RED_REF
ARG BIGSTITCHER_SPARK_ANISO_RED_REF
ARG MPICBG_VERSION
ARG MVRECON_VERSION

# mpicbg 1.6.7-e11.2: release 1.6.7 + the disconnected-tile skip, the seeded and sorted tile order, the coloured
# schedule, insertion-ordered matches and RANSAC overloads that draw from a generator of their own. Its own two tests
# run; -am installs the parent pom too, which the multiview-reconstruction build needs to resolve this version.
# The determinism property tests (DeterminismPropertyTest) run red first, one red ref per fix (see the ARGs above).
WORKDIR /build/mpicbg
RUN git init -q . \
    && red() { git fetch -q --depth 1 ${MPICBG_REPO} "$1" && git checkout -q FETCH_HEAD \
        && { if mvn -B clean test -pl mpicbg -am "-Dtest=$2" -Dsurefire.failIfNoSpecifiedTests=false; then \
                echo "$2 passed at the red ref $1; it must fail there"; return 1; fi; } \
        && grep -q "$3" mpicbg/target/surefire-reports/*DeterminismPropertyTest.txt \
        && grep -q "$4" mpicbg/target/surefire-reports/*DeterminismPropertyTest.txt \
        && echo "red as it must be: $2 at $1"; } \
    && red ${MPICBG_RED_265B553_REF} 'DeterminismPropertyTest#aTilesMatchesIterateInTheOrderTheyWereAdded+theSameMatchesInTheSameOrderGiveABitIdenticalFit' \
        "Tests run: 2, Failures: 2, Errors: 0" "do not iterate in the order they were added" \
    && red ${MPICBG_RED_EDB6FC2_REF} 'DeterminismPropertyTest#oneThreadWithASeedIsBitIdenticalAcrossRunsAndTileOrders' \
        "Tests run: 1, Failures: 1, Errors: 0" "one thread with a seed gave different models" \
    && red ${MPICBG_RED_FB14753_REF} 'DeterminismPropertyTest#theColouredScheduleIsBitIdenticalWhateverTheThreadCount' \
        "Tests run: 1, Failures: 1, Errors: 0" "the coloured schedule gave different models" \
    && red ${MPICBG_RED_BCEEAAD_REF} 'DeterminismPropertyTest#aGivenGeneratorDecidesRansacsDrawsWhateverTheSharedOneDid+theOldSignaturesStillDrawFromTheSharedGenerator' \
        "Tests run: 2, Failures: 2, Errors: 0" "the old signature no longer draws as the new one does" \
    && git fetch -q --depth 1 ${MPICBG_REPO} ${MPICBG_REF} \
    && git checkout -q FETCH_HEAD \
    && mvn -B clean install -pl mpicbg -am \
        -Dtest='TileUtilConcurrentTest,TileUtilColoredTest,DeterminismPropertyTest' -Dsurefire.failIfNoSpecifiedTests=false -DfailIfNoTests=false

# multiview-reconstruction 9.1.4-e11.4: 9.1.4-e11.3 + the non-rigid fusion's views held still and grid donors, and a used
# view with no interest point list taken as one without points (pp-c2jqc, pp-pm328). 9.1.4-e11.3: release 9.1.4 + the stable link removal, the stable stitching-results XML, the
# per-instance link-removal floor, RANSAC seeded per call from its candidates, the RANSAC filter of before 9.1 (maxTrust
# 4, as mpicbg's 5-argument filterRansac; upstream's default is 3) and fill_value 0 on every zarr v2 pyramid level
# (upstream's is null); its pom names mpicbg 1.6.7-e11.2. The last two come with tests, run red first: each at the
# commit that adds it, without its fix, where it must fail on its own assertion (a pass, or a failure of any other kind,
# stops the build), then both at the fork's head, where they must pass; the property tests cover the rest.
WORKDIR /build/mvrecon
RUN git init -q . \
    && git fetch -q --depth 1 ${MVRECON_REPO} ${MVRECON_RANSAC_RED_REF} \
    && git checkout -q FETCH_HEAD \
    && { if mvn -B clean test -Dtest=RANSACDefaultFilterTest -Dsurefire.failIfNoSpecifiedTests=false -Dmpicbg.version=${MPICBG_VERSION}; then \
            echo "RANSACDefaultFilterTest passed against upstream's default maxTrust; it must fail there"; exit 1; fi; } \
    && grep -q "Tests run: 3, Failures: 2, Errors: 0" target/surefire-reports/*RANSACDefaultFilterTest.txt \
    && grep -q "dropped a match that mpicbg" target/surefire-reports/*RANSACDefaultFilterTest.txt \
    && echo "red as it must be: RANSACDefaultFilterTest against upstream's default maxTrust" \
    && git fetch -q --depth 1 ${MVRECON_REPO} ${MVRECON_FILL_RED_REF} \
    && git checkout -q FETCH_HEAD \
    && { if mvn -B clean test -Dtest=ZarrV2PyramidFillValueTest -Dsurefire.failIfNoSpecifiedTests=false -Dmpicbg.version=${MPICBG_VERSION}; then \
            echo "ZarrV2PyramidFillValueTest passed against the null fill value; it must fail there"; exit 1; fi; } \
    && grep -q "Tests run: 1, Failures: 1, Errors: 0" target/surefire-reports/*ZarrV2PyramidFillValueTest.txt \
    && grep -q "fill_value is not 0" target/surefire-reports/*ZarrV2PyramidFillValueTest.txt \
    && echo "red as it must be: ZarrV2PyramidFillValueTest against the null fill value" \
    && red() { git fetch -q --depth 1 ${MVRECON_REPO} "$1" && git checkout -q FETCH_HEAD \
        && { if mvn -B clean test "-Dtest=$2" -Dsurefire.failIfNoSpecifiedTests=false -Dmpicbg.version=${MPICBG_VERSION}; then \
                echo "$2 passed at the red ref $1; it must fail there"; return 1; fi; } \
        && grep -q "$3" target/surefire-reports/*DeterminismPropertyTest.txt \
        && grep -q "$4" target/surefire-reports/*DeterminismPropertyTest.txt \
        && echo "red as it must be: $2 at $1"; } \
    && red ${MVRECON_RED_A6F72097C_REF} 'DeterminismPropertyTest#theLinkRemovedIsTheSameWhateverTheTileOrder' \
        "Tests run: 1, Failures: 1, Errors: 0" "a different link was removed" \
    && red ${MVRECON_RED_383D4ADB4_REF} 'DeterminismPropertyTest#theStitchingResultsXmlIsTheSameWhateverTheInsertionOrder' \
        "Tests run: 1, Failures: 1, Errors: 0" "the stitching results XML differs" \
    && red ${MVRECON_RED_C66DFF885_REF} 'DeterminismPropertyTest#eachConvergenceStrategyKeepsItsOwnFloor' \
        "Tests run: 1, Failures: 1, Errors: 0" "making a second strategy changed the first one" \
    && red ${MVRECON_RED_44B4B4226_REF} 'DeterminismPropertyTest#aPairsInliersDoNotDependOnEarlierRansacCallsInTheJvm+aPairsInliersDoNotDependOnRansacCallsRunningAlongside' \
        "Tests run: 2, Failures: 2, Errors: 0" "computeRANSAC gave other inliers after" \
    && git fetch -q --depth 1 ${MVRECON_REPO} ${MVRECON_NOLIST_RED_REF} \
    && git checkout -q FETCH_HEAD \
    && { if mvn -B clean test -Dtest='NonRigidFixedViewsTest#aUsedViewWithNoInterestPointListHasNoPoints' -Dsurefire.failIfNoSpecifiedTests=false -Dmpicbg.version=${MPICBG_VERSION}; then \
            echo "NonRigidFixedViewsTest passed with a missing interest point list dereferenced; it must fail there"; exit 1; fi; } \
    && grep -q "Tests run: 1, Failures: 0, Errors: 1" target/surefire-reports/*NonRigidFixedViewsTest.txt \
    && grep -q "ViewInterestPointLists.contains(String)" target/surefire-reports/*NonRigidFixedViewsTest.txt \
    && echo "red as it must be: NonRigidFixedViewsTest with a missing interest point list dereferenced" \
    && git fetch -q --depth 1 ${MVRECON_REPO} ${MVRECON_REF} \
    && git checkout -q FETCH_HEAD \
    && mvn -B clean install -Dmpicbg.version=${MPICBG_VERSION} \
        -Dtest='RANSACDefaultFilterTest,ZarrV2PyramidFillValueTest,DeterminismPropertyTest,NonRigidFixedViewsTest' -Dsurefire.failIfNoSpecifiedTests=false -DfailIfNoTests=false \
    && echo "green: the fork's tests pass at its head"

# BigStitcher-Spark 0.1.6-e11.7: 0.1.6-e11.6 + the non-rigid fusion's views held still, grid donors, the grids' spacing,
# alpha and expansion as options, its reference points written out, and --preserveAnisotropy's scale on the world side
# (pp-c2jqc, pp-pddaq); its pom names multiview-reconstruction 9.1.4-e11.4. 0.1.6-e11.6: release 0.1.6 + --useWholeImage, the channel-extent fix, --minMaxError, the canonical
# pair order, the container check, detection's DoG edges and cells of before 0.1 (mirror-double, {128, 128, 64}),
# match's results in the canonical pair order and --zstdChecksum; its pom names the two forks above and n5-zarr 2.0.2.
# The last two come with tests, run red first: each at the commit that adds it, without its fix, where it must fail on
# its own assertions (a pass, or a failure of any other kind, stops the build), then at the fork's head, where they
# must pass. -Pfatjar attaches the Spark-free shaded jar with the classifier "cluster"; the plain jar beside it is NOT
# the one to ship.
WORKDIR /build/bigstitcher-spark
RUN git init -q . \
    && git fetch -q --depth 1 ${BIGSTITCHER_SPARK_REPO} ${BIGSTITCHER_SPARK_ORDER_RED_REF} \
    && git checkout -q FETCH_HEAD \
    && { if mvn -B clean test -Dtest=TestMatchResultOrder -Dsurefire.failIfNoSpecifiedTests=false -Dmultiview-reconstruction.version=${MVRECON_VERSION} -Dmpicbg.mpicbg.version=${MPICBG_VERSION}; then \
            echo "TestMatchResultOrder passed with the results gathered in collected order; it must fail there"; exit 1; fi; } \
    && grep -q "Tests run: 3, Failures: 2, Errors: 0" target/surefire-reports/*TestMatchResultOrder.txt \
    && grep -q "the gathered order depends on how the results were collected" target/surefire-reports/*TestMatchResultOrder.txt \
    && echo "red as it must be: TestMatchResultOrder with the results gathered in collected order" \
    && git fetch -q --depth 1 ${BIGSTITCHER_SPARK_REPO} ${BIGSTITCHER_SPARK_CHECKSUM_RED_REF} \
    && git checkout -q FETCH_HEAD \
    && { if mvn -B clean test -Dtest=TestZstdChecksum -Dsurefire.failIfNoSpecifiedTests=false -Dmultiview-reconstruction.version=${MVRECON_VERSION} -Dmpicbg.mpicbg.version=${MPICBG_VERSION}; then \
            echo "TestZstdChecksum passed with --zstdChecksum doing nothing; it must fail there"; exit 1; fi; } \
    && grep -q "Tests run: 8, Failures: 5, Errors: 0" target/surefire-reports/*TestZstdChecksum.txt \
    && grep -q "the number read back as wrong voxels" target/surefire-reports/*TestZstdChecksum.txt \
    && echo "red as it must be: TestZstdChecksum with --zstdChecksum doing nothing" \
    && red() { git fetch -q --depth 1 ${BIGSTITCHER_SPARK_REPO} "$1" && git checkout -q FETCH_HEAD \
        && { if mvn -B clean test "-Dtest=$2" -Dsurefire.failIfNoSpecifiedTests=false -Dmultiview-reconstruction.version=${MVRECON_VERSION} -Dmpicbg.mpicbg.version=${MPICBG_VERSION}; then \
                echo "$2 passed at the red ref $1; it must fail there"; return 1; fi; } \
        && grep -q "$3" target/surefire-reports/*TestSolverDeterminism.txt \
        && grep -q "$4" target/surefire-reports/*TestSolverDeterminism.txt \
        && echo "red as it must be: $2 at $1"; } \
    && red ${BIGSTITCHER_SPARK_RED_B2DA21D_REF} 'TestSolverDeterminism#theCanonicalPairOrderDoesNotDependOnTheInputOrder+theSameCorrespondencesInAnyOrderGiveABitIdenticalSolve' \
        "Tests run: 2, Failures: 2, Errors: 0" "order depends on the order they came in" \
    && red ${BIGSTITCHER_SPARK_RED_96ADEA7_REF} 'TestSolverDeterminism#minMaxErrorReachesTheIterativeStrategy' \
        "Tests run: 1, Failures: 1, Errors: 0" "did not reach the iterative methods" \
    && git fetch -q --depth 1 ${BIGSTITCHER_SPARK_REPO} ${BIGSTITCHER_SPARK_ANISO_RED_REF} \
    && git checkout -q FETCH_HEAD \
    && { if mvn -B clean test -Dtest='TestNonRigidFusionFixedViews#anisotropyScalesWorldZNotEachViewsOwnZ' -Dsurefire.failIfNoSpecifiedTests=false -Dmultiview-reconstruction.version=${MVRECON_VERSION} -Dmpicbg.mpicbg.version=${MPICBG_VERSION}; then \
            echo "TestNonRigidFusionFixedViews passed with the z scale appended; it must fail there"; exit 1; fi; } \
    && grep -q "Tests run: 1, Failures: 1, Errors: 0" target/surefire-reports/*TestNonRigidFusionFixedViews.txt \
    && grep -q "the box's top is the world's top / factor" target/surefire-reports/*TestNonRigidFusionFixedViews.txt \
    && echo "red as it must be: TestNonRigidFusionFixedViews with the z scale appended" \
    && git fetch -q --depth 1 ${BIGSTITCHER_SPARK_REPO} ${BIGSTITCHER_SPARK_REF} \
    && git checkout -q FETCH_HEAD \
    && mvn -B clean package -Pfatjar -Dmultiview-reconstruction.version=${MVRECON_VERSION} -Dmpicbg.mpicbg.version=${MPICBG_VERSION} \
        -Dtest='TestSparkFusionZarrChannelExtent,TestMatchResultOrder,TestSolverDeterminism,TestZstdChecksum,TestNonRigidFusionFixedViews' -Dsurefire.failIfNoSpecifiedTests=false -DfailIfNoTests=false \
    && cp target/BigStitcher-Spark-*-cluster.jar /build/app.jar \
    && echo "green: the fork's tests pass at its head"

# The jar must carry OUR forks, not released builds that happen to resolve first: each check names a member only the
# e11bio code has. The coloured schedule and seed, and RANSAC's overloads taking a generator (mpicbg); the per-instance
# floor, the RANSAC filter's default maxTrust of 4, the pyramid levels' fill value and RANSAC's per-call seed
# (multiview-reconstruction); the Solver's --minMaxError, detection's
# mirror-double edges, match's sorted results (inPairOrder sorts, which the red ref's does not) and the container's
# zstd checksum (containerCompression sets it, which the red ref's does not, and the command uses that method)
# (BigStitcher-Spark); and the renamed fusion class must be there. For e11bio pp-c2jqc it also checks the non-rigid
# fusion's views held still and grid donors: NonRigidTools' warpedWorldPosition (multiview-reconstruction) and
# SparkNonRigidFusion's referencePointRows, whose injectAnisotropy preconcatenates its scale (pp-pddaq; BigStitcher-Spark).
RUN javap -p -cp /build/app.jar mpicbg.models.TileUtil | grep -q "optimizeColored" \
    && javap -p -cp /build/app.jar net.preibisch.mvrecon.process.fusion.transformed.nonrigid.NonRigidTools | grep -q "warpedWorldPosition" \
    && javap -p -cp /build/app.jar net.preibisch.bigstitcher.spark.SparkNonRigidFusion | grep -q "referencePointRows" \
    && javap -c -p -cp /build/app.jar net.preibisch.bigstitcher.spark.SparkNonRigidFusion \
        | sed -n '/ injectAnisotropy(/,/^$/p' | grep -q "preconcatenateTransform" \
    && javap -p -cp /build/app.jar mpicbg.models.TileUtil | grep -q "defaultSeed" \
    && javap -p -cp /build/app.jar mpicbg.models.AbstractModel | grep -q "filterRansac(.*java.util.Random)" \
    && javap -p -cp /build/app.jar net.preibisch.mvrecon.process.interestpointregistration.pairwise.methods.ransac.RANSAC \
        | grep -q "seedOf" \
    && javap -p -cp /build/app.jar net.preibisch.mvrecon.process.interestpointregistration.global.convergence.SimpleIterativeConvergenceStrategy \
        | grep -q "getMinMaxError" \
    && javap -c -p -cp /build/app.jar net.preibisch.mvrecon.process.interestpointregistration.pairwise.methods.ransac.RANSACParameters \
        | grep -B1 "putstatic.*Field max_trust:D" | grep -q "double 4.0d" \
    && javap -p -cp /build/app.jar net.preibisch.mvrecon.process.n5api.N5ApiTools | grep -q "levelAttributes" \
    && javap -p -cp /build/app.jar net.preibisch.bigstitcher.spark.Solver | grep -q "minMaxError" \
    && javap -c -p -cp /build/app.jar net.preibisch.bigstitcher.spark.SparkInterestPointDetection | grep -q "extendMirrorDouble" \
    && ! javap -c -p -cp /build/app.jar net.preibisch.bigstitcher.spark.SparkInterestPointDetection | grep -q "extendMirrorSingle" \
    && javap -c -p -cp /build/app.jar net.preibisch.bigstitcher.spark.SparkGeometricDescriptorMatching \
        | sed -n '/ inPairOrder(/,/^$/p' | grep -q "java/util/ArrayList.sort" \
    && javap -c -p -cp /build/app.jar net.preibisch.bigstitcher.spark.Solver \
        | sed -n '/ inCanonicalPairOrder(/,/^$/p' | grep -q "java/util/List.sort" \
    && javap -c -p -cp /build/app.jar net.preibisch.bigstitcher.spark.CreateFusionContainer \
        | sed -n '/ containerCompression(/,/^$/p' | grep -q "setUseChecksums" \
    && javap -c -p -cp /build/app.jar net.preibisch.bigstitcher.spark.CreateFusionContainer \
        | sed -n '/ call() throws/,/^$/p' | grep -q "containerCompression" \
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
