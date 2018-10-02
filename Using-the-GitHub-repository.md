# Using the GitHub repository
This guide outlines how to interact with and use the GitHub repository using Git Bash.

- Useful cheat sheet: https://services.github.com/on-demand/downloads/github-git-cheat-sheet.pdf
- Download Git Bash from https://git-scm.com/download/win

## Understanding the repository structure
- The `master` branch: Contains major versions of working code. Each addition to `master` should represent a new version of the application.
- The `development` branch: A branch where newly developed (working) features can be merged into. When a major portion of functionality is merged into the `development` branch. The `development` branch can be merged into `master`.
- A branch is simply a new copy of the project that you can edit, and merge back into the main version of the application (the `development` branch, later on)
- Doing development work: When developing a new feature, one should work out of a separate branch. Branches that contain development work should branch from the `development` branch, not `master` (creating a Git branch covered in more detail below)

## Cloning the project
1. Create a directory where you would like to store the project
2. Open Git BASH and navigate to the folder (by default, Git BASH opens in the top level of your user profile). You might be able to right click in the folder and select `git bash here` to avoid having to use the `cd` command.
3. To clone the repository use the `https://github.com/AJ-Assignment-2/Restaurant-Ordering` command or `https://github.com/AJ-Assignment-2/server` for the server sided application.
4. Once the clone is complete navigate into the newly cloned project directory using the `cd` command in your terminal. 

## Doing development work
### Creating a branch to work out of
1. Inspect what branch you are currently in by checking the value between the brackets, either `(master)` or `(development)` or some other branch.
2. Navigate to the `development` branch (if you are not already there) by typing: `git checkout development`. The `checkout` command is used to switch branches.
3. Do not work in the `development` branch directly, create a branch from `development` by running the following command: `git checkout -b feature-name-here`. The `-b` flag creates a new branch switches to it. An example of a good branch name is `add-chef-screen`.

**The branch you have created will not be added to the remote repository and will not be visible to other team members until it has been pushed.**

### Commits and pushing to the remote repo
Capture changes made to code in a branch using commits.
1. Stage files for a commit using `git add filename.java` or `git add .` to add all modified or new files.
2. To create a new commit use `git commit -m "message explaining commit"`. Create commits frequently to mark changes and additions made to the codebase.
3. Push the branch to the central (online) repository to make it available to everyone else:
  a. If this is the first time you've pushed the branch, run `git push -u origin <branch-name>`
  b. If the branch is already pushed and you just want to push your updates, you can just use `git push`.

## Merging changes
Once the feature of a branch is complete navigate to the branch on the Github website and create a pull request for others to review. Once reviewed by someone else, it can be merged into the development branch.