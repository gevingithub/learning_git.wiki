Welcome to the learning_git wiki!
tech-lab@istc-lab:~$ cd Desktop
tech-lab@istc-lab:~/Desktop$ ls
tech-lab@istc-lab:~/Desktop$ mkdir learning_git
tech-lab@istc-lab:~/Desktop$ ls
learning_git
tech-lab@istc-lab:~/Desktop$ cd learning_git/
tech-lab@istc-lab:~/Desktop/learning_git$ touch a.sh
tech-lab@istc-lab:~/Desktop/learning_git$ ls
a.sh
tech-lab@istc-lab:~/Desktop/learning_git$ atom .
tech-lab@istc-lab:~/Desktop/learning_git$ ls
a.sh
tech-lab@istc-lab:~/Desktop/learning_git$ cat a.sh
tech-lab@istc-lab:~/Desktop/learning_git$ cat a.sh
#!/bin/bash
for i in $(seq10); do
  mkdir week-${i}
done
tech-lab@istc-lab:~/Desktop/learning_git$ git init
Initialized empty Git repository in /home/tech-lab/Desktop/learning_git/.git/
tech-lab@istc-lab:~/Desktop/learning_git$ git remote add origin https://github.com/gevingithub/learning_git.git
tech-lab@istc-lab:~/Desktop/learning_git$ git status
On branch master

Initial commit

Untracked files:
  (use "git add <file>..." to include in what will be committed)

	a.sh

nothing added to commit but untracked files present (use "git add" to track)
tech-lab@istc-lab:~/Desktop/learning_git$ git add a.sh
tech-lab@istc-lab:~/Desktop/learning_git$ git status
On branch master

Initial commit

Changes to be committed:
  (use "git rm --cached <file>..." to unstage)

	new file:   a.sh

tech-lab@istc-lab:~/Desktop/learning_git$ git commit -m "add shell script to create folders "
[master (root-commit) 7e0fd48] add shell script to create folders
 1 file changed, 4 insertions(+)
 create mode 100644 a.sh
tech-lab@istc-lab:~/Desktop/learning_git$ sudo aptitude install tig
[sudo] password for tech-lab: 
Sorry, try again.
[sudo] password for tech-lab: 
Sorry, try again.
[sudo] password for tech-lab: 
sudo: aptitude: command not found
tech-lab@istc-lab:~/Desktop/learning_git$ sudo aptitude install tig
sudo: aptitude: command not found
tech-lab@istc-lab:~/Desktop/learning_git$ sudo apt-get aptitude
E: Invalid operation aptitude
tech-lab@istc-lab:~/Desktop/learning_git$ sudo apt install aptitude
Reading package lists... Done
Building dependency tree       
Reading state information... Done
The following additional packages will be installed:
  aptitude-common libcwidget3v5
Suggested packages:
  apt-xapian-index aptitude-doc-en | aptitude-doc debtags tasksel libcwidget-dev
The following NEW packages will be installed:
  aptitude aptitude-common libcwidget3v5
0 upgraded, 3 newly installed, 0 to remove and 273 not upgraded.
Need to get 2,345 kB of archives.
After this operation, 9,865 kB of additional disk space will be used.
Do you want to continue? [Y/n] y
Get:1 http://am.archive.ubuntu.com/ubuntu xenial/main amd64 aptitude-common all 0.7.4-2ubuntu2 [747 kB]
Get:2 http://am.archive.ubuntu.com/ubuntu xenial/main amd64 libcwidget3v5 amd64 0.5.17-4ubuntu2 [292 kB]
Get:3 http://am.archive.ubuntu.com/ubuntu xenial/main amd64 aptitude amd64 0.7.4-2ubuntu2 [1,306 kB]
Fetched 2,345 kB in 1s (2,189 kB/s) 
Selecting previously unselected package aptitude-common.
(Reading database ... 249629 files and directories currently installed.)
Preparing to unpack .../aptitude-common_0.7.4-2ubuntu2_all.deb ...
Unpacking aptitude-common (0.7.4-2ubuntu2) ...
Selecting previously unselected package libcwidget3v5:amd64.
Preparing to unpack .../libcwidget3v5_0.5.17-4ubuntu2_amd64.deb ...
Unpacking libcwidget3v5:amd64 (0.5.17-4ubuntu2) ...
Selecting previously unselected package aptitude.
Preparing to unpack .../aptitude_0.7.4-2ubuntu2_amd64.deb ...
Unpacking aptitude (0.7.4-2ubuntu2) ...
Processing triggers for man-db (2.7.5-1) ...
Processing triggers for libc-bin (2.23-0ubuntu9) ...
Setting up aptitude-common (0.7.4-2ubuntu2) ...
Setting up libcwidget3v5:amd64 (0.5.17-4ubuntu2) ...
Setting up aptitude (0.7.4-2ubuntu2) ...
update-alternatives: using /usr/bin/aptitude-curses to provide /usr/bin/aptitude (aptitude) in auto mode
Processing triggers for libc-bin (2.23-0ubuntu9) ...
tech-lab@istc-lab:~/Desktop/learning_git$ sudo uptitude install tig
sudo: uptitude: command not found
tech-lab@istc-lab:~/Desktop/learning_git$ sudo aptitude install tig
The following NEW packages will be installed:
  tig 
0 packages upgraded, 1 newly installed, 0 to remove and 273 not upgraded.
Need to get 254 kB of archives. After unpacking 671 kB will be used.
Get: 1 http://am.archive.ubuntu.com/ubuntu xenial/universe amd64 tig amd64 2.0.2-2build1 [254 kB]
Fetched 254 kB in 0s (680 kB/s)
Selecting previously unselected package tig.
(Reading database ... 249758 files and directories currently installed.)
Preparing to unpack .../tig_2.0.2-2build1_amd64.deb ...
Unpacking tig (2.0.2-2build1) ...
Processing triggers for doc-base (0.10.7) ...
Processing 1 added doc-base file...
Processing triggers for man-db (2.7.5-1) ...
Setting up tig (2.0.2-2build1) ...
                                         
tech-lab@istc-lab:~/Desktop/learning_git$ tig
tech-lab@istc-lab:~/Desktop/learning_git$ git push origin master
Username for 'https://github.com': gevingithub
Password for 'https://gevingithub@github.com': 
Counting objects: 3, done.
Compressing objects: 100% (2/2), done.
Writing objects: 100% (3/3), 269 bytes | 0 bytes/s, done.
Total 3 (delta 0), reused 0 (delta 0)
To https://github.com/gevingithub/learning_git.git
 * [new branch]      master -> master
tech-lab@istc-lab:~/Desktop/learning_git$ # sdgfsdfg
tech-lab@istc-lab:~/Desktop/learning_git$ git add #hello
Nothing specified, nothing added.
Maybe you wanted to say 'git add .'?
tech-lab@istc-lab:~/Desktop/learning_git$ git status
On branch master
nothing to commit, working directory clean
tech-lab@istc-lab:~/Desktop/learning_git$ git add b.sh
fatal: pathspec 'b.sh' did not match any files
tech-lab@istc-lab:~/Desktop/learning_git$ git init
Reinitialized existing Git repository in /home/tech-lab/Desktop/learning_git/.git/
tech-lab@istc-lab:~/Desktop/learning_git$ ../
bash: ../: Is a directory
tech-lab@istc-lab:~/Desktop/learning_git$ ls
a.sh
tech-lab@istc-lab:~/Desktop/learning_git$ git push origin master
Username for 'https://github.com': gevingithub
Password for 'https://gevingithub@github.com': 
Everything up-to-date
tech-lab@istc-lab:~/Desktop/learning_git$ git a.sh
git: 'a.sh' is not a git command. See 'git --help'.

Did you mean this?
	push
tech-lab@istc-lab:~/Desktop/learning_git$ y
y: command not found
tech-lab@istc-lab:~/Desktop/learning_git$ git push origin master
Username for 'https://github.com': gevingithub
Password for 'https://gevingithub@github.com': 
Everything up-to-date
tech-lab@istc-lab:~/Desktop/learning_git$ git status
On branch master
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git checkout -- <file>..." to discard changes in working directory)

	modified:   a.sh

no changes added to commit (use "git add" and/or "git commit -a")
tech-lab@istc-lab:~/Desktop/learning_git$ git add a.sh
tech-lab@istc-lab:~/Desktop/learning_git$ git status
On branch master
Changes to be committed:
  (use "git reset HEAD <file>..." to unstage)

	modified:   a.sh

tech-lab@istc-lab:~/Desktop/learning_git$ ^C
tech-lab@istc-lab:~/Desktop/learning_git$ git commit -m "New commitment"
[master e089da7] New commitment
 1 file changed, 3 insertions(+)
tech-lab@istc-lab:~/Desktop/learning_git$ sudo aptitude install tig
[sudo] password for tech-lab: 
tig is already installed at the requested version (2.0.2-2build1)
tig is already installed at the requested version (2.0.2-2build1)
No packages will be installed, upgraded, or removed.
0 packages upgraded, 0 newly installed, 0 to remove and 273 not upgraded.
Need to get 0 B of archives. After unpacking 0 B will be used.
                                         
tech-lab@istc-lab:~/Desktop/learning_git$ tig
tech-lab@istc-lab:~/Desktop/learning_git$ git push origin master
Username for 'https://github.com': gevingithub
Password for 'https://gevingithub@github.com': 
Counting objects: 3, done.
Compressing objects: 100% (2/2), done.
Writing objects: 100% (3/3), 297 bytes | 0 bytes/s, done.
Total 3 (delta 0), reused 0 (delta 0)
To https://github.com/gevingithub/learning_git.git
   7e0fd48..e089da7  master -> master
tech-lab@istc-lab:~/Desktop/learning_git$ ^C
tech-lab@istc-lab:~/Desktop/learning_git$ 
