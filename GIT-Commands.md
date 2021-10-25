Chas Git Command Line:
1.	Files with edits:
a.	git status

2.	Checkout the lowest branch which your changes will apply to (right now that will be 10.9)
a.	git checkout release-11.5
b.	git checkout master
c.	git pull

3.	Create and checkout a new branch
a.	git checkout -b feature/EDM-8269
b.	git checkout -b bug/EDM-8917

4.	Checkout from a tag (headless) / tag & branch / get all remote tags localy
a.	git checkout tags/11.0.5.6
b.	git checkout tags/11.0.5.6 –b hotfix/11-5-40-4_BOC_EDM-15041
c.	git fetch --all --tags --prune

5.	Checkout from a tag (headless) / tag & branch / get all remote tags localy
a.	git checkout 113ec27abce14a8a68fdc1c1fc8c343ceb7c3092
b.	git checkout 113ec27abce14a8a68fdc1c1fc8c343ceb7c3092 -b patch/11.0.3.1_EDM-11418
c.	git fetch --all --tags --prune
6.	Delete a un-pushed branch 
a.	git branch -d hotfix/11-5-40-4_BOC_EDM-15041
7.	Stage a file to use with commit later
a.	git add *MyFile*
b.	git add *.cs
8.	Commit changes with message / edit the last commit message (if not yet pushed):
a.	git commit -m "EDM-8269 Log Tests in formate hh:mm:ss, not just hh:mm"
b.	git commit --amend -m "EDM-8269 Ensure Test Logs include seconds (Format hh:mm:ss, not just hh:mm)"
c.	git commit --amend
9.	Delete Local files that are now part of VC (useful if you’ve been switching between branches)
a.	git clean -xdf
10.	On Conflict Add/ Remove / Move files.  Also an in place rename 
a.	git add "Components/Utility/Database/Stored Procedures/spCAM_IndexIns.sql"
b.	git rm " Database/Stored Procedures/spCAM_IndexIns.sql"
c.	git mv "Components/Utility/Database/Stored Procedures/spCAM_IndexIns.sql" "Database/Stored Procs/spCAM_IndexIns.sql" 
d.	git mv "Components/Utility/Database/Stored Procedures/spCAM_IndexIns.SQL" "Components/Utility/Database/Stored Procedures/spCAM_IndexIns.sql" 
11.	Push the isolated feature branch changes (-u adds a remote tracking, required)
a.	git push -u origin feature/EDM-8269
12.	Merge changes into master from feature (multiple versions)
a.	git checkout release-11.5
b.	git pull
c.	<Make your changes>
d.	git checkout -b feature/EDM-8269
e.	git commit -am “EDM-XXXX I’ve fixed blah”
f.	git checkout release-11.5
g.	git merge feature/EDM-8269
h.	git push
i.	git checkout release-17.1
j.	git pull
k.	git merge release-11.5
l.	git push
m.	git checkout develop
n.	git pull
o.	git merge release-17.5
p.	git push
13.	Merge changes into master from feature (one version only)
a.	git checkout master
b.	git pull
c.	git merge feature/EDM-8269
d.	git push
14.	List Branches (Local / all-remote)
b.	git branch
c.	git branch -r
d.	git branch -a
15.	Show commit details that have not yet been pushed
a.	In Tortoise under Git Sync… (root). Look for Out Commits
b.	Just the commit message:-
i.	git lg origin/master..HEAD
ii.	git log origin/bug/edm-6961..HEAD
c.	Inc list of file changes:-
iii.	git log --stat origin/master..HEAD
16.	Compare two branches 
a.	In Visual Studio Specific file (between: current  -> 11.5 / 11.0 -> 11.5)
a.	git difftool release-11.5 CoreMatcherEngine.cs
b.	git difftool release-11.0...release-11.5 CoreMatcherEngine.cs
b.	In Beyond Compare Specific file (between: current  -> 11.5 / 11.0 -> 11.5) 
a.	git difftool -t bc3 release-11.5 CoreMatcherEngine.cs
b.	git difftool -t bc3 release-11.0...release-11.5 CoreMatcherEngine.cs
c.	In Beyond Compare Multiple files (between: current  -> 11.5 / 11.0 -> 11.5) 
a.	git difftool -t bc3 release-11.5 .
b.	git difftool -t bc3 release-11.0...release-11.5 .
d.	Command Line (Specific file)
iv.	git diff release-11.0...release-11.5 CoreMatcherEngine.cs
17.	Various UNDO scenarios 
a.	Scrap changes I’ve stage
i.	git reset -–hard
ii.	git reset --hard origin/release-11.0
iii.	git reset --hard origin/release-11.5
iv.	git reset --hard origin/develop
b.	Git rid of a changes including a commit I’ve not yet pushed
i.	git reset --hard HEAD~1
18.	Cleanup old branches (Note: Ensure you have master checked out)
a.	git branch -d feature/EDM-8269
b.	git push origin :feature/EDM-8269

19.	Rename a branch, (2nd two bits) you already pushed
a.	git branch -m feature/EDM-8269 feature/EDM-9563
b.	git push origin :feature/EDM-8269 feature/EDM-9563
c.	git push origin -u feature/EDM-9563
20.	Compare the date something was commited to the date it was pushed (actually when I pulled it) 
a.	git log -1 origin/release-11.5
b.	git reflog origin/release-11.5 --date local
21.	Prevent Git tracking changes to config files 
a.	git update-index --assume-unchanged config/liteserver.js
b.	git update-index --assume-unchanged "Components/Web UI/Web.UI/Web.config"
c.	git update-index --assume-unchanged WebUI/Web.UI/Web.config
d.	To undo it
i.	git update-index --no-assume-unchanged WebUI/Web.UI/Web.config
22.	Extras 
a.	git log -3
b.	git lg -3
c.	git show 12ab3c628b1d7f4bcb230fb299c4d0980a32a658
d.	git show --stat
23.	Help
a.	git xyz -h

Or via Visual Studio
1)	Make sure your in the right branch for the TRV of the ticket (You can do this in VS as from manage branches) 
a)	git checkout master
b)	git checkout release-11.5
2)	Create a bug branch 
a)	git checkout -b feature/EDM-8269
3)	Commit the change via visual studio “* EDM-8917: Blah Blah”
4)	Push that bug branch to the server, either: 
a)	git push -u origin feature/EDM-8269
b)	VS: Use the sync feature shown after the commit.  Shows Outgoing Commits, press Push (so it starts monitoring it)
c)	VS: Or, Manage Branches - displays list of branches with your current one in bold. Right click on your branch and select push
5)	Merge to master 
a)	Right click on master and select checkout 
i)	git checkout master
b)	Right click on master and select pull 
i)	git pull
c)	Right click again and select Merge From. Choose your branch to merge from in the dropdown and click merge 
i)	git merge feature/EDM-8269
6)	All being well there should be no conflicts so it will merge fine and auto-commit. 
a)	There will be 2 commits, your changes and the merge (which is likely to have no changes in it as there were no conflicts to resolve)
7)	Run the EDM Daily Build task (v11.5 takes 11 min 52 secs) - Confirm that it builds and all tests pass with your changes/merged in.
8)	Push changes to remote 
a)	git push
b)	VS: On the Synchronisation tab, press push on the Outgoing Commits.
VS: Or on the Branches tab, right click once more on master and push 
i)	Errored on my last try “Error encountered while pushing to the remote repository: Not a valid reference 'origin/release-11.5'”

Undoing last commit
 - git reset --soft HEAD~1
 


D:\Projects\EDM-Core-All-Test\Components>
nuget sources update -Name Artifactory -source https://repo.ihsmarkit.com/artifactory/api/nuget/nuget_edm-local -User shivakumara.h -pass APB9U6NuYcTJdZrt4wz4bhwNMKZ

Package source "Artifactory" was successfully updated.

Setup Git
1)	Git Diff Tool 
a.	git config --global diff.tool bc3
b.	git config --global difftool.bc3.path "c:/Program Files (x86)/Beyond Compare 4/bcomp.exe"
c.	git config --global --add difftool.prompt false
2)	Merging into 18.1 
a.	git config --global merge.renamelimit 50000
b.	Merging into 18.1 separate folders
i.	git merge origin/release-17.1 -X find-renames=30%
c.	Merging into 18.1 single share folder
i.	git merge release-17.1 -X find-renames=30%

#Un-track remote branch from local branch
git branch --unset-upstream
	OR
git branch -d -r origin/<remote branch name>

- Git bash unset username/password 
$git config --global --unset credential.helper
or
$git config --system --unset credential.helper

- Git bash set username/password
$ git config credential.helper store

- Undo last local com and keep changes 
  git reset HEAD^
