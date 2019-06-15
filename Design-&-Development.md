I first setup an empty Maven project. No dependencies, just JRE 1.8 and JUnit.

I put the input and output samples content into two text files under src/test/resources.
Then I started writing unit tests, following a TDD approach. 

My `PackerTest` read each line from the sample input data file, pass it to the Packer.process method and compare the result with the corresponding output data file line. 

I met the main requirement of having a Packer.pack method by making it a caller of Packer.process. It reads from a file, whose absolute path is given as an argument. 

Packer.process perform three tasks: 
1. parse -and validate- the input string into a `Configuration` object;
2. use an `ISolver` implementation to obtain a `Solution` object;
3. format the solution content to a String, as per requirements;

Point no.2 involves a simple strategy design pattern implementation. 
I wrote a common interface for the "solver" classes, then implemented a couple of solvers, plugged into the `Packer` class (I would have used dependency injection in a real-world context). 

I tried to follow the SRP (Single-responsibility principle), too. For example, I created the `ConfigurationParser` class in order to decouple input data parsing logic from the rest of the application.

Finally, I added comments to the non-trivial code sections. 