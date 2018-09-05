Usage
=====
> ```sh
> antifmt.sh [dir1] [dir2] ... [dirN]
> ```

`antifmt.sh` is called from `verdeel.sh`, and so you may not need to run it yourself directly.

Description
===========
This script performs sanitization on the given directories; typically students may hand in all sort of things (e.g. C code put inside .doc files; all kinds of archived data that may have absolute paths in them, etc etc).

In detail, it will:

1. Unpack archived data (zip, rar, 7z, tar.gz/xz/bz2) into a *flat* directory structure (and remove the original archives).

   For some courses, you may want to retain the directory structure (and you can easily edit this script to achieve that), but be aware that many scripts don't recurse into subdirectories, and so work best if a students submission is a flat folder.

2. Extract text from pdf/doc/docx/odt/rtf files into plain text files. (For RTF and DOC, you need the `catdoc` program, which can be found at https://github.com/petewarden/catdoc)

3. Remove binary junk (object files, executables, ...)