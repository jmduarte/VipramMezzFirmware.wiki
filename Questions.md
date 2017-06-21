#Questions

* What is the difference between iInputA (the internal storage) and InputA?
* What is the purpose/origin of the additional 0bde values for InputA, InputB, ..., generated in the example test instructions? They are written after our 0fff values, written using `inputPattern.loadUniformPatterns(99, 27, 4095, 1);`.
* Is the MissCtr in [[pVIPRAM_InputBuilderClass.py|https://github.com/jmduarte/VipramMezzFirmware/blob/Testing2017/TestingPackage2015/interface/pVIPRAM_inputBuilderClass.py#L617]] used to check for matches? In that case, would it technically be a hit counter?