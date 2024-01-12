# Overview

At a high level Bashpile provides a modern Python like syntax with some ideas from Java.
The language compiles (transpiles) to Bash version 5 so it can run on virtually all Linux distros.

As a quick example a simple declaration like `x: float = 1 + .1` has to translate into roughly six lines, a command substitution and a work-around.  Bashpile is like having a built-in Bash Wizard who's consulted the dozens of StackOverflow pages to write robust and portable shell scripts.

# Features

We have so many [features](Features) that they need their own page.  Or you can see them in action with an [example script](Example-Script).

# Getting Started

There are two ways to run Bashpile.  Both of them need to be installed via Homebrew.

1. Install [Homebrew](https://brew.sh/) if it is not already installed
2. Ensure Homebrew's new `bin` directory is added to your path for non-interactive login Bash scripts 
   1. E.g. in ~/.bash_profile, ~/.bash_login, or ~/.profile, directly or indirectly.
3. Run `brew install michael-amiethyst/bashpile/bashpile`

## Run Directly

To run just a line you can run `bashpile -c "print('Hello World')"` or `echo "print('Hello World')" | bashpile -c` in a similar way to `bash -c`.

You can run a Bashpile script directly and have the compile happen in the background.  This is best for frequently changing scripts in an environment where Bashpile is installed.  You can create and run just like a Bash script but with a different shebang line:

1. Create the Bashpile script, such as:
    ```
    #!/usr/bin/env bashpile
    
    print("Hello World")
    // or run any normal command
    ls
    ```
2. Make it executable with `chmod 755 SCRIPT_NAME` or `sudo chmod 755 SCRIPT_NAME`
3. Run it with `./SCRIPT_NAME`

## Deployed 

You can also compile the script to a separate Bash script file for deployment.  This is for when you want to inspect the generated code, modify the script infrequently or run the code in an environment without Bashpile installed (e.g. a production system or a minimal virtual machine).  Create and run just like a Bash script but with the Bashpile compiler (bpc) on the shebang line:
1. Create the Bashpile script, such as:
    ```
    #!/usr/bin/env bashpilec
     
    print("Hello World")
    ```
2. Make it executable with `chmod 755 SCRIPT_NAME` or `sudo chmod 755 SCRIPT_NAME`
3. Run it with `./SCRIPT_NAME`
4. This will generate a `SCRIPT_NAME.bpt` file (BPT stands for Bashpile Translation)
5. Run the generated script with `./SCRIPT_NAME.bpt`.

## Shortcuts

`bashpile` is also known as the Bashpile Runner `bpr`.  `bashpilec` (like `javac`) is also known as the Bashpile Compiler `bpc`.

# Contributing

See [Contributing](Contributing).
