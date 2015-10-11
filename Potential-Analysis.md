# Initial bots to implement:
- spell check
  - work on HEAD of master branch of project 
  - limited to `README.md` to begin with
  - submit pull requests
  - very simple
- stylist
  - work on newly created pull requests
  - limit analysis on 3 languages and one simple refactoring per language
     - javascript: variables should be declared at top of current scope (probably need AST of some sort)
     - java:       remove unused imports
     - python:     choose an idiom (`something is not None` rather than `not something is None`)
  - comments on pull requests with raw patch that can be applied with git am
  - different interfacing; slightly more complex language dependent analysis
- issue summary
  - work on events happening to a repo (issue, comment, tagging)
  - create a summary of things happening in the repo to help maintainer of project
  - send emails to project owner (like a newsletter)
  - different interfacing; not related to code or repo content


------------

The following is a table of potential ideas on the different analysis we can do with the bots and how feedback can be provided to the community.

Ideas are rather random and in no particular order.

Name | Description | Feedback Mechanism
-----|-------------|----------- 
Spell Check | Find spelling mistakes in repos (master or current div branch | Submit PR to correct them
Stylist | Check for bad coding style against style guides (similar to Pylint) | Submit PR to convert to better style or issues with details on where the style is bad
Update Deprecated | Update the use of deprecated API | Submit PR or Issue
Suggest Libraries | Suggest libraries to replace code that do the same thing | Email to owner or whoever committed that code
Suggest Library Upgrades | Suggest the adoption of new versions of currently used libraries | Email to owner 
UML Extractor | Extract UML from code | Put the UML into GitHub wiki for the repo
Module Extractor | Extract reusable major components into its own repo | Email to owner with Extracted module
Style Extractor | Analyse current master branch to extract coding style that's been followed (e.g. naming conventions) | Put that into the project wiki
Import Cleaner | Delete unused import | Submit PR
Remove Unused | Remove unused private methods | Submit PR
Null Checker | Check for potential NPE | Issue or PR
Issue Summary | Summarizes events relating to issues in a certain time period | Email to owner



Many of the above can also be limited to newly created or existing pull requests where the feedback mechanism will be comment in the pull request or status in the pull request (similar to travis-ci)

