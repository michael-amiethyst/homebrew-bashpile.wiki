# Features

We will go into details from simple language features like Types to complex ones like Functions.

## Comments and Documentation Blocks

```
// Comments are supported
/*
    Multiline comments
    are supported.
*/

/**
 * BashpileDocs are like JavaDocs.
 * They are treated like comments for now.
*/
```

## Whitespace ignoring

The Bash command `export var = value` fails because of the spaces around the equals, but a Bashpile assign can be `var: type = value` (types explained below). E.g.

```
x: int = 42
_hello: str = "world"
```

## Strong Typing

We have strong tying where it makes sense.  We have an "unknown" type that matches everything when the type isn't
specified and can't be determined at compile time.  We have type casting (see below) as well.

## Print()
You can use an easy `print()` line.  E.g.

```
print(42)
action: str = "To boldly go"
print(action)
// or, if you need to export
advice: exported str = "Don't panic"
// you can tag variables as readonly (currently not enforced, but on the roadmap)
isThisAwesome: readonly exported bool = true
```

## Easy Calculations

You can use floating point math easily as well as parenthesis.  This means that in Bashpile parenthesis do not spawn a sub-shell, unless you are in a Shell String (see below).  So you can have a statement like: `print(3.14 * (1 + 2))`.

## Automatic 'Strict Mode'
We setup the [Unofficial Bash Strict Mode](http://redsymbol.net/articles/unofficial-bash-strict-mode/) automatically.  We add a `set -Eeuo pipefail` at the top of the generated Bash script (and an [ERR trap](https://disconnected.systems/blog/another-bash-strict-mode/)) for easy debugging.  If undesired you can disable with Shell Strings (see below).

## Anonymous Blocks and automatic Lexical Scoping

With a simple
```
block:
    pythonLikeBlocks: float = 1.0
```
you can declare an anonymous block (like a function with no name) and all declarations within will be lexically scoped
(undefined outside the block).

## Conditionals

```
myVar: str
if unset arguments[1]:
    // arguments[1] the equivalent of $1.  Bashpile favors readability over being pithy
    myVar = arguments[1]
else:
    myVar = "default"

if isEmpty otherVar:
    // do something, isNotEmpty also a keyword

if fileExists "/tmp/rando.txt":
    // for any type of file (e.g. also directory)

if #(cat filename | grep regex >/dev/null):
    // do something when regex found

if (5 - 5):
    print("This is run because Bashpile is using the Bash convention of 0 being true, and anything else is false")
    // even though this is the opposite of C and most languages

if not (5 - 5):
    print("This is not run")

if 4 < 5 and 7 >= 9:
    print("This translation actually needs to use two work-arounds that you don't need to worry about")
```

## Simplified Functions

In bashpile you can return strings or ints from functions easily.  Bashpile handles the portability of the syntax, subshell complexities and exit code quirks of Bash for you.

### Tags for functions and anonymous blocks

You can tag functions with the syntax

```
function myFunction(myFloat: float, myString: string) ["tag1" "tag2" "etc"] -> int:
    ...
```

Future tooling will pick up on these embedded comments.  
Tag functions for a given data flow, a layer or whatever you can think of!
They can be used similar to Java Annotations as well.

### Function forward declarations

In Bash, you need to declare a (helper) function before you can use it.  This leads to constructions like:

```
helperFunction() {
    ... $1 ... $2 ...
}

someLargeFunction() {
    ...
    helperFunction $x $y
}
```

Now you can declare a function beforehand and implement it where it makes sense:
```
function helperFunction(arg1: int, arg2: int) -> int

function someLargeFunction() ["mainFlow"]:
   ...
   helperFunction(x, y)
   
function helperFunction(arg1: int, arg2: int) -> int:
    ... arg1 ... arg2
    ...
print("args are also lexically scoped and undefined here")
```

This helps let the code flow more naturally from top to bottom.

## Shell Strings

For regular commands you can simply type them as normal if they are the entire line or 
use `#(command)` syntax to pass the command directly to the shell.  
This is similar to how in C/C++ you can "drop into" assembly.  E.g. 
```
pwd
// or
currentWorkingDirectory: str = #(pwd) // we translate this into a command substitution as needed
```

`sed` commands need to be double escaped, as in `#(sed -i "s/sha256 \\".\\+\\?\\"/sha256 \\"$sha256sum\\"/" $formulaPath)`

```
myFilename: str = "/tmp/tmp.txt"
fileContents: str = $(cat $myFilename)
// you can nest this syntax too
slurpString: str = $(cat $(echo $myFilename))
```

Note that in Bash version 5 you can't nest command substitutions directly.  Bashpile takes care of any workaround.

## Type Casting

At compile time the type of a Shell String or Inline can't be determined.  You can provide the type with a similar
syntax to declaring a variable.

```
fileContents: str = $(cat $filename)
// you can nest this syntax too
#(export filename=/tmp/tmp.txt)
slurpString: str = "Temporary file contents: " + $(cat $(echo $filename)): str
```

## Create statements

Similar to Java's try-with-resources you can declare a block like:
```
#(command) creates "filename":
    slurpString: str = #(cat $filename)
// filename will be deleted from the filesystem here

// if you figure out the filename from the command you can assign the result and use it immediately
// as an example
log: str = #(
    filename=$(printf "%d.txt" $$)
    printf "%s" "$filename" > "$filename"
    printf "%s" "$filename"
) creates log:
    #(cat "$log")
```

## Easy Running

You can use the Bashpile Runner at `bin/bpr` from the shebang line to run a Bashpile script 
(the standard suffix, if your script has one, is ".bps").

You can also run the Bashpile Compiler at `bin/bpc`.  The syntax is 
`bin/bpc --outputFile=bin/bpr SCRIPT_PATH`.  If outputFile is not specified the default is to
name the Bashpile translation as `SCRIPT_PATH.bpt`.
