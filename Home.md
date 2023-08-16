Welcome to the bashpile wiki!

[Contributing](Contributing)

# Features

We have so many features that they need their own page: [Features](Features).

# Getting Started

There are two ways to run Bashpile.  Both of them need to be installed via Homebrew.

1. Install [Homebrew](https://brew.sh/) if it is not already installed
2. Ensure Homebrew's new `bin` directory is added to your path for non-interactive login Bash scripts 
   1. E.g. in ~/.bash_profile, ~/.bash_login, or ~/.profile, directly or indirectly.
3. Run `brew install michael-amiethyst/bashpile/bashpile`

## Run Directly

You can run a Bashpile script directly and have the compile happen in the background.  This is best for frequently changing scripts in an environment where Bashpile is installed.

1. Install [Homebrew](https://brew.sh/) if it is not already installed
   1. Ensure Homebrew's new `bin` directory is added to your path for non-interactive login Bash scripts 
   2. E.g. in ~/.bash_profile, ~/.bash_login, or ~/.profile, directly or indirectly.
2. Run `brew install michael-amiethyst/bashpile/bashpile`
3. Create and run just like a Bash script but with a different shebang line:
   1. Create the Bashpile script, such as:
       ```
       #!/usr/bin/env bashpile
    
       print("Hello World")
       ```
   2. Make it executable with `chmod 755 SCRIPT_NAME` or `sudo chmod 755 SCRIPT_NAME`
   3. Run it with `./SCRIPT_NAME`

## Deployed 

You can also compile the script to a separate Bash script file for deployment.  This is for when you want to inspect the generated code, modify the script infrequently or run the code in an environment without Bashpile installed (e.g. a production system or a minimal virtual machine).

1. Install [Homebrew](https://brew.sh/) if it is not already installed
2. Run `brew install michael-amiethyst/bashpile/bashpile`
3. Create and run just like a Bash script but with the Bashpile compiler (bpc) on the shebang line:
    1. Create the Bashpile script, such as:
        ```
        #!/usr/bin/env bpc
     
        print("Hello World")
        ```
    2. Make it executable with `chmod 755 SCRIPT_NAME` or `sudo chmod 755 SCRIPT_NAME`
    3. Run it with `./SCRIPT_NAME`
    4. This will generate a `SCRIPT_NAME.bpt` file (BPT stands for Bashpile Translation)
    5. Run the generated script with `./SCRIPT_NAME.bpt`.

# Contributing

See [Contributing](Contributing).
