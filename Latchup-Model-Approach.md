
- [x] subsections for eval section
    - [x] accuracy
    - [x] vs baselines (why they don’t work)
    - [x] overhead (overhead negligible during workload, some during idle)
        - [x] CPU power state
        - [x] won’t affect real workloads
- [x] snapdragon core, how to

- [x] look into passive observer prototype
    - [x] minimal interface:
        - [x] 1KB logs - exact file locations
        - [x] 1 byte to encode: reboot counter?
    - [x] 1-command install and run

- [x] Smaller shunt resistors do not affect correctness (another 1hr test)
    - [x] Because we use a running minimum, random current spikes are accounted for
- [x] I2C bandwidth usage should be very doable
    - [x] Raspberry Pi I2C has 400 Kb/s speed
    - [x] INA3221 in High-speed mode can go up to 400 Kb/s
    - [x] At 1 measurement per millisecond, with about 7-8 bytes per channel, at most 64 Kb/s will be needed,
    - [x] Just 6.25% of total bandwidth

- [x] 24 1hr runs, because storage space on Pi is bad
    - [x] Collected data over 960 hrs = 40 days of tests basically
    - [x] 0.0015 false positive rate
    - [x] 0 false negative rate
    - [x] MTTF of 22 hours

- [x] Reduced MTTF due to false positive to once every 22 hours -> 0.002 FP rate

- [x] Two models for detection? one for idle and one for workloads
        - [x] Heuristic: running average over 3 minutes of data, 1% FP rate
    - [x] Model trained only on idle works much better for idle - 0.097 Mean Average Error
    - [x] Model trained on both workload and idle doesn’t do too well on just idle data

- [x] Forced quiescence - similar approach to forced context switches
    - [x] Detect natural idles and reset timer then
    - [x] Very useful for Cryptosat workloads
- [x] Measure runtime/current draw/CPU before/after using system
    - [x] Consistently basically no performance impact currently on SPICE benchmarks
- [x] see if model can minimize the cooldowns being done
    - [x] on idle: 10% FP rate per 3-minute window
    - [x] on typical workload: 5% FP rate per 3-minute window
- [x] test baseline of forced cooldown every 2 mins

- [x] look at current draw of writes with O_DIRECT
- [x] test adding a latchup and seeing how model behaves
- [x] inject the baseline and see if we can do that

- [x] look at thrashing detection/other OS metrics
    - [x] look at flamegraph of syscalls during thrashing
    - [x] iostat: see if performance impact big
- [x] wider detection window

- [ ] graph of estimate vs real current
- [x] try building linear model
    - [x] take moving average of input values
        - [x] training data - sample more frequently
        - [x] kalman filter?

- [ ] time series validation - estimated/real current
    - [ ] validate on a second run of the Pi
- [ ] normalize features between 0/1 and then put into model
    - [ ] outliers would screw up predictor in the future

- [ ] look at how ratios affect
    - [ ] normalize against CPU
    - [x] normalize to min/max
- [ ] see if we can build a predictor just on CPU frequency
    - [ ] see if predictor can be applied against memory
    - [x] linear regression on CPU/memory utilization
    - [x] check numactl single core to see if frequency matters
- [ ] page faults
- [ ] PCA on results
- [x] Pin memory bandwidth test to one core, and then look at how it performs
- [x] add HW cache events
    - [x] instrument read/write?
- [x] performance impact of logging program
    - [x] tested against timed FFTW benchmarks, zero impact due to low sampling rate


- [ ] false positives?
- [x] look into other hardware counters, scheduler?
- [x] tom anderson's student on treehouse: trying to do energy consumption prediction by performance counter events
- [x] look into energy profiling previous work for raspberry pi - predicting battery consumption of apps on phone - maybe 10-15 years ago
    - [x] write-up how integral doesn't directly translate (previous work is on battery consumption)
    - [x] scheduler optimizing for battery
- [x] power capping in datacenters - microsoft tries to cap the power of a datacenter rack (bin-capping)