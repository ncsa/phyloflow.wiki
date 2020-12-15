## Overview
This walks through getting the code, making a new branch, editing some files, and pushing the branch to the github server. The branch will be ready to use in a pull request to merge the changes into the mainline branch.

NOTE: this is old documentation copied here. It was written against a repo named 'nest' hosted on bitbucket.
## Walkthrough
**Clone the repo so that you have a local copy** 
```
pgroves@do-home:~/tmp$ git clone git@bitbucket.org:arivisualanalytics/nest.git
	Cloning into 'nest'...
	remote: Counting objects: 1260, done.
	remote: Compressing objects: 100% (843/843), done.
	remote: Total 1260 (delta 708), reused 820 (delta 385)
	Receiving objects: 100% (1260/1260), 1.20 MiB | 0 bytes/s, done.
	Resolving deltas: 100% (708/708), done.
	Checking connectivity... done.
```

**The repo is just a directory. cd in and look around.**
```
pgroves@do-home:~/tmp$ cd nest

pgroves@do-home:~/tmp/nest$ ls
	client              Dockerfile-dev      LICENSE    README.rst        tests
	data                Dockerfile-knoweng  manage.py  requirements      wsgi_nest.py
	docker-compose.yml  docs                nest       requirements.txt  wsgi_test.py

```
**The branch command will show you the local branches, and will have a star on the current**
**branch, which will be 'develop'**
```
pgroves@do-home:~/tmp/nest$ git branch
	* develop
```
**The '-a' option will also list the remote branches, which you have a copy of locally but**
**are essentially read-only.**
```
pgroves@do-home:~/tmp/nest$ git branch -a
	* develop
	  remotes/origin/HEAD -> origin/develop
	  remotes/origin/develop
	  remotes/origin/master
	  remotes/origin/pg/install_docs
```

**We can look at the log of the branch we're currently on. The --decorate option will also**
**list all the branches the the commits are at the head of. So you can see that we are**
**at the head of both 'develop' and 'origin/develop', as well as some others.**
```
pgroves@do-home:~/tmp/nest$ git log --decorate
	commit af3fa3c557a95f0b53454ea47c31522c0824c74c (HEAD, origin/master, origin/develop, origin/HEAD, master, develop)
	Author: Matt Berry <mjberry@illinois.edu>
	Date:   Thu Aug 27 16:08:13 2015 -0500

		grabbed top regression coefficients and displayed alongside scatterplot

	commit 1057afab7a37162a2fc53be60dd5714ca43e6307
```
**The branch command can be given a name of a new branch, and it will be 'branched' from**
**our current branch, 'develop'. We do this so that any changes we make are on an isolated**
**branch that can be reviewed through a pull request before they are merged back into**
**develop. **
```
pgroves@do-home:~/tmp/nest$ git branch pgroves/adding_fake_files
```
**Notice when we list branches now, we see our new branch but we are still on develop.**
```
pgroves@do-home:~/tmp/nest$ git branch
	* develop
	  pgroves/adding_fake_files
```
**The checkout command will make a branch active. We must checkout our new branch**
**so that all future changes will happen on our feature branch, not on develop.**
```
pgroves@do-home:~/tmp/nest$ git checkout pgroves/adding_fake_files
	Switched to branch 'pgroves/adding_fake_files'

pgroves@do-home:~/tmp/nest$ git branch
	  develop
	* pgroves/adding_fake_files
```
**Here I'll make a new file, and go through the process of adding the file and**
**commiting it to our active (local) branch. The status commands are optional**
**they just give info on the current state of non-committed changes.**
```
pgroves@do-home:~/tmp/nest$ echo "hello this is in a new file" > fake_file_1.txt

pgroves@do-home:~/tmp/nest$ git status -s
	?? fake_file_1.txt

pgroves@do-home:~/tmp/nest$ git add fake_file_1.txt 

pgroves@do-home:~/tmp/nest$ git status -s
	A  fake_file_1.txt

pgroves@do-home:~/tmp/nest$ git commit -m "adding a new file" fake_file_1.txt 
	[pgroves/adding_fake_files 775dc2c] adding a new file
	 1 file changed, 1 insertion(+)
	 create mode 100644 fake_file_1.txt
```
**We've now made a commit on our new branch, which means our new branch**
**is no longer on the same commit as develop. We can see this in the log**
**where the top commit is head for 'pgroves/adding_fake_files', but**
**the 'develop' branch is still on the same commit it was before.**
```
pgroves@do-home:~/tmp/nest$ git log --decorate
	commit 775dc2ce68cac97f5625e719ae3345a485e92f95 (HEAD, pgroves/adding_fake_files)
	Author: Peter Groves <pdgroves@gmail.com
	Date:   Mon Aug 31 14:57:31 2015 -0400

		adding a new file

	commit af3fa3c557a95f0b53454ea47c31522c0824c74c (HEAD,  origin/master, origin/develop, origin/HEAD, develop)
	Author: Matt Berry <mjberry@illinois.edu>
	Date:   Thu Aug 27 16:08:13 2015 -0500

		grabbed top regression coefficients and displayed alongside scatterplot

```
 **You only need to 'add' a new file. If you modify an existing file, git knows about it**
```
pgroves@do-home:~/tmp/nest$ echo 'another line in our cool file' > fake_file_1.txt 

pgroves@do-home:~/tmp/nest$ git status -s
	 M fake_file_1.txt
```
**If you ever want to know the difference between the uncommitted changes and the last commit,**
**you can use git diff with no arguments. git diff can be used between any two branches also (see docs).**
```
pgroves@do-home:~/tmp/nest$ git diff
	diff --git a/fake_file_1.txt b/fake_file_1.txt
	index 26126b8..2e4d812 100644
	--- a/fake_file_1.txt
	+++ b/fake_file_1.txt
	@@ -1 +1,2 @@
	 hello this is in a new file
	+another line in our cool file

pgroves@do-home:~/tmp/nest$ git commit -am "added more stuff to fake file1"
	[pgroves/adding_fake_files b72c31f] added more stuff to fake_file_1
	 1 file changed, 1 insertion(+)
```
**Our changes have been committed to git, but only to our local copy. We must sync**
**the branch of the same name on the Bitbucket repo to have our new commits. Note that**
**generally, the shared copy of the repo on BitBucket or GitHub is called 'origin'.**

```
pgroves@do-home:~/tmp/nest$ git push origin pgroves/adding_fake_files 
	Counting objects: 8, done.
	Delta compression using up to 2 threads.
	Compressing objects: 100% (5/5), done.
	Writing objects: 100% (6/6), 614 bytes | 0 bytes/s, done.
	Total 6 (delta 2), reused 0 (delta 0)
	remote: 
	remote: Create pull request for pgroves/adding_fake_files:
	remote:   https://bitbucket.org/arivisualanalytics/nest/pull-requests/new?source=pgroves/adding_fake_files&t=1
	remote: 
	To git@bitbucket.org:arivisualanalytics/nest.git
	 * [new branch]      pgroves/adding_fake_files -> pgroves/adding_fake_files
```

**Now you can go to the github repository website and create a pull request. The new branch will be an option you can select. **
