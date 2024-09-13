# Setup

Install (see quickstart) to ensure the needed dependencies are installed.  Pull the code with HTTPS and commit with GitHub Desktop or personal token.

If running on Windows, see the wiki pages for [Windows Home](Windows-Home-with-IntelliJ-Ultimate) and [Windows Pro](Windows-Pro-with-IntelliJ-Community-Edition).  If you have neither Intellij Ultimate nor Windows Pro you can use these docs to help you figure out how to use the IDE
of your choice and contribute your findings and docs with a pull request.

# Architecture

The core of the language is the Antlr4 Lexer and Parser in src/main/antlr4.  Antlr parses the Bashpile script into a parse tree and we use a visitor pattern on the tree in BashpileMain.  The visitor (BashpileVisitor) builds up a Translation object.  Each visit call (e.g. BashpileVisitor.visitIdExpression(context)) returns a Translation object that represents that node.  Parent nodes typically create a Translation from the child node Translations.  Those translations have a body, a preamble and type data.  A preamble is Bashscript that needs to be run before the body of the translation.  This is to support the Subshell Workaround and Nested Command Substitution Workarounds (see below).

The BashpileVisitor delegates the implementation of visiting to a TranslationEngine with only the BashTranslationEngine being supported at this time.

# Concepts

* Inlines - Inlines are the Bashpile version of Bash Command Substitutions.  Bashpile both supports Inlines and implements other features with Command Substitutions so we needed to distinguish them.  Also Inlines are much faster to say.

# Create a branch

1. Increment version
    1. Update pom.xml with new version
    2. Update Formula/bashpile.rb
        1. Add TODO to end of the 'url' field to increment to new version before PR
        2. Change 'head'->'branch' to your new branch name.  Add a TODO to change back to develop before PR
    3. Update changelog with new version
2. Implement your feature or bugfix
    1. testrig TODO
    2. testrig tokens TODO
    3. Build with Maven, Ensure that 'BASHPILE_HOME' is set to where you put this repo and PATH is correct as well (e.g. with GNU getopt first)
        1. `mvn clean verify -Dmaven.test.skip=true -f pom.xml`
        2. `mvn clean verify -Dskip.surefire.tests=true -f pom.xml`
        3. `mvn clean verify -Dskip.failsafe.tests=true -f pom.xml`
3. Test with brew install
    1. Install with the local formula
        1. `brew uninstall bashpile; brew install --HEAD Formula/bashpile.rb` from the base directory of the project
        2. The debug version is `HOMEBREW_NO_INSTALL_FROM_API=1 brew install --build-from-source --verbose --debug --HEAD Formula/homebrew-bashpile.rb`
    2. If successful, bump the version in bashpile.rb, delete the TODO and checkin

# Create a PR

TODO

# After Merge

1. Publish release with your version
2. Run bin/deploy to deploy to brew

# Workarounds

## Subshell Workaround
Subshell errored exit codes are ignored in Bash despite all configurations.  This workaround explicitly propagates errored exit codes.
TODO more detail

## Nested Command Substitution Workaround
TODO