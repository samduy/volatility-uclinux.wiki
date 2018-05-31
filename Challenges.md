While doing the project, we tackled 4 main challenges.
* Generate input files to make a uClinux profile (related to Step 1).
* Implement new Address Space for uClinux in Volatility (Step 2).
* Fixed issues with Linux signatures (Step 3,4).
* Fixed issues with how plugin works (Step 7)

### Challenge 1:  Creating a new profile

#### Challenge

![Creating a new profile](./Slide7.PNG)
Some source code compilation is needed (to generate modules.o), then using another tool: dwarfdump to generate the file.
Require physical access to the machine.
Many embedded systems removed this file (and all the debug symbols information).

#### Solution
For the first phase, we decided to utilize QEMU with the original source code of uClinux. (Machine: ARM Versatile PB. uClinux version: 20160919 release, v4.4.0).

### Challenge 2: Implement new Address Space for uClinux in Volatility

#### Challenge

#### Solution

### Challenge 3: Fixed issues with Linux signatures

#### Challenge

#### Solution

### Challenge 4: Fixed issues with how plugin works

#### Challenge

#### Solution