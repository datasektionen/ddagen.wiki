## General 

!! Note, this page is currently being edited and thus information might be unfinished or unclear !!

The following are conventions to follow for this GitHub repository. 
This includes naming and workflow conventions to make the project organized and easy to navigate. See examples at the end of each section if explainations are unclear.

<br>

### General conventions for Commits, Issues & Pull requests
- Uppercase first letter
- All other letters lowercase
- Word separation by spaces
- Present tense
- Imperative mood

Examples:
> Correct: Add stuff <br>
> Incorrect: adding some stuff <br>

### Naming of Branches
- All lowercase letters
- Word separation by hyphen *(``` - ```)*
- Part 1: Purpose
- Part 2: Specific area

Purposes and categorized into the following:
<!---->
hotfix | for quickly fixing critical issues,usually with a temporary solution
-- | --
bugfix | for fixing a bug
feature | for adding, removing or modifying a feature
test | for experimenting something which is not an issue
wip | for a work in progress
<!---->

A branch can thus be named as follows,
> hotfix/broken-navbar <br>
> feature/map <br>

## More details on specific areas

## Issues
When creating issues do the following,

- Assign person
- Attach type label *( ```enhancement```, ```documentation```, ```bug```... )*

<br>

## Commits
When doing comits the following principles are to be followed.

- Commits to *own branch* are always okay
- Commits to ```main``` should contain working features

A good practice is to use of the keywords like, **Add**, **Fix**, **Remove**, **Edit**
At the begining of commits to indicate the primary purpose of the commit.

<br>

## Branches
Think of the following when using branches

- ```main``` is the branch for the lastest working internal build, merges to ```main``` trigger a Github Action which pushes to dev.ddagen.se
- ```production``` is the branch for the latest working production release, merges to ```production``` trigger a Github Action which pushes to ddagen.se


<br>

## Pull requests

All merges to ```production``` *must* be done through pull requests from ```main```
Upon a pull to production the following steps must be taken... (to come)

