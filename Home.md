Welcome to the SV_Randomization wiki!

This repo contains codes for demonstrating some randomization and constrained randomization capabilities of systemverilog. The codes available in this repo and a short description on them is given below,

1. sumConstraint.sv - Constraint to set only 9 bits as one in a address bus of width 32.
2. adjBitsNotOne.sv - Similar to sumConstraint.sv, it sets any 9 bits with the 32 bit address as one, but also makes sure no adjacent bits are one.
3. nonRptVar.sv - Constraint to generate two 8 bit values which are not the same.
4. uniqGroups.sv - There is a 7 bit variable. Every time it is randomized, 3 groups need to be picked that are unique and less than 32. That variable being one among these three groups.
5. randomizeNonRandVar.sv - This demonstrates different approaches to randomize a non-random variable. If the base class in a project has a non random variable and it gets extended as the project grows. If there is a need to randomize the old non-random variable.
6. nonRptSeqData.sv - Constraint to create non repetitive data by remembering the history. It uses two methods. Method1 create random numbers, stores in an array before the test starts and can be used when required. This uses the systemverilog method "unique" to generate non-repetitive numbers. Method2 creates one random number at a time. While generating it looks at the already generated numbers which are stored in a queue and ensures no repetitive numbers are generated.
7. mutExclFlds.sv - This code demonstrates how to generate mutually exclusive fields in a class and some weighted distribution. In this example, the class consists of command type and intention to write. Command type can be No Operation, ReaD, WRite and WRite with RESPponse. Write intention can be Write or No Write. There can be two types of stimulus - All good stimulus, which does not generate NOPs and create a write intention with read command etc. Another type of stimulus the generates good as well as bad stimulus, which can generate errors like read command with write intent. Mutually exclusive character of stimulus is demonstrated with the constraint where W as wr intent is not generated with RD as command.
8. dynArrySize.sv - Constraint to generate random size of a dynamic array. In this case, a data packet with variable length need to be created, every time it is randomized. The length and the contents of the array are both randomized here.

