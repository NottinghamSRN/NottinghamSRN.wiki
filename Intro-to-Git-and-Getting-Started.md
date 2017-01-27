There are two main ways to edit this site:

* Use the GitHub web interface to edit the file on a new branch and submit a pull request
* Clone the repository, commit and push multiple changes on a new branch and submit a pull request.

# GitHub Web Client

This video was originally created for another site, but it demonstrates the basic principles.

[NNT History Project Editors Demonstration](https://youtu.be/yC2aBvMgTzg)

# Local Editing

> Warning: This section requires a certain level of technical ability

## Recommended Software
* [GitKraken](https://www.gitkraken.com/) ([GitKraken cheat sheet](https://www.gitkraken.com/downloads/gitkraken-cheat-sheet-v1.6.pdf) | [GitKraken for GitHub cheat sheet](https://www.gitkraken.com/downloads/gitkraken-for-github-cheat-sheet-v1.6.pdf) | [Full instructions](https://support.gitkraken.com/))
* [Sublime Text 3](https://www.sublimetext.com/)

## Clone Repository
* Setup GitKraken
 * Make sure you are logged in to GitHub else you won't be able to push your changes
* Clone the repository, the settings are:
 * Where to clone: The parent directory you want the documents to be in, e.g.
   Windows: `C:\Users\John Smith\My Documents\`,
   Mac/Unix: `/Users/John Smith/Documents/`
 * URL: `https://github.com/NottinghamSRN/NottinghamSRN.git`
 * Full Path: You can customise this if you want, but it roughly goes `<parent>/NottinghamSRN`
* Create new branch - use a sensible name that describes the set of changes you want to make (e.g. projects17)

## Open in editor
* Open Sublime
* Go to: File > Open Directory
* Select the directory that you cloned the repository to earlier, It will be something along the lines of `My Documents/NottinghamSRN` unless you changed anything.

## Setup build process (optional)
This stage is the hardest, and is quite difficult on Windows. Full details on how to do this are available in the [README](https://github.com/NottinghamSRN/NottinghamSRN#running-locally)

## Start editing
Your all set, time to get to work editing and make the changes you want. You might find the following resources helpful:

* [markdown reference guide](https://daringfireball.net/projects/markdown/)
* [What Goes Where](https://github.com/NottinghamSRN/NottinghamSRN/wiki/What-Goes-Where)

## Commit changes
You've made some changes, wonderful! But theres a few steps left:

* Add files to the stage
 * Any files you have modified you need to add, else the changes won't get saved. If you edit a file after you add it, you will need to add it again.
* Commit changes
 * Add a helpful title so everyone can tell whats happened at a glance.
 * If you feel a longer description is needed, add that in the body.
 * If this references a specific [issue](https://github.com/NottinghamSRN/NottinghamSRN/issues), include the issue number so it links back correctly (e.g. `#3`)

You can repeat this process as often as you like. In general you want to commit any complete set of changes, say add a project with all of the assets. If you had multiple projects to be added you might want to do this in multiple commits.

Once your finished, simply push your changes. You might be prompted for a new branch name e.g. `origin/projects17`.

## Create pull request 
* Open [create pull request](https://github.com/NottinghamSRN/NottinghamSRN/compare)
* Set the base to master and compare to your new branch
* Provide a title and summary of the changes to make reviewing easier
* Submit
* Somebody will then review your changes and either approve and merge them, or comment with more information.

# What not to edit
It is impossible to completely break something, as all changes can be undone. In general though, there are a few things you shouldn't edit unless you have some experience. 
The directories that should be avoided are:

* .travis
* _bin/
* _includes/
* _layouts/
* assets/css/
* assets/js/
* assets/scss/
* gulp/
* All the files in the root directory