Usage
=====
> ```sh
> jarify.sh [dir] [dir] ... [dir]
> ```

`jarify.sh` is (by default) called from `trialc.sh`.

Description
===========
Every directory given as an argument is inspected for Java code (*without considering any subdirectories*). It then tries to guess what the `main()` function is and compiles a `runme.jar` so you can test-run the submitted code.

If you provide no arguments, it tries to (re)compile the code in the current working directory.

This scripts assumes `antifmt.sh` has been run on the provided directory already, i.e. that the directory structure has been flattened. That typically makes it harder to use a Java IDE, and so therefore this script may be useful. Also, if you a command line user you may appreciate this over having to use `javac` directly.