This works on Windows if you use the MINGW32 shell (comes with Windows Git).  
[**Windows Download**](http://git-scm.com/downloads)  
[**Linux Download**](http://git-scm.com/downloads) or use the package manager. (sudo apt-get install git)  

0. Create a folder for the project. (mkdir project).
1. cd into this folder. (cd project).
2. Initialize git. (git init).
3. Pull the repository. (git pull git@github.com:hybrida/hybridaweb2-play.git).
4. Create a remote. (git remote add origin git@github.com:hybrida/hybridaweb2-play.git).
5. Make sure you are identified. Can be skipped if already set. (git config --global user.name "Name") (git config --global user.email "email@email.domain").
6. Set to auto write your id/pass during every push Can be skipped if undesirable or already set. Will not skip your id/pass on the first push. (git config --global credential.helper store).
7. Attempt a push. (git push origin master).


If all goes well, you should receive either of the 2 messages:  
*"Everything up-to-date"*  
or  
*"To git@github.com:hybrida/hybridaweb2-play.git
 ! [rejected]        master -> master (fetch first)
error: failed to push some refs to 'git@github.com:hybrida/hybridaweb2-play.git'
hint: Updates were rejected because the remote contains work that you do
hint: not have locally. This is usually caused by another repository pushing
hint: to the same ref. You may want to first integrate the remote changes
hint: (e.g., 'git pull ...') before pushing again.
hint: See the 'Note about fast-forwards' in 'git push --help' for details.
".*
