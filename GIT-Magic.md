#GIT#

###Make git ignore certain changes after initial commmit.###
I had this requirement where in I have to make certain changes for my local configuration, where in I was adding AWS configuration (There are better ways of doing this!) however I didn't want to commit these changes through.

Here is a quick solution which I got from [Stackoverflow](http://stackoverflow.com/questions/18276951/how-do-i-stop-git-from-tracking-any-changes-to-a-file-from-this-commit-forward)
To summarise it, here is a solution to omit any file from git versioning.

    git update-index --assume-unchanged path/to/file.txt

To undo these changes use the following command

    git update-index --no-assume-unchanged path/to/file.txt

