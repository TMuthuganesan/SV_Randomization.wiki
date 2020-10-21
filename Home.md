Welcome to the SV_Randomization wiki!

This repo contains codes for demonstrating some randomization and constrained randomization capabilities of systemverilog. The codes available in this repo and a short description on them is given below,

1. sumConstraint.sv - Constraint to set only 9 bits as one in a address bus of width 32.
2. adjBitsNotOne.sv - Similar to sumConstraint.sv, it sets any 9 bits with the 32 bit address as one, but also makes sure no adjacent bits are one.
3. nonRptVar.sv - Constraint to generate two 8 bit values which are not the same.
4. uniqGroups.sv - There is a 7 bit variable. Every time it is randomized, 3 groups need to be picked that are unique and less than 32. That variable being one among these three groups.
5. randomizeNonRandVar.sv - This demonstrates different approaches to randomize a non-random variable. If the base class in a project has a non random variable and it gets extended as the project grows. If there is a need to randomize the old non-random variable.
