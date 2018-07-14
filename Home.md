## Mendelian Simulation 2
Course Name: Object-Oriented C++
; Spring 2018

### Assignment
You are to write a simulation program to demonstrate the processes of inheritance incorporating the Mendelian laws of genetics and later information on chromosomal structure and gene linking. The design and implementation of this program must follow object-oriented design principles.

### Requirements
1. The simulation shall be able to define two "parent" organisms and their genotype for a test run. Data defining an organism shall consist of a name (given as a _genus species_, such as _Drosophila Melanogaster_), the number of chromosomes being simulated, the number and type of genes on each chromosome in the genotype, and data defining each gene. All data defining the two organisms shall be read from a data file which will be provided. The format of the data file is given below. Two sample data files will be provided. The application shall be capable of running with either data file or any other data file in the same basic format. A new data parser class will also be provided. The new data parser class will follow the Singleton Design Pattern.
2. The simulation shall represent the genotype of an organism as any number of instances of a chromosome object, each containing any number of gene objects. A chromosome will contain, at a minimum, the following information:
  * A collection of the genes in the chromosome
  * The specific phenotypes (displayed traits) represented by each allele of this gene, e.g. "Red Eyes" and "White Eyes".
  * An indicator as to which trait is the dominant trait.
  * A character to represent each allele. Note: A capital letter shall be used to represent a dominant trait and its corresponding lower case letter to represent the recessive trait of the pair.
  * A double specifying the percentage chance that this gene can cross over, i.e. swap places with its mate from the other chromosome in the pair.
3. After reading all data defining two parent organisms, the simulation shall then query the user for the number of offspring to generate. This can be in the range of 1 to 1000. A Mendelian cross between the two organisms shall then be performed taking into account the fact that some traits are linked and the chance of a crossover occurring. The results shall be printed on the screen. 

### Structural Requirements
1. Genes shall be represented following a variation of the Flyweight Design Pattern. In this, there shall be one instance of a "master gene" for each gene type. This object shall hold all the information defining a particular gene. To represent the genes in an organism, there shall be a simple "gene" class which has a reference to the master gene but only contains the specific allele characters for that instance of the gene.
2. The creation of instances of "master genes" and "genes" shall be encapsulated in a Gene Factory class, which is a simple factory. Note that a simple factory is not one of the design patterns, but it has some of the characteristics of the Factory Method and the Abstract Factory Design Patterns.
3. The creation of instances of chromosomes shall be encapsulated in a Chromosome Factory class, which is a simple factory. The Chromosome Factory shall use the Gene Factory to create genes for chromosomes.
4. The creation of instances of organisms shall be encapsulated in an Organism Factory class, which is a simple factory. The Organism Factory shall use the Chromosome Factory to create chromosomes for organisms. The organism factory shall contain a function which returns an instance of an organism with fully defined genotype. 
5. All of the factory classes shall be created following the Singleton Design Pattern.

**Preliminary Class Diagram, Class Outline, and Functionality Outline are included in Documentation folder.**