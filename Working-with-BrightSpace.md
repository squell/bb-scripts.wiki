How do I download assigments as a single zip?
=============================================
Activities -> Assignments; click on the assignment you want. 

The difference between the `Users`/`Submissions` tabs are minor: the latter allows you to select
individual submissions if a user submitted multiple ones - which is a very uncommon use case, as it is
possible to instruct BrightSpace to only keep the most recent submission.

Select the users/submissions you want the submissions from, then hit `Download`

Note that the Username (Student number) is not part of the folder names you get. 
Let's hope you don't get too any Daan De Jong's or Jan Jansen's in your course! :)


How do I give feedback?
=======================
Re-zip the directory structure you downloaded (in the previous step), after making sure that it
contains everything that you want to have sent back to the student.

Activities -> Assignments; click on the assignment you want to provide feedback

Hit `Add Feedback files`.

Drop the .zip in there and you will be done.

**NOTE** Giving feedback is distinct from entering grades. Read below on how to do that.

**IMPORTANT** This will put the feedback into "Draft" status. To make sure your students see the feedback,
you need to press `Publish feedback` as well. However, after that point, re-uploading a .zip will not change
the feedback for students for whihc feedback has already been published; to edit feedback for those students,
need to go to the individual Submission folder for those students and `Retract` or `Update` the feedback, which
is more manual labour.

TL;DR: Do not casually press `Publish feedback` for multiple students.


How do Ig get user information (i.e. email addresses, group info?)
==================================================================
Administration -> Grades -> Enter Grades: `Export`

Select the fields you want. The *Org Defined ID* and *Username* seem to be identical
(both are basically the student number with a hashtag in front), so just pick one.

Under *Grade Values*, do not select anything that has a (?) behind it.

Under *User Details*, just tick everything.

Then select, under _Choose Grades To Export_, any grade items you might want as well.

Then hit `Export to CSV`.


How to enter many grades at once?
=================================
Follow the steps in the previous question, enter the grades in the spreadsheet, then:

Administration -> Grades -> Enter Grades: `Import`

Ignore the 'Sample'. Just upload your modified .csv file.