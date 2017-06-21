# VIPRAM Mezzanine Firmware Wiki

This is the working document for the VIPRAM mezzanine firmware package.

## Table of Contents

1. [Installation instructions](#installation-instructions)
2. [Hooking up the mezzanine](#hooking-up-the-mezzanine)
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

## Loading the firmware
 * Set up ROOT: run 'setupHAL.sh'
 * To do so, you may type the following into the terminal:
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
The example test is coded in [[example1.py|https://github.com/jmduarte/VipramMezzFirmware/blob/Testing2017/TestingPackage2015/example1.py#L15]]. There, we load just one pattern.

This produces the following dat/tmp_i.txt input instruction file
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

## Running a stress test
Run
```bash
python Run_Original.py --odir dat --runStressTest --NStress 50 --freq 50 2>&1 | tee test_50_50.log
```