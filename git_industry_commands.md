*
git config --global user.name 
syntax:-
git config --global user.name "Name"
purpose:-
Sets your Git username globally for all repositories
Example:-
git config --global user.name "Neeraja"
Screenshot:-
![alt text](<Screenshots/git config --user.name .png>)

*/
git config --global user.email 
syntax:-
git config --global user.email "Email"
purpose:-
Sets your Git user email globally for all repositories
Example:-
git config --global user.email "n220473@rguktn.ac.in"
Screenshot:-
![alt text](Screenshots/useremail.png)

*
git config --list
purpose:-Displays all configured git settings
Ex:
git config --list
Screenshot:-
![alt text](Screenshots/configlist.png)


*
git config --unset user.name
purpose:-
Removes a specific Git configiration
ex: git config -- unset user.name
screenshot:-![alt text](image.png)

*
git init
purpose:
initializes a new git repository in the current folder
Screenshot:
![alt text](image-1.png)

*
git clone
syntax:
git clone <repo -url>
purpose:-creates copy of a remote repository on your local machine
git clone
https://github.com/username/project.git
screenshot:
![alt text](image-2.png)

*
git status
Shows the current state of working directory and staging area
Ex:-
git status
screenshot:
![alt text](image-3.png)

*
git log
Displays detailed commit history
ex: git log
screenshot:
![alt text](image-4.png)

*
git log --oneline
shows commit history in compact format
screenshot:
![alt text](image-5.png)

*
git log --graph
Syntax:
git log --graph --oneline --all
purpose:
Shows branch structure visually in terminal
Screenshot:
![alt text](image-6.png)

*
git show 
git show <commit-id>
purpose:
Shows detailed information about a specific commit
screenshot:
![alt text](image-7.png)

*git diff
shows changes between working directory and last commit
Ex:-git diff
screenshot:
![alt text](image-8.png)

*
git diff 
Shows the differnce between the staged chages
Ex:git diff staged
screenshot:-
![alt text](image-10.png)

*
git blame
syntax:
git blame <filename>
Shows who changed each line in a file and in which commit
ex:-git blame file.txt
screenshot:-
![alt text](image-11.png)

*
git reflog
shows all recent HEAD movemoments(commits,resets,rebases,chekouts)
ex: git reflog
![alt text](image-12.png)

*
git shortlog
shows a summary of commits grouped by author
screenshot:
![alt text](image-13.png)

*
git add 
adds specific file to staging area
syntax:-
git add <file name>
![alt text](image-14.png)

*
git add .
adds all modified and new files in the current directory to staging
syntax : git add .
![alt text](image-15.png)

*
git restore <filename>
Discards changes in the working directory and restores the file to lat committed state
![alt text](image-16.png)

*git restore --staged <filename>
Removes file from stging area but keeps changes in the workig directory
![alt text](image-17.png)

*
git rm 
syntax:git rm <filename>
deletes the file from working directory and staging area