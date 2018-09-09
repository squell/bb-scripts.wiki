Usage
=====
> ```sh
> identify.sh file.csv dir1 dir2 ... dirN
> ```

`mailto.sh` is called from `verdeel.sh`, and so you will likely not need to run it directly.

Description
===========
For each directory given as an argument, figure out which student submitted it by looking up his/her name in the `file.csv` obtained from Brightspace. Also, detect mentions of valid student-nummers in the submission files.

Then, create a `dir/#address.txt` file which contains the student numbers and corresponding email addresses.
(These are in a format expected by [[mailto.sh]] and [[grades.sh]])
