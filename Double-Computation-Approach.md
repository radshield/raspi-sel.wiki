- [x] talking about workloads
    - [x] key insight: “piles”, reliance on the same cachelines is an issue
    - [x] black box/white box -> reliability frontier
    - [x] duplicate not protected compute, minimize costly I/O
    - [x] cross/check because no executor uses overlapping resources etc.
    - [x] workflow: scheduling (developer specifies dependencies)
        - [x] for these workloads, blocked out

- [x] open problem: hard-to-adapt interface requiring developer time limits adoption
- [x] how do we make this more generally usable?

- [x] Use case #3: Image processsing
    - [x] Every block conflicts with N^2 other blocks

- [x] Use case #2: Compression
    - [x] each block needs the last 32KB of the preceding block

- [x] Use case #1: Encryption
    - [x] simplest: blocks are all independent of each other
    - [x] radiation source side channel for encryption

- [x] Key blockers
    - [x] How do scheduling? Maybe don't use graph approach

- [x] Metrics to examine
    - [x] Fault tolerance (area x runtime)
    - [x] Power consumption
    - [x] Heat generation
    - [x] Runtime overhead

- [x] Use cases
    - [x] Encryption - libtomcrypt on 1MB buffers
    - [x] Packet processing - Pattern matching on packet buffers
    - [x] Signals processing - FFTW (test both NEON/VFP)
    - [x] Compression - 7zip extract
    - [x] Machine Learning - OpenCV DNN?
    - [x] Image processing - HCE program

- [x] Graph coloring algorithms for scheduling
    - [x] Most previous work use scheduling algorithms similar to bin packing
        - [x] Undirected graphs aren’t really used to represent dependencies in MapReduce, etc.
- [x] Directed graph of dependencies, with bidirectional arrows as conflicts?
    - [x] Invert and create cliques vs k-coloring?
    - [x] Not helpful, since we need to re-consolidate after each computation
        - [x] Re-consolidation also helps us with checkpoint-and-restart

- [x] Graph of conflicting items to account for continuous distributions
- [x] n-coloring algorithm to distribute jobs
- [x] 3 challenges at each stage
    - [x] Job distribution: how to validate distribution algorithm? We might not even need to tho
    - [x] Cache-aware TMR on compute
    - [x] Checksum aggregation/minimizing runtime of vulnerable sections

- [x] Apache Spark on Compute Devices
    - [x] ~250MB overhead from JVM
    - [x] ~500MB overhead from Apache Spark at idle
    - [x] Might not be great for devices with only 2-4GB of RAM

- [x] Examining system registers in QEMU
    - [x] SP: immediately segfaults
    - [x] LR: segfaults on return
    - [x] PC: hangs or segfaults
    - [x] CPSR: no effect (status register, maybe effects only show up on math computation)
    - [x] FPSCR: no effect (FP status register, maybe effects only show up on math computation)
    - [x] FPSID: no effect (config info register)
    - [x] FPEXC: no effect (config info register)

- [x] synchronizing compute across multiple cores
    - [x] compute/store segments with comparison logic
    - [x] Multithread with different cache access patterns works on Intel
        - [x] 15% overhead in DMR vs single run
        - [x] 20% overhead in TMR vs single run
        - [x] 50% runtime improvement on multithread with cache clearing too?
    - [x] But not on Snapdragon 801 CPU?
        - [x] Same runtime between sequential and multithreaded

- [x] Apache Spark
    - [x] Reads/writes to/from memory in an immutable way, which might be aligned with what we want?

- [x] New approach: duplicate compute and protect memory?
    - [x] Compiler-Directed Differential Checksums - already done
    - [x] Performance of this seems to be shit though, since you’ll need to update checksums at every step

- [x] Register allocation types
    - [x] OpenCV: Checked H,S,D,V vectors in OpenCV
        - [x] Heavy-tailed distribution across all floating-point types
    - [x] SPICE: Checked H,S,D vectors since compiled for ARM32
        - [x] At most 8 used across all operations

- [x] Testing HCE runtime with/without NEON
    - [x] With NEON: 32 s
    - [x] Without NEON: 174s
    - [x] Vector processing may be required for some use cases

- [x] Testing HCE with using 1/2 of all registers
    - [x] No performance difference
