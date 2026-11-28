## Homework0
1) forked data https://github.com/pluhin/sa.it-academy.by to my Github-repository
2) created VM on Ubuntu 24.04 (2GB RAM, 20GB HDD)
3) wrote commands in console
sudo apt update && sudo apt install git -y
git --version
git config --global user.name "AnatoliyRadevich1"
git config --global user.email "*I hid my e-mail*"
git clone https://github.com/AnatoliyRadevich1/sa.it-academy.by
git checkout md-sa2-37-26
pwd
ls -lah
mkdir Anatoliy_Radevich
cd Anatoliy_Radevich/
mkdir Homework1
cd Homework1/
touch README.md
sudo nano README.md
*Typed text in file README.md and saved it*
*Opened folder with cloned project*
git add .
git commit -m "Add homework"
git push origin md-sa2-37-26
*In my repository pushed the button "Pull request"*

## Homework1
*I know how to do this because I did it 100 times*
*It's senseless to do that again and fill in my git-repo with useless info*
sudo mkdir MyProject
cd MyProject
sudo touch README.md
sudo nano README.md
*I wrote text to this file*
git init
git add README.md
git commit -m "My commit for local repo"


## Homework2 (I wrote here short decription)
git checkout -b feature-branch
*cd to /sa.it-academy.by/Anatoliy_Radevich/Homework1*
sudo nano README.md
*Edited and saved current file*
git add README.md
git commit -m "Added description in README.md"
git checkout master
git merge feature-branch
git push origin master

## Homework3
git log
*I see logs in console with commits, hashes and branches, author, dates*
<Shift+q>
git log --oneline
*I see short hashes and commits*
git log --oneline --graph --all
*I see tree of project with hashes and commits*
git log --stat
*I see stats and list of changed files*
*Selected commit 0f7b9fc2ff529a3863a91c91e7e0b0adbdeadf89*
git show 0f7b9fc2ff529a3863a91c91e7e0b0adbdeadf89
git add README.md
git commit -m "Added a text for task №3"
git push origin master

##Homework4
git log --oneline --graph --all
*I selected commit 0f7b9fc2ff529a3863a91c91e7e0b0adbdeadf89 for tagging*
git tag v1.0 0f7b9fc
git tag
git show v1.0
sudo nano README.md
*I typed text in README.md*
git add README.md
git commit -m "Added tags for task №4"
git tag -a v2.0 -m "Added new tag v.2.0"
git show v1.0
git show v2.0
<Shift+q>
git checkout -b master
git add README.md
git push origin master
