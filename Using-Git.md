# How to use Github on Command Line:

### Initial setup
* You want to download Git, or see if it’s already installed on your computer: `git --version`
* If you do not already have the existing local copy: Select or create a parent directory where you want to store your local version of the project and then `git clone [Github final project code repo link]`  to connect local folder with the Github repository.
* If you have a local version that you want to push to the remote repository, follow the instructions here: https://help.github.com/articles/adding-an-existing-project-to-github-using-the-command-line/. 

### Pushing (Repeat the next couple steps throughout the process of the project)
* Make changes to your local version, etc.
* When you are ready to commit to the repository:
* `git status`
* `git add .` (or use `git add [filename]` to add an individual file)
* `git commit -m "type message in quotes here, use present tense like 'Add feature X'"` 
* `git push`
* Obviously, if any of these commands return an error message, follow what the error message says and then start over

### Pulling
* When you want to pull changes from the repository to your local copy, use `git pull`
* Sometimes, you will encounter merge conflicts. If your text editor shows where these occur (I use Atom so I know it does), fix it. And then you’ll want to keep pushing and pulling until magic happens.
* If you broke your local copy and want to revert back to what it was on the Github repository:
`git stash` and then `git pull`

* Don’t push code that doesn’t work!! And let us know in the group chat whether you’ve pushed, so we can all pull and stay updated.
