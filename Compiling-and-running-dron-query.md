1. Make sure Maven is installed.
  - if Maven is not installed, make sure Homebrew is installed, then type "brew install maven" at the command line
  - if Homebrew is not installed, follow the directions here to install Homebrew: http://brew.sh/, then install Maven

2. Check out the repository.

3. At the top level directory, type "mvn compile"

4. Then try it out with "mvn exec:exec"

The DL query it runs is specified in the pom.xml file at the moment.  Type "less pom.xml" to see it.
