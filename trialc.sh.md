Usage
=====
> ```sh
> trialc.sh [dir1] [dir2] ... [dirN]
> ```

`trialc.sh` is (by default) called from `verdeel.sh`, so you may not need to run it directly.

Description
===========
Find C/C++/Java programs in each directory; and subsequently:

* For C/C++ programs, use `gcc` to perform some static checks only (note: lilo does not offer `clang`!)

* For Java code, run `jarify.sh` to create a .jar file

Warnings found are recorded in `gcc.log` or `java.log` file, which you can then use for extra input during grading.