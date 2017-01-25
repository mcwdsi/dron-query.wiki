1. Make sure Maven is installed.
  - if Maven is not installed, make sure Homebrew is installed, then type "brew install maven" at the command line
  - if Homebrew is not installed, follow the directions here to install Homebrew: http://brew.sh/, then install Maven

2. Check out the repository.

3. At the top level directory, type "mvn compile"

4. Then try it out with "mvn exec:exec"

The program takes awhile to run: at the moment it has to download all of DrOn over the Internet (future enhancement is to enable running from locally downloaded DrOn files) and inference over the entire ontology.  In my experience, the entire thing takes about 10-15 minutes to run.

When it completes, there should be a .txt file created in the same directory (it's name will vary depending on which query you run) with the results.

The DL query it runs is specified in the pom.xml file at the moment.  Type "less pom.xml" (on OSX or Linux) to see it.
