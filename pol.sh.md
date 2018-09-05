Usage
=====
> ```sh
> pol.sh [file1] [file2] [file3] ... [fileN]
> ```

This script is not run automatically, but you may (or may not) find it useful.

Description
===========
A feedback macro postprocessor. When you decide to use it, you can leave comments in text files of the special form:

```
$foo:
Foo!
$

```

When you the think 'Foo!' is something that applies to more than one submission. This syntax defines the feedback `$foo`.

Then, later on, you can reference this feedback by simply mentioning:

```
$foo
```
And this will get replaced by _Foo!_. 

You can also leave these references without having provided a prior definition; you can either define it later somewhere, or else running `pol.sh` will open an editor forcing you to provide a definition.

Of course, to actually get these macro substitutions, you will have to run `pol.sh` on all the files which may have shared feedback, e.g.

> ```./pol.sh */feedback.txt```