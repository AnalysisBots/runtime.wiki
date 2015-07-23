# Necessary pieces to build:
* Varieties of useful bots
* Sign up procedure google form and interface to read results
* Component to pull the project (simple version)
* Component to notify the project (simple version)


## Sign up procedure: 
 1. Project member of project P creates a project wiki page W that specifies how the project wants to use analysis bots. This page has a specific format (described below).
 2. P fills out a web form F to tell the analysis bots runtime the wiki page W (e.g., via google form).

Format of the web form F:

 - The url of the wiki page (we assume that the project hosting the wiki page is the project to analyze)

The wiki page W specifies:

 - Bots to sign up for
	 - These have specific names, and parameters
 - When should they run
	 - This may require being added to event notification hooks (e.g., POST)
 - What artifacts should they run on
	 - Source code (which branch)
	 - Pull requests
	 - Wiki pages
	 - Issues
 - How to notify the project of the results
	 - email
	 - twitter
	 - wiki page in the AnalysisBots org space
	 - wiki page for the project
	 - pull requests
	 - issues
	 - comments on pull requests