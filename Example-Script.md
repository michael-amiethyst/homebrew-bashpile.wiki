The Bashpile Runner (bpr.bps) uses many of the currently supported features.  `////` are comments added for this page and normal comments `//` are the original comments.

```java
#!/usr/bin/env bpr
//// After install you can use `bashpile` or `bpr` to run a script directly from the shebang line

//// We have some BashpileDocs here for how to deploy the script during the development of Bashpile
/**
 * Deploy with `bin/bpc --outputFile=bin/bpr bin/bpr.bps`
 */

//// Here we see a combining of an inline (Bashpile's version of Command Substitution, with the same syntax) with a literal string
// get script directory and jar location
jarPath: str = $(dirname "${BASH_SOURCE[0]}") + "/bashpile.jar"

//// Here we have a Shell String where we 'drop into' Bash scripting.  If statements in Bashpile were not implemented yet at the time of writing this script.
// if $1 is the default blank value then unset the ERR trap and trigger an error with help text from the jar
#(
    //// Bashpile adds a `set -e` to the top of the script to report accesses to unset variables, but in this case we are checking if the variable is set or not
    if [ -z "${1:-}" ]; then
        //// we provide some extra debugging information with an ERR trap, but we're triggering one on purpose so don't need to debug it
        trap - ERR
        java -jar "$jarPath"
        exit $?
    fi
)

//// this creates statement will ensure that the file referred to be translatedFilename will be deleted after the block is completed, including on error or CTRL-C or `kill`
//// it's roughly equivalent to Java's try-with-resources statement, and can be used for lockfiles as well
// last line of the jar's output is the generated Bash script
translatedFilename: str = #(
    java -jar "$jarPath" "$1" | tail --lines 1
) creates translatedFilename:
    //// we have more shell strings for literal Bash commands
    #(shift)
    //// A simple print
    print("Start of " + translatedFilename)
    #(chmod 755 $translatedFilename)
    #("$translatedFilename" "$@")
```

This script didn't have anonymous blocks, functions or function forward declarations.