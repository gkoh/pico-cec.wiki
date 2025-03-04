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

Fuzz testing will infinitely send dodgy CEC frames to the target until an error occurs, to run:
```
cec-compliance --skip-info --remote 4 --test-fuzzing
```
and hit 'CTRL-C' to stop.

> [!WARNING]
> Be careful with fuzz testing and the host target.
> As `pico-cec` is also an HID device, the fuzzing eventually manages to generate valid `User Control Pressed` CEC messages, such as this:
> ```
> [    451823] 01 -> 04: [User Control Pressed][9]
> ```
> but without a corresponding `User Control Released` message, `9` is spammed continuously to the connected system.

## Test Configuration

### Hardware Requirements
* 1x `pico-cec`
* 1x Raspberry Pi (with CEC) (RPi 400 used here)
* 1x TV or HDMI Display
* 1x USB-C cable
* 2x HDMI cable

### Topology
```mermaid
graph LR;
    PWR[Power Source/Computer] --USB-C--> pico-cec;
    RPI[Raspberry Pi] --HDMI--> pico-cec;
    pico-cec --HDMI--> HDMI[HDMI Display];
```

### Test Execution
The Raspberry Pi needs to be installed with a Linux distribution along with the `cec-ctl` and `cec-compliance` tools.
These are typically available in the `v4l-utils` package.

In this configuration, LibreELEC is used, which includes all the necessary software.

On the Raspberry Pi, issue the following:
```
$ cec-ctl --tv
$ cec-ctl --show-topology
Driver Info:
	Driver Name                : vc4_hdmi
	Adapter Name               : vc4-hdmi-0
	Capabilities               : 0x0000010e
		Logical Addresses
		Transmit
		Passthrough
		Connector Info
	Driver version             : 6.6.70
	Available Logical Addresses: 1
	DRM Connector Info         : card 0, connector 32
	Physical Address           : 1.0.0.0
	Logical Address Mask       : 0x4000
	CEC Version                : 2.0
	Vendor ID                  : 0x000c03 (HDMI)
	OSD Name                   : 'TV'
	Logical Addresses          : 1 (Allow RC Passthrough)

	  Logical Address          : 14 (Specific)
	    Primary Device Type    : TV
	    Logical Address Type   : TV
	    All Device Types       : TV
	    RC TV Profile          : None
	    Device Features        :
		None

	System Information for device 4 (Playback Device 1) from device 14 (Specific):
		CEC Version                : 1.3a
		Physical Address           : 3.0.0.0
		Primary Device Type        : Playback
		Vendor ID                  : 0x0010fa, 4346
		OSD Name                   : 'Pico-CEC'
		Power Status               : On

	Topology:

	    1.0.0.0: Specific
	    3.0.0.0: Playback Device 1
```

Note `pico-cec` has been detected and identified on the CEC bus as '3.0.0.0: Playback Device 1'.
`Playback Device 1` maps to a logical address of `4`.

To run compliance:
```
$ cec-compliance --skip-info --remote 4
< lots of stuff, see below>
```

## Results
As of v0.2.2, `pico-cec` is now able to pass cec-compliance testing and survives one hour of fuzz testing.
In the run, there is one warning, which is interpreted as 'expected' as the test configuration did not involve a television.
There are a number of 'OK (unexpected)' as the original CEC handler was designed for audio systems.

```
# cec-compliance --version
cec-compliance 1.26.1
# cec-compliance --skip-info --remote 4

Find remote devices:
	Polling: OK

Network topology:
	System Information for device 4 (Playback Device 1) from device 1 (Recording Device 1):
		CEC Version                : 1.3a
		Physical Address           : 2.0.0.0
		Primary Device Type        : Playback
		Vendor ID                  : 0x0010fa, 4346
		OSD Name                   : 'Pico-CEC'
		Power Status               : On

testing CEC local LA 1 (Recording Device 1) to remote LA 4 (Playback Device 1):
	Core:
	    Feature aborts unknown messages: OK
	    Feature aborts Abort message: OK

	Give Device Power Status feature:
	    Give Device Power Status: OK
	    Report Device Power Status: OK (Presumed)

	System Information feature:
	    Polling Message: OK
	    Give Physical Address: OK
	    Give CEC Version: OK
	    Get Menu Language: OK (Not Supported)
	    Set Menu Language: OK (Presumed)
	    Give Device Features: OK (Not Supported)

	Vendor Specific Commands feature:
	    Give Device Vendor ID: OK

	Device OSD Transfer feature:
	    Set OSD Name: OK (Presumed)
	    Give OSD Name: OK

	OSD String feature:
	    Set OSD String with default timeout: OK (Not Supported)

	Remote Control Passthrough feature:
	    User Control Pressed: OK (Presumed)
	    User Control Released: OK (Presumed)

	Device Menu Control feature:
	    Menu Request: OK (Not Supported)
	    User Control Pressed: OK (Presumed)
	    User Control Released: OK (Presumed)

	Deck Control feature:
	    Give Deck Status: OK (Not Supported)
	    Give Deck Status Invalid Operand: OK (Not Supported)
	    Deck Control: OK (Not Supported)
	    Deck Control Invalid Operand: OK (Not Supported)
	    Play: OK (Not Supported)
	    Play Invalid Operand: OK (Not Supported)

	Tuner Control feature:
	    Tuner Control: OK (Not Supported)

	One Touch Record feature:
	    Record TV Screen: OK (Not Supported)
	    Record On: OK (Not Supported)
	    Record On Invalid Operand: OK (Not Supported)
	    Record Off: OK (Not Supported)

	Timer Programming feature:
	    Set Analogue Timer: OK (Not Supported)
	    Set Digital Timer: OK (Not Supported)
	    Set Timer Program Title: OK (Not Supported)
	    Set External Timer: OK (Not Supported)
	    Clear Analogue Timer: OK (Not Supported)
	    Clear Digital Timer: OK (Not Supported)
	    Clear External Timer: OK (Not Supported)
	    Set Timers with Errors: OK (Not Supported)
	    Set Overlapping Timers: OK (Not Supported)

	Capability Discovery and Control feature:
	    CDC_HEC_Discover: OK (Not Supported)

	Dynamic Auto Lipsync feature:
	    Request Current Latency: OK (Not Supported)
	    Request Current Latency with invalid PA: OK

	Audio Return Channel feature:
	    Initiate ARC (RX): OK (Not Supported)
	    Initiate ARC (TX): OK (Not Supported)

	System Audio Control feature:
	    Request Short Audio Descriptor: OK (Not Supported)
	    Set System Audio Mode (directly addressed): OK (Presumed)
	    Set System Audio Mode (broadcast on): OK (Presumed)
	    System Audio Mode Status: OK (Unexpected)
	    System Audio Mode Request (on): OK (Unexpected)
	    Give System Audio Mode Status: OK (Unexpected)
	    Give Audio Status: OK (Unexpected)
	    User Control Pressed (Volume Up): OK (Presumed)
	    User Control Pressed (Volume Down): OK (Presumed)
	    User Control Pressed (Mute): OK (Presumed)
	    User Control Pressed (Restore Volume Function): OK (Presumed)
	    User Control Pressed (Mute Function): OK (Presumed)
	    User Control Released (Audio): OK (Presumed)
	    Set System Audio Mode (broadcast off): OK (Presumed)
	    System Audio Mode Request (off): OK (Unexpected)

	Audio Rate Control feature:
	    Set Audio Rate: OK (Not Supported)

	Routing Control feature:
	    Active Source: OK (Presumed)
	    Request Active Source: OK
	warn: cec-test.cpp(475): Expected Active Source or Set Stream Path reply to Inactive Source
	    Inactive Source: OK (Unexpected)
		>>> Sending Set Stream Path and waiting for reply. This may take up to 60 s.
	    Set Stream Path: OK (Presumed)

	Standby/Resume and Power Status:
		>>> Sending Standby message.
		>>> Waiting for new stable power status. This may take up to 60 s.
		>>> No transient state reported, stable state Standby after 0 s
	    Standby: OK
		>>> Sending Standby message.
		>>> Checking for power status change. This may take up to 60 s.
	    Repeated Standby message does not wake up: OK
	    Standby: Feature aborts unknown messages: OK
	    Standby: Feature aborts Abort message: OK
	    Standby: Polling Message: OK
	    Standby: Give Device Power Status: OK
	    Standby: Give Physical Address: OK
	    Standby: Give CEC Version: OK
	    Standby: Give Device Vendor ID: OK
	    Standby: Give OSD Name: OK
	    Standby: Get Menu Language: OK (Not Supported)
	    Standby: Give Device Features: OK (Not Supported)
		>>> Sending Active Source message.
		>>> Checking for power status change. This may take up to 60 s.
	    No wakeup on Active Source: OK
		>>> Wait for device to wake up
		>>> Waiting for new stable power status. This may take up to 60 s.
		>>> No transient state reported, stable state On after 0 s
	    Wake up: OK
	    Deck Eject Standby Resume: OK (Not Supported)
	    Deck Play Standby Resume: OK (Not Supported)
	    Record Standby Active Source: OK (Not Supported)
	    Record Standby Inactive Source: OK (Not Supported)

	Post-test checks:
	    Recognized/unrecognized message consistency: OK

Total for vc4_hdmi device /dev/cec0: 84, Succeeded: 84, Failed: 0, Warnings: 1
```