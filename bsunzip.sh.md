Usage
=====
> ```sh
> bsunzip.sh file.zip [destination folder]
> ```

`bsunzip.sh` is called from `verdeel.sh`, and so you may not need to run it yourself directly.

Description
===========
That zip file you can download from BrightSpace (see [[How to do common tasks with Brightspace]]) will contain an `index.html` containing the students' comments about their submissions. This simple script unzips such a zip file, converting that information into individual `#comments.txt` files inside each submission folder. It will also (hopefully) fix the weird things Brightspace does to accented letters in names.

The optional destination folder directs this script to put its output there; otherwise the current directory is used.