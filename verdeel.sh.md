Usage
=====
> ```sh
> verdeel.sh
> ```

**NOTE: Never run this script without having edited it! It contains course-specific configuration information.**

Configuration
=============
There are two things you need to edit in this script.

1. A list of teaching assistants and their email addresses. Use the syntax provided. Note that names for teaching assistants are just aliases and not shown to students (and should be valid folder names)

2. A "SUBJECT" line which will be used in emails sent by this script to your teaching assistants.

Description
===========
This script is, in most cases, all you need to run to distribute a workload over your teaching assistants.

This script is both interactive, and a wrapper script for the various non-interactive sub-scripts. 

When you have obtained a .zip file containing submissions that need to be graded (see [[Working with Brightspace]]), run this script from within the directory containing that file. It will ask you for confirmation on what .zip file to use.

It will then perform various task (see [[hak3.sh]], [[antifmt.sh]], [[trialc.sh]], etc...), and send an email to every teaching assistent with their share of the work.
