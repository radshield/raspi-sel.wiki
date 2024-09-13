- [ ] test short-circuit vs non short-circuit runtimes
- [ ] replay-rerun of I/O intensive segments

# Meeting Notes w/ Yaniv
- [ ] Estimated # of bit flips as a function of time
- [ ] Another idea: checksums on computation
    - [ ] Run angr on some function, recording inputs and outputs
        - [ ] Inputs can be any use that has not been def-ed in the segment
        - [ ] How to figure out what the output is?
        - [ ] Run symbolic execution and record the output state of code segment
            - [ ] Find some way to simplify the symbolic value of the output and use that as a "checksum"
        - [ ] Avoids the alias analysis issue entirely
    - [ ] If we have library calls, we can intercept them with a wrapper and record the inputs
    - [ ] Then when we have the outputs, validate them using some simplified function of the original input

# Additional Thoughts
- [ ] Might want to explicitly target FSW offload/pure FSW use case
    - [ ] HotNets reviewers make a good point - HPC is not time-constrained
    - [ ] When we’re doing EDL or GNC time constraint could become a much bigger problem
- [x] Next rad hardening meeting with NASA will talk about a DSL for flight software as well
