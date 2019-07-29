The easiest way is using the "command line"
Because your fork and Dr. Anderson fork may both be master, it is easier to synchronize both of them using any command line tool like "GIT Bash".
The steps to follow are:
1. Open Git Bash.

2. Change the current working directory to your local project. This is the directory where you have your *.Rproj file and the rest of *.Rmd files that compose the book

3. Check out the branch you wish to merge to. Usually, you will merge into master. In this case, it is our "own" branch.
    $ git checkout master

4. Pull the desired branch from the upstream repository. This method will retain the commit history without modification.
    $ git pull https://github.com/ORIGINAL_OWNER/ORIGINAL_REPOSITORY.git BRANCH_NAME

e.g. $ git pull https://github.com/prof-anderson/OR_Using_R.git

In this case, since I want to merge to my own branch I don't need to provide any BRANCH NAME

5. If there are conflicts, resolve them. For more information, see "Addressing merge conflicts".

6. Commit the merge. Review the changes and ensure they are satisfactory.

7. Push the merge to your GitHub repository. After step 6,  we have pull all the cnages into our local directory, but we need to push these changes to our git repository. We just need to push them.
    $ git push origin master