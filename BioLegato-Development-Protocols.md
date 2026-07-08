# BioLegato Development Protocols
## Try it out
The best way to get an idea of the look and feel of BioLegato is to try it yourself. The tutorial [Adding features to BioLegato](http://home.cc.umanitoba.ca/~psgendb/tutorials/bioLegato/blmenus/blmenus.html) walks you through downloading BioLegato, trying out a simple demo application using BioLegato, and adding a new function in the PCD language.
## NetBeans IDE

[Apache NetBeans](https://netbeans.apache.org/) is one of the most popular IDEs among Java developers. For consistency among developers, all BioLegato developers are expected to use NetBeans. The BioLegato directory tree includes all metadata files for use with NetBeans. When you clone the project, it can immediately be opened as a NetBeans project.
## Git protocols
### Working with Git
If you don't use Git on a daily basis, its easy to forget how to do things. Therefore, its worth summarizing the key points.
* To use Git at the command line or in the IDE, you first have to add your public key to the environment at the beginning of your session. At the command line this is "ssh-add $HOME/.ssh/id_ed25519 or similar, depending on which public key you want to use. This key must already be registered on your Github profile. The menu gives you a box to paste your key into. In order to add a Github will ask for 2-factor authentication, such as using the Duo app, so you would need to get a 6 digit code on the Duo app, or enter your Duo authentication password. The Help is pretty good about explaining the process.
* Once you have authenticated, pushes, commits etc. should just plain work. I find that doing these operations at the command line is often easier than doing it in the IDE.
* A simplistic working strategy - In the simple case of a single developer, you can get by with just a few simple commands:

 **git status**

shows whether there are uncommitted changes

 **git show** 

prints a detailed summary of diffs

 **git push**

pushes all changes to the queue for uploading

 **git commit**

uploads the changes to Github. They should appear with new timestamps to verify that the changes have taken place. Before you do a commit, be prepared with a brief description of the new feature. Upon commiting, the vi editor will open and you can paste the description into the top of the edit window.

We're not saying anything about versioning and all the complex Git stuff. These few commands are enough to get by in normal work.

<u>Other useful commands (not an exhaustive list):</u>

 **git branch --show-current**

tells the current branch

 **git switch _branch_**

switches to a different branch

### Branch conventions
**Main** - Should always have a functional and tested version of BioLegato that could be turned into a stable release<br>
**Development** - Should be a functional version of BioLegato with one or more new features that have been merged from Feature branches<br>
**Feature** - Each new feature will be a branch off of the development branch. A feature branch should contain commits from different stages in adding new feature. It is not guaranteed to work or even compile.

## The BioLegato Code base

_Here is where we will go over the directory structure of the main code modules_

### Creating a new release

#### Release conventions
BioLegato releases use up to 3 digits in the form

 <major_version>.<minor_version>.\<feature\>

Each discrete feature or bug fix would increment the <feature> digit. A collection of several features may merit a <minor_version>. A new <major_version> is only incremented when some fundamental new aspect of BioLegato is introduced. For example, introduction of a new canvas would merit a new <major_version>.

#### Changing the version number

In NetBeans, the version number is set in three files. 

**src/ants.properties**

`app.version=1.1.1`

During a build, the ant script tells ant to replace variables in the source
code such as @VERSION@ with the values from this file. New .java files are
created in a number of build directories, and these are the java files
that actually get compiled.

**src/nbproject/project.xml**

There are two lines where this needs to be changed. Both look like

`            <name>BioLegato-1.1.1/name>`

**src/nbprojects/nbjdk.xml**

`<project basedir=".." name="BioLegato-1.1.1">`

This gets us as far as having a new version. To get this version onto github, we need to push it to github, make sure you're on the main branch in github, then goto Releases --> Draft New Release. Create a new tag eg. v1.1.2, and publish as the latest release.
 WARNING: If you discover problems with the new release, you must delete the release AND the tag and start over. Tags are not just convenient character strings. They contain metadata pointing to specific versions of files at a specific time. See https://stackoverflow.com/questions/77073714/github-uses-adds-old-asset-files-when-creating-new-release

## Security

We want to ensure that each BioLegato release is safe for the end user and for the developer. We need to establish best practices for code review and code scanning to prevent, for example, Trojan horses or security leaks from being included in a Jar file.

