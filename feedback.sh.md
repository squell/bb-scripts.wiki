Usage
=====
> ```sh
> feedback.sh file.txt
> ```

Description
===========
For every subdirectory of the current directory, treat the file `file.txt` as feedback intended for the student, which has to follow this format:

> Grade: X
>
> Lorem ipsum dolor sit amet.

Then:

1. Mail the students responsible for this submission this file verbatim.

2. Append the grade for these students to grades.csv, which you can then upload in Brightspace.