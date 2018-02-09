# About the control version

The git is powerful and has a good control version. An example of version control is renaming the files, that is, we have on the same folder many versions of the same, like:

```
myfile.txt
myfile_18_02_03.txt
myfile_18_01_27.txt
myfile_18_01_16.txt
```

Where the ```myfile.txt``` is the newest. But it is ugly and difficult, that is, a bad version of control.
Using the same idea, we have the commits: every commit is a version.

# The basic workflow

There a representation that we call ```Basic Git Workflow``` and inside it we have 4 stages that we call:

* Working Directory
* Staging Area
* Repository
* Remote Repository

Only the last is ```Remote``` and the rest are ```Local```. That means that only the fourth depend upon the internet and who acess the ```github.com``` will see only the last one.

The image below shows how the 4 stages.

![](https://camo.githubusercontent.com/2f9bc8ae52acf8f5bcf4217f4184fdcb0213eef6/68747470733a2f2f7777772e6769742d746f7765722e636f6d2f6c6561726e2f636f6e74656e742f30312d6769742f30312d65626f6f6b2f656e2f30312d636f6d6d616e642d6c696e652f30342d72656d6f74652d7265706f7369746f726965732f30312d696e74726f64756374696f6e2f62617369632d72656d6f74652d776f726b666c6f772e706e67)

Once you have the directory with the ```.git``` inside it, your repository is ```tracked``` by the git.


That means there are the 3 stages inside the repository: Working Directory, Staging Area, Repository 

To understand about these 3 stages, we have to know the basic commands. Let's suppose that we have 3 boxes:

* Box A means Working Directory
* Box B means Staging Area
* Box C means the Last commit

Imagine that you have the last version of ```myfile.txt``` in your last commit and you changed something inside it.

If you have just created a repository or cloned someone, your ```workspace``` is clean. If your ```workspace``` is clean, everything you see inside your folders is inside the Box C.



## Credits

[The frist image](https://www.teaching-materials.org/github-desktop/github#/)
