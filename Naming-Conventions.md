# File names + project organization:

- Use PascalCase
- should be descriptive
- avoid putting spaces or underscores in file names
- if you must use dashes, underscores, or spaces in a file name, use spaces
- all glitch escape files should be in <project dir>/Assets/GlitchEscape
- all assets should be sorted into respective folders (Scripts, Materials, Scenes, etc)

# Github branches:

- as per git convention, branches should be named `lower-case-with-dashes`, and should only contain a-z characters, '-', and '/'.
- you can add a 'feature' prefix for features, ie `feature/<your-named-feature>`

## Feature Branch Workflow:

- Master should be kept clean w/ latest playable version
- Features (tasks) should create new branches (feature branches) + make changes there
- Feature branches should always be merged in using pull requests
- Feature branches should always be deleted (ie. you should not continue doing work in them) after you submit a pull request. Instead, checkout master, pull, and create a new branch. If the new thing that you'll be working on depended on changes made to your last branch, and the PR has not yet been approved, merge those changes in manually by merging from that branch.
- Pull requests are for code review, ie. they exist so that new changes can be reviewed by other members of the team. To review a PR, you can check out its respective branch, check that it didn't break anything, and code can be reviewed by checking the file changes under 'changed files'
- If we need you to make changes, you should go back to that branch, make changes, and push.
- Sometime in the future, I may turn on branch protection on master, ie. you will NOT be able to push or merge changes to master without using pull requests

# Code style + naming conventions:

Follow this style guide: [https://github.com/raywenderlich/c-sharp-style-guide](https://github.com/raywenderlich/c-sharp-style-guide)

(note: although I personally prefer [K&R](https://en.wikipedia.org/wiki/Indentation_style#K&R_style) indentation over Allman)

- Prefer descriptive names over short ones. 
- Do NOT use single letter abbreviations or underscores.

## Nouns vs verbs:

- Methods should be verbs: `void MoveObject (Vector3 targetLocation)`
- Classes should be nouns: `class ObjectMover { ... }`
- Variables should also be nouns: `var mover = ...`

## Units:

- Variables should always have documentation on which units they use
- ie. seconds, milliseconds, degrees, meters, kilograms, m/s (meters per second), m/s^2, deg/s, etc.
- this should be documented using a comment (minimum), and tooltip for anything that is intended to be exposed to the inspector
- putting part of the unit in a name, ie. `timeDelayMs`, is fine but is not required if it uses standard units
- standard units are meters (distance), seconds (time), hertz (1/sec) for frequency, meters / sec for velocity, degrees for rotations about a known axis, degrees / sec for rotation speeds, etc.