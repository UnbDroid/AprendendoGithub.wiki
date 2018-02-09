
# The basic workflow

There a representation that we call ```Basic Git Workflow``` and inside it we have 4 stages that we call:

* Working Directory
* Staging Area
* Repository
* Remote Repository

Only the last is ```Remote``` and the rest are ```Local```. That means that only the fourth depend upon the internet and who acess the ```github.com``` will see only the last one.

The image below shows how the 4 stages.

![](https://camo.githubusercontent.com/2f9bc8ae52acf8f5bcf4217f4184fdcb0213eef6/68747470733a2f2f7777772e6769742d746f7765722e636f6d2f6c6561726e2f636f6e74656e742f30312d6769742f30312d65626f6f6b2f656e2f30312d636f6d6d616e642d6c696e652f30342d72656d6f74652d7265706f7369746f726965732f30312d696e74726f64756374696f6e2f62617369632d72656d6f74652d776f726b666c6f772e706e67)

Once you have the directory with the ```.git``` inside it, your repository is ```tracked``` by the git. That means there are the 3 stages inside the repository: Working Directory, Staging Area, Repository 

To understand about these 3 stages, we have to know the basic commands. Let's suppose that we have 3 boxes:

* Box A means Working Directory
* Box B means Staging Area
* Box C means Repository

Imagine that you have a file called ```text.txt``` in Box C, another ```text.txt``` in Box B and another one ```text.txt``` in Box A, everyone is different of another. If you 

If you have just created a repository or cloned someone, your ```workspace```is clean. If your ```workspace``` is clean, everything you see inside your folders is inside the Box C.

# The basic commands

Now, the basic commands that we are going to use are

* $ git status
* $ git add
* $ git commit
* $ git pull
* $ git push

![Add and commit](https://i.stack.imgur.com/1wPcg.png)

If you have just created a new repository or cloned, your workspace is clean. To know if your workspace is clean, just type ```git status``` and if there is the message ```working directory clean``` then your workspace is clean.

* The command ```git status``` show informations about the files modified.
* The command ```git add``` move some file from Box A to Box B
* The command ```git commit``` move all the files from Box B to Box C
* The command ```git pull``` verifies if there is any changes between your last commit and the Remote Repository
* The command ```git push``` makes a upload of your commits to the Remote Repository

## Credits

[The frist image](https://www.teaching-materials.org/github-desktop/github#/)

[The second image](https://pt.stackoverflow.com/questions/65832/fluxo-de-trabalho-workflow-git-usando-github)
