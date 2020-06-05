# Week 1  
#### Markup language
Markup language is plain text with some symbols added, computers can easily read markup language. 

** Meaning of the symbols:  
`_ = italic`  
`** = bold`  
`#= header 1  
##= header 2 etc..`  
`[alt text](link) = inline link`  
`[alt text][var link][var link]: add link = reference link`  

`! = before a inline or reference link to add image`  
`> = blockquotes` 

#### Katacond git learning
`git init` = initializes repository
`git status` = latest downloaded version from the repo

Git has three areas, a working directory, a staging area and the repository itself. Before committing changes from the working area you have to add them to the staging area. Use `git add <filename>` to do that. Then use `git commit -m "<commit message>"` to commit this staged file to the repo.
There are a few files you never want to commit to your repo, use:
`echo '*.filesort > .gitignore`
`git add .gitignore`
`git commit -m "gitignore file"`

# Week 2

#### Run the command line

To print something, use: `echo "text"`  
To see where you are in your files, use: `pwd`  
To see the file you are currently in, use: `ls`  
To create new file: `touch [filename]`  
To create new directory: `mkdir [directory name]`  
To change directory's: `cd [to?]`  
To exit directory: `cd ../`  
To remove file: `rm [filename]`  
To remove directory: `rm -r [directory name]`  
To make a new file + print text in new file: `echo "Alpha" > foo.txt`  
To print a file: `cat [filename]`  
To rename a file (aka move): `mv [file] [newfile]`  
To copy a file: `cp [file] [newfile]`  
To append text to a file: `echo "Bravo" >> [filename]`

# Week 5

#### Flow 

**What is a `branch-based` workflow?**   
When you are using different branches, you can work out different ideas, without affecting the master branch. This way you are free in trying out new ideas, without accidentally breaking the master branch.

**What is a `pull-request`?**  
A pull-request is sort of a discussion about the commits you made. Are you not sure if something is good enough? Open a pull-request and wait for someone to review your commits. You can also start a pull-request on someone else's code, if you think you have a better idea.

**What's `merging`?**  
Merging means that you are mixing up some code. You merge the branches that you have made together into 1 code. You merge your code if your pull-request was reviewed and approved.

**What's the point of `forking` a project?**  
Forking a project means you are copying a repo to propose changes or to use someones repo as the start of your own project.

Github. (z.d.). Fork a repo. Geraadpleegd op 1 juni 2020, van https://help.github.com/en/enterprise/2.13/user/articles/fork-a-repo

Github. (2017, 30 november). Understanding the GitHub flow · GitHub Guides. Geraadpleegd op 1 juni 2020, van https://guides.github.com/introduction/flow/

#### Conflicts

>"Merge conflicts occurs when changes are made to the same part of the same file on two different branches. You usually find out about conflicts in a pull request." 

**Resolving conflicts:**
1. Click **resolve conflicts**
2. The section between `<<<<<<< filename` and `>>>>>>> master` is the section where the conflict is at.
3. Remove all the content below `=======` and above `>>>>>>> master`.
4. Remove the conflict lines.
5. Click **mark as resolved**
6. Click **commit changes**

**Merge pull request**
1. Click **merge pull request**
2. Click **confirm merge**
3. Click **delete branch**

Team, T. G. T. (2020, 28 februari). Managing merge conflicts. Geraadpleegd op 1 juni 2020, van https://lab.github.com/githubtraining/managing-merge-conflicts


#### Community

**Done** 
This assignment was less helpful for me. At this moment I do not see why I would need this, but maybe later in the project it would be helpful. But I did like the assignment, I'm getting better and better at using Github.