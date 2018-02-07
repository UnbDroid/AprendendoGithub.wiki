Frist of all, once we have git installed, it does not works by itself. That is, every directory that we works on our computer is not controlled by the git and if we want use git on some directory, we have to say it to git.

Once you already have said to git to tracking the directory, all the files, folders and subfolders recursively inside it. The ```main folder``` there is a invisible folder called ```.git``` that controls your files. 

If you wanna see if some repository is ```tracked``` by git, there is two ways to see it:

* You can open the terminal and type the command ```git status```. If you see the message ```Not a git repository```, the git is not tracking the directory. 
* You can see the ```.git``` folder on the ```main folder``` pressing ```Ctrl+H``` in your software manager, or typing ```ls -a``` on terminal.