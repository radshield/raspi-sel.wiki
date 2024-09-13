- [x] Real-world SPICE frame translation test
    - [x] 24.27 seconds of runtime
    - [x] Consistently ~700us difference between runtime of double/float
    - [x] Flamegraph shows no difference between calculations in NEON/VFP

- [x] see if we can hand-optimize matrix multiply and see perf?
    - [x] Check if optimizer still writes to memory in for loop -> YES
    - [x] Take a look at emitted LLVM bitcode and see if we can hand-rewrite it
    - [x] LLVM passes

- [x] How do we do the batch compute in a scheduled manner?
- [x] Try matrix multiply with FP8 and see
    - [x] Throughput does get better
- [x] Make the matrix wider, do the multiplication twice
    - [x] Fully optimized runs in about 8s, but the vectorization means it’s more vulnerable to radiation
- [x] Test runtime with double with just compiler optimization

- [x] Idea: duplicate instructions between different FPUs? SIMD/non-SIMD pipelines use different die areas so same performance and lesser risk
    - [x] Timing results for VFP + NEON: 30s, vs 16s for VFP and 20s for NEON -> 6s savings over running it twice
    - [x] Problematic for different architectures with different ISAs?
- [x] WD: ECC on storage is done on each page, either in the disk controller or the driver