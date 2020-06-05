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