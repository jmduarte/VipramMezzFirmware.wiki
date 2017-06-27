# VIPRAM Mezzanine Firmware Wiki

This is the working document for the VIPRAM mezzanine firmware package.

## Table of Contents

1. [Installation instructions](#installation-instructions)
2. [Hooking up the mezzanine](#hooking-up-the-mezzanine)
3. [Compiling the firmware](#compiling-the-firmware)
3. [Loading the firmware](#loading-the-firmware)
3. [Setting up ChipScope PRO Analyzer](#setting-up-chipscope-pro-analyzer)
4. [Running an example test](#running-an-example-test)
4. [Running a stress test](#running-a-stress-test)

## Installation instructions

TODO

## Setting up the mezzanine
 * Plug in the power supply to the mezzanine.
 * Plug in Ethernet chord from the computer into the mezzanine.
 * Plug JTAG into the mezzanine (and the USB end into the computer).
 * Power Supply:
   * Turn on the 2nd (right-side) power supply. It should have the following settings:
     * Out 1: ~3.5 V
     * Out 2: ~12 V
   * Press shift and then press CURRENT ↑ / VOLTS ↑ to switch between Out 1 / Out 2
   * Press ON/OFF to toggle power current to the mezzanine. If the power supply is hooked up properly, a green light should be on underneath the mezzanine.

## Compiling the firmware (if needed)
```bash
 git clone https://github.com/nhanvtran/VipramMezzFirmware
 cp -r top_mezz mymezz1
 cd mymezz1
 source setup_environment.sh
 bash $REPOS_FW_DIR/ipbus/firmware/example_designs/scripts/setup.sh
 xtclsh $REPOS_BUILD_DIR/build_project.tcl
```
 * This will create top.bit file to be loaded into FPGA and all the axillary files (to check for timing constraints etc)

## Loading the firmware
 * Set up ROOT: run _setupHAL.sh_
 * To do so, type the following into the terminal:
```bash
source /home/ntran/Documents/VipramTesting2015/setupHAL.sh
```
## Setting up ChipScope PRO Analyzer
_Note: The following is not necessary to run tests on the mezzanine. You probably won't need this (I don't know what this is for)._  
Doing the following will launch ChipScope PRO Analyzer and set up its environment:
```bash
source /home/ntran/Documents/VipramTesting2015/VipramMezzFirmware/mymezz1/setup_environment.sh
analyzer &
```
 * In the ChipScope PRO Analyzer window, press "OK" twice
 * Go to JTAG Chain in the toolbar and select Xlink Platform USB Cable
 * Right click DEV:0 MyDeviceO under New Project > JTAG Chain
 * Choose "Configure"
 * Press "Select New File" and open /home/ntran/Documents/top.bit
 * Press "OK"
 * Wait for programming to complete (progress displayed in bottom-right corner)

## Running an example test
Open a new terminal and run the following:
```bash
source /home/ntran/Documents/VipramTesting2015/setupHAL.sh
python Run_Original.py --odir dat --runExampleTest 2>&1 | tee test_simple.log
```
This runs the example test found in [[example1.py|https://github.com/jmduarte/VipramMezzFirmware/blob/Testing2017/TestingPackage2015/example1.py#L15]]. `--odir dat` writes the instruction file to the _dat_ folder, and `2>&1 | tee test\_simple.log` writes the terminal display to _test\_simple.log_. The code for the example test can be seen below.
```python
def exampleTest(filename):
	inputPattern = inputBuilder("dat/"+filename+".root");
	inputPattern.initializeLoadPhase();
	inputPattern.loadUniformPatterns(99, 27, 4095, 1);
	inputPattern.initializeRunPhase( [1,0,0,0] );
	inputPattern.close();
        return inputPattern;
```
The mezzanine instructions written by `exampleTest()` are structured as [[follows|https://github.com/jmduarte/VipramMezzFirmware/blob/Testing2017/TestingPackage2015/interface/pVIPRAM_inputVisualizerClass.py#L103]]:

| `InputD_bit0` | `InputD` | `InputC_bit0`| `InputC`| `InputB_bit0` | `InputB` | `InputA_bit0` | `InputA` | `ColAdr` | `RowAdr` | `EventReset` | `LatchData` | `Primary` | `RunMode` | `Miss0` | `Miss1` | `Miss2` | `RequireLayerA` | `CheckData` | `dataExpected` | `compareNow` |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 0000 | 1 | 0000 | 1 | 0000 | 1 | 0000 | 000 | 000 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 11111111111111111111111111111111 | 0 |
|1|0fff|1|0fff|1|0fff|1|0fff|01b|063|0|0|1|0|0|0|0|0|0|11111111111111111111111111111111|0|
|1|0fff|1|0fff|1|0fff|1|0fff|01b|063|0|0|1|0|0|0|0|0|0|11111111111111111111111111111111|0|
|1|0fff|1|0fff|1|0fff|1|0fff|01b|063|0|1|1|0|0|0|0|0|0|11111111111111111111111111111111|0|
|1|0fff|1|0fff|1|0fff|1|0fff|01b|063|0|1|1|0|0|0|0|0|0|11111111111111111111111111111111|0|
|1|0fff|1|0fff|1|0fff|1|0fff|01b|063|0|0|1|0|0|0|0|0|0|11111111111111111111111111111111|0|
|1|0bde|1|0bde|1|0bde|1|0bde|01b|063|0|0|0|0|0|0|0|0|0|11111111111111111111111111111111|0|
|1|0bde|1|0bde|1|0bde|1|0bde|01b|063|0|0|0|0|0|0|0|0|0|11111111111111111111111111111111|0|
|1|0bde|1|0bde|1|0bde|1|0bde|01b|063|0|1|0|0|0|0|0|0|0|11111111111111111111111111111111|0|
|1|0bde|1|0bde|1|0bde|1|0bde|01b|063|0|1|0|0|0|0|0|0|0|11111111111111111111111111111111|0|
|1|0bde|1|0bde|1|0bde|1|0bde|01b|063|0|0|0|0|0|0|0|0|0|11111111111111111111111111111111|0|
|0|0000|0|0000|0|0000|0|0000|000|001|1|0|0|1|1|0|0|0|0|00000000000000000000000000000000|0|

Running the example test produces the following input instruction file in _/dat/tmp_i.txt_. This is written using the above structure, except hexadecimal is converted to binary and lines are reversed.
```
011111111111111111111111111111111000001000000000000000000000000000001000000000000000100000000000000010000000000000001
011111111111111111111111111111111000001001100011110111111111111110001111111111111000111111111111100011111111111110001
011111111111111111111111111111111000001001100011110111111111111110001111111111111000111111111111100011111111111110001
011111111111111111111111111111111000001101100011110111111111111110001111111111111000111111111111100011111111111110001
011111111111111111111111111111111000001101100011110111111111111110001111111111111000111111111111100011111111111110001
011111111111111111111111111111111000001001100011110111111111111110001111111111111000111111111111100011111111111110001
011111111111111111111111111111111000000001100011110110111101111010001011110111101000101111011110100010111101111010001
011111111111111111111111111111111000000001100011110110111101111010001011110111101000101111011110100010111101111010001
011111111111111111111111111111111000000101100011110110111101111010001011110111101000101111011110100010111101111010001
011111111111111111111111111111111000000101100011110110111101111010001011110111101000101111011110100010111101111010001
011111111111111111111111111111111000000001100011110110111101111010001011110111101000101111011110100010111101111010001
000000000000000000000000000000000000110011000000000000000000000000000000000000000000000000000000000000000000000000000
```

Note that the [[majority logic variable|https://github.com/jmduarte/VipramMezzFirmware/blob/Testing2017/TestingPackage2015/interface/pVIPRAM_inputBuilderClass.py#L438]] given as input to [[initializeRunPhase()|https://github.com/jmduarte/VipramMezzFirmware/blob/Testing2017/TestingPackage2015/interface/pVIPRAM_inputBuilderClass.py#L405]] is defined as [`Miss0`, `Miss1`, `Miss2`, `RequireLayerA`], where
* `Miss0` means we require all 4 CAM cells to match
* `Miss1` means we require at least 3 to match
* `Miss2` means we require at least 2 to match
* `RequireLayerA` means layer A is required to match

The above conditions, based on `majorityLogic`, are checked in the function [[checkLogicInternally()|https://github.com/jmduarte/VipramMezzFirmware/blob/Testing2017/TestingPackage2015/interface/pVIPRAM_inputBuilderClass.py#L617]]. Since `majorityLogic` is a binary array of form `[1, 1, 1, 1]`, it is possible to have multiple conditions necessary for finding a track. When these conditions are met, `bLogic` is set to true, and `if bLogic: self.iDataOut[i][j] = 1;`. iDataOut is the two-dimensional array which ...

`checkLogicInternally()` is called in [[checkPattern()|https://github.com/jmduarte/VipramMezzFirmware/blob/Testing2017/TestingPackage2015/interface/pVIPRAM_inputBuilderClass.py#L551]] after [[setInternalCams()|https://github.com/jmduarte/VipramMezzFirmware/blob/Testing2017/TestingPackage2015/interface/pVIPRAM_inputBuilderClass.py#L607]]. `setInternalCams()` checks for matching patterns based on the pattern array passed to `checkPattern` by looping through each index in the chip. If a match is found, the position's corresponding `iCamState` is set to 1:
```python
    def setInternalCams(self, pattern):
        for i in range(128):
            for j in range(32):
                if self.iInputA[i][j] == pattern[0]: self.iCamStateA[i][j] = 1;
                if self.iInputB[i][j] == pattern[1]: self.iCamStateB[i][j] = 1;
                if self.iInputC[i][j] == pattern[2]: self.iCamStateC[i][j] = 1;
                if self.iInputD[i][j] == pattern[3]: self.iCamStateD[i][j] = 1;
```

Next: add checkPattern() and see what new lines are added to the instructions


## Running a stress test
Run the following:
```bash
python Run_Original.py --odir dat --runStressTest --NStress 50 --freq 50 2>&1 | tee test_50_50.log
```
This runs a simulated stress test at NStress = 50% and frequency = 50.