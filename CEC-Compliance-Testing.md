# Summary

Some Linux systems (eg. Raspberry Pi) integrate HDMI CEC hardware which can be exploited to conduct CEC compliance testing.
This test suite is part of the `v4l-utils` package and provides two primary functions:
* testing a CEC target's compliance with the specification
* fuzz testing to probe robustness

# `cec-compliance`

To conduct the core test (using a Raspberry Pi), invoke the following:
```
cec-compliance --skip-info --remote 4 --test-core
```
where '4' is the logical address of the target.

To run the full battery of tests:
```
cec-compliance --skip-info --remote 4
```

Fuzz testing will send infinitely dodgy CEC frames to the target until an error occurs, to run:
```
cec-compliance --skip-info --remote 4 --test-fuzzing
```
and hit 'CTRL-C' to stop.