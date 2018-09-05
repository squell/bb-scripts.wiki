Usage
=====
> ```sh
> hak3.sh [ta_1] [ta_2] ... [ta_N]
> ```

`hak3.sh` is called from `verdeel.sh`, and so will likely never need to run it yourself directly.

Description
===========
When given _N_ arguments, this script randomly sorts **all subdirectories (of the current working directory)** into _N_ equally large piles (as far as possible), and moves them into folders (in the current working directory) with names corresponding to the arguments. E.g.

> ```bash
> $ ls -F
> s1/ s2/  s3/  s4/  s5/  s6/
> $ ~/bb-scripts/hak3.sh hugin munin
> $ find
> .
> ./munin
> ./munin/s3
> ./munin/s1
> ./hugin
> ./hugin/s2
> ./hugin/s4
> ./hugin/s5
> ```
