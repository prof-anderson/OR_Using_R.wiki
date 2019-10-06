There are 2 ways, one is using the github GUI and the other one is using the "command line".

## Using the CLI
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

7. Push the merge to your GitHub repository. After step 6,  we have pulled all the changes into our local directory, but we need to push these changes to our git repository. We just need to push them.
    $ git push origin master


## Using Github
1. The first thing to do is to generate a "Pull request" from your own repository.

2. Once you have generated, the first thing that you will notice is that your fork and master directory doesn't show anything to merge.

There isn’t anything to compare.
prof-anderson:master is up to date with all commits from monzarrate:master. Try switching the base for your comparison.

3. Push the "compare across forks" switching the base" in order to see the "commits" that are not yet synchronized from the master(Dr. Anderson) and your master.

4. This will allow you to complete the "pull request" and therefore commit all the changes pending to be updated in your won repository.

5. We have created a "pull request" from Dr. Anderson master repository to our master repository. Therefore, the final step is to go back to our repository and check that we have a pending "pull request" to be accepted.

6. Review the request and that everything is ok, and accept the "pull" by merging it with your repository.

7. The final step is to synchronize your working directory in your local computer with your github master repository.
