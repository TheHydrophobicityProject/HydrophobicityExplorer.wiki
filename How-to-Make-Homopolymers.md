**Using the powershell prompt, input a makePol string:**
     
**Flags:**
-n number of monomers

-m specifies the monomer (monomers in the monomer library can be entered by name; other monomers can be entered via SMILES string)

-i initiation group (if -i is not used the default is Hydrogen)

-t termination group (if -t is not used the default is Hydrogen)

-p prints graph of data

-c calculates the specified parameters (LogP, SA, Rg, etc)

**Polyethylene Homopolymer**
makePol -n 10 -m Ethylene -p -v -c LogP SA Rg 
