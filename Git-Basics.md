## Purpose
If you are completely new to git, these are the concepts you will need to make code changes and get them submitted back to this github repository.

After you read this, you should look at [Git-Crash-Course-Walkthrough-for-Students](https://github.com/ncsa/phyloflow/wiki/Git-Crash-Course-Walkthrough-for-Students)

## Git basics you need to know right now:

1. Git lets people make changes to a collection of files in what's called a repository, share the changes, and merge the changes together. 
There are many general purpose git tutorials and newbies should probably walk through at least one. Here is one that is decent and is specific to using the BitBucket website to manage a repo: https://confluence.atlassian.com/bitbucket/git-tutorial-keep-track-of-your-space-station-locations-759857287.html
1. A 'commit' is the fundamental unit of "changes to the files". A commit has a SHA, which acts as a name,  the SHA of it's previous commit, and a diff of all the files from the previous commit to and the commit. So a commit points to it's  parent commit and has a description of the changes. 
1. In the normal case "changes" are adding or removing lines of text to a text file. The text file usually has source code in it.
When you 'checkout' a commit, you actually get a version of all the files you would get by applying the entire history of the commit and it's ancestors back to the beginning of time. 
Most of the time commits act like snapshots of the entire directory of files, but when you 'merge' branches, you apply all the changes from the commits of both branches.
1. A 'tag' is just a name you can give to a commit. So the SHA of a commit will be something like 4830bd0c05a67612e36b2ff7335c31f4b748c68e, and you can tag it "release_v1.1.1". After that, you can type release_v1.1.1 with any command that normally takes a commit SHA. Bitbucket (and github) also have pages on their websites where you can download the files of any Tag as one big zip file.
1. A 'branch' is moving pointer. You normally checkout a branch, which actually checks out the commit at the head of the branch. Then you make some commits as you make changes, and those commits become part of the branch.
1. But! as you are making commits to your branch, you actually are just adding commits to your copy of the branch on your machine. They aren't part of the shared repository until you 'push' the branch back to Bitbucket.
1. At any given time, there are usually 3 versions of a branch: 1) The one you are working on locally 2) The one on the central server at bitbucket and 3) A copy of the central server's branch on your local machine. The commands to push, pull, and fetch are related to syncing these version of a branch together. That third version makes some things seem really weird, but I won't elaborate here.