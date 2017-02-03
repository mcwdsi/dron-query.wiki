These instructions are for OSX.  Instructions for other operating systems are under development, but steps 3-5 are OS independent.

1. Make sure Java is installed.  
 - if Java is not installed, make sure Homebrew is installed, then type "brew install java" at the command line
  - if Homebrew is not installed, follow the directions here to install Homebrew: http://brew.sh/, then install Java

2. Make sure Maven is installed.
 - if Maven is not installed, then type "brew install maven" at the command line

3. Check out this dron-query repository.

4. At the top level directory, type "mvn compile"

5. Then try it out with "mvn exec:exec" (N.B. You may ignore the SFL4J and log4j warnings)

The program takes awhile to run: at the moment it has to download all of DrOn over the Internet (future enhancement is to enable running from locally downloaded DrOn files) and inference over the entire ontology.  Typically, the entire thing takes about 10-15 minutes to run using the Hermit reasoner.

When it completes, there should be a .txt file created in the same directory (it's name will vary depending on which query you run) with the results.

The DL query it runs is specified in the pom.xml file at the moment.  Type "less pom.xml" (on OSX or Linux) to see it.
