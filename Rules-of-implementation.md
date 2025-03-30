# Rules

## History tracking
To mantain the history of the project from its creation, the following process has been decided:
1. A /doc folder has been created
2. A detailed documentation of the idea of the project has been written in file v0.md (ie: Overview, architecture, functionalities...)
3. Every time something changes from the starting documentation the file is modified alongside the code (ie: new functionality, a bug...)
4. After a new versions is released, the base for the documenataion becomes the file of the released version and the cycle restart (point 3)

## Branches
To mantain divided the implementations:
- the main branch have the last stable version 
- the develop branch have the most recent unstable version 

## New features and bugfixes
Every time a new feature or bugfix is necessary:
- create an issue topic
- create a new branch called feature/name_feature (or bugfix/name_bug)
- once ready, commit with message "Implemented name_feature. Closes #number_issue" (or "Fixed name_bug. Closes #number_issue")
- push to the respective branch and pull a request to merge the changes to the develop branch

## New versions
Every time the develop branch has a stable version:
- commit and merge to the main branch
- than tag the main with the new version