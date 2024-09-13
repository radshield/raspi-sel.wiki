# 8/31/2023
- [ ] Other focus: fault tolerance analysis pass
    - [ ] How much does an SEU in each value affect the final result
        - [ ] Get a list of values for each code segment, and use that to make judgement call
    - [ ] Value lifetime also kind of represents radiation risk?
- [ ] admin stuff
    - [ ] IEEE renewal
    - [x] undergrads for SEL data collection?
## Pseudocode
```
using MemorySSA, LLVM-IR

result_vars = map_final_result()

for each value in LLVM-IR:
    all_uses = traverse_and_record_uses(use_def_tree)
    if result_vars in all_uses:
        use_map[value] = all_uses
    else:
        use_map[value] = nullptr

for each use_list in use_map where use_list != nullptr:
    for result_var in result_vars:
        viable_paths += DFS(value, result_var)

    for viable_apth in viable_paths:
        do_error_propagation_calculation()
```

# 8/23/2023
- [ ] divide and conquer approach -> good argument?
    - [ ] some applications can be naturally resistant, so we will be mostly okay with some minor errors
        - [ ] take a subset of the HCE comparison step, and then use that to calculate an approximate score to compare to
        - [ ] probably a massively parallelizeable anyways, so we can just probably cheaply multithread
    - [ ] output of previous operations may influence future operations
        - [ ] in this case, may be safe to assume previous operations are verified by another method?
- [ ] Focus on trying to match control flow and data flow?
    - [ ] The higher match we have, the larger the subset of instructions we need to replicate

# 8/17/2023
- [ ] run the code once -> get runtime trace and get alias analysis done just once
- [ ] runtime signatures we can compare against? how to merge data and control flow
- [ ] data dependency graph that includes control flow
    - [ ] guess what the data is given a path -> constraint input given path taken
    - [ ] almost like entropy of your runtime trace -> what portions of the input can be fixed given graph info
    - [ ] can we modify the CFG to give us more information about the data flow?
    - [x] dongdong -> ask about fuzzing sampling theory
    - [ ] ask yaniv about program analysis approaches i can take
- [ ] LLVM bug? basic-aa pass fails when called through `opt`
- [ ] look into approximate computing again

# 8/10/2023
- [ ] how do we deal with the state explosion problem?
- [ ] too many possible states?

# 8/3/2023
- [ ] Do we need to include function calls in the control flow integrity tool?
    - [ ] Tested and the list of important values get super big -> using stuff like sin(), etc.
    - [ ] detect and abort if incorrect function is called
- [ ] how to present in-program minor correctness checking for the vs datacenter programs
- [ ] does the correctness of data affect control flow?
    - [ ] mergesort: yes -> less compression, better error detection
    - [ ] matrix multiplication: no -> more compression, better error detection
- [ ] Still hacking on syncing library
    - [ ] if we record the entire function trace, it takes up a lot of space
        - [ ] perhaps matching counts at each basic block? 4x # of BBs for storage
        - [ ] how do we prove this?
    - [ ] or maybe running in parallel and syncing is better
            - [ ] in that case, how do we deal with process i/o?
- [ ] error in code can just stop the execution
