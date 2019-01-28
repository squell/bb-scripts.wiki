Usage
=====
> ```sh
> verdeel.sh
> ```

This script is, in most cases, all you need to run to distribute a workload over your teaching assistants.

Configuration
=============
There are two things you **need** to edit in this script.

1. A list of teaching assistants and their email addresses. Use the syntax provided. Note that names for teaching assistants are just aliases and not shown to students (and should be valid folder names)

   If you put students into groups in Brightspace, and want each group to be sent to a specific teaching assistant, use that group's name as the alias here, and make sure you have downloaded a .csv file from Brightspace. ([See issue #63](https://github.com/squell/bb-scripts/issues/63))

2. A "SUBJECT" line which will be used in emails sent by this script to your teaching assistants. This is a good place to put your course name.

Description
===========
This script is both interactive, and a wrapper script for the various non-interactive sub-scripts. 

* When you have obtained a .zip file containing submissions that need to be graded (see [[How to do common tasks with BrightSpace]]), run this script from within the directory containing that file. It will ask you for confirmation on what    .zip file to use.

  It will then perform various task (see [[hak3.sh]], [[antifmt.sh]], [[trialc.sh]], etc...), and send an email to every teaching assistent with their share of the work (and a collection of useful scripts)

* If you have also downloaded a exported CSV file (which *has to contain* the `Org Defined Id`, `Last name`, `First name` and `Email` fields, as well as the column you want to grade), it will also try to identify submissions (see [[identify.sh]]), and send teaching assistants the scripts for providing feedback through email ([[feedback.sh]], [[mailto.sh]] and [[grades.sh]]).

  In this case, it will also explicitly ask you which grade column is associated with the assignment.