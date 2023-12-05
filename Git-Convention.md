## General 

!!Note, this page is currently being edited and thus information might be unfinished or unclear!!

The following are conventions to follow for this GitHub repository. This includes naming and workflow conventions to make the project organized and easy to navigate. See examples at the end of each section if explainations are unclear.

<br>

## Issues

### Conventions

- Uppercase first letter
- All other letters lowercase
- Word separation by spaces
- Present tense
- Imperative mood
- Assign person
- Attach type label *( ```enhancement```, ```documentation```, ```bug```... )*

<br>

### Examples

> Correct: Fix some stuff<br><br>
> Wrong: fix some stuff<br>
> Wrong: Fix Some Stuff<br>
> Wrong: FixSomeStuff<br>
> Wrong: Fixed some stuff<br>
> Wrong: Do some fixes to some stuff<br>

<br>

## Commits

### Conventions

- Uppercase first letter
- All other letters lowercase
- Word separation by spaces
- Present tense
- Imperative mood
- Commits to *own branch* are always okay
- Commits to ```main``` must be working 

<br>

### Examples

> Correct: Add some stuff<br><br>
> Wrong: add some stuff<br>
> Wrong: Add Some Stuff<br>
> Wrong: AddSomeStuff<br>
> Wrong: Added some stuff<br>
> Wrong: This commit adds some stuff<br>

<br>

## Branches

### Conventions

- All lowercase letters
- Word separation by hyphen *(``` - ```)*
- Part 1: Purpose
- Part 2: Specific area
- ```main``` is the branch for the lastest working internal build, merges to ```main``` trigger a Github Action which pushes to dev.ddagen.se
- ```production``` is the branch for the latest working production release, merges to ```production``` trigger a Github Action which pushes to ddagen.se

### Examples
*to come...*

<br>

## Pull requests

All merges to ```production``` *must* be done through pull requests from ```main```
Upon a pull to production the following steps must be taken... (to come)

