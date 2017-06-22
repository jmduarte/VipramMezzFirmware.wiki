#Questions

* What is the difference between iInputA (the internal storage) and InputA?
* What is the purpose/origin of the additional 0bde values for InputA, InputB, ..., generated in the example test instructions? They are written after our 0fff values, written using `inputPattern.loadUniformPatterns(99, 27, 4095, 1);`.
* Is the [[MissCtr|https://github.com/jmduarte/VipramMezzFirmware/blob/Testing2017/TestingPackage2015/interface/pVIPRAM_inputBuilderClass.py#L617]] in pVIPRAM_InputBuilderClass.py used to check for matches? In that case, would it technically be a hit counter?
* What are the FALSE POSITIVES in some of the output files I am creating when I run the stress test?
* What should my expected match efficiency be when running stress tests? Right now, the majority of my tests cap at the 50-60% range, which differ from the log files under ntran where most tests are near 100% and quickly fall to 0%