Big Idea:
- Check the files in a GitHub repository against corresponding style guides
- Triggered by newly created or synchronized pull requests through web-hooks
- Leave comment on the pull request about the analysis result

# Current Goals:
Since we are focusing on designing the interfaces between runtime and bots, we are working on enabling the use of web-hooks as triggers for analysis and leaving comments on the pull request indicating the result of the checks. 

- Check the `.py` files changed in the pull request against PEP8 using `pep8` library
- Set up a minimal server-like behaviour to respond to web-hook POSTs. 
- Leave a general comment on the pull if the checks passed
- Leave comments on specific lines where the checks didn't pass

# Later Expansions:
- Comments on pull requests with raw patch that can be applied with git am (since it is not a common GitHub practice to create a pull request on the branch that the that the analysed pull request came from)
- Accommodate other languages   
- Accommodate choosing or customization of style sheets

### Original Proposal on July 23rd
  - work on newly created pull requests
  - limit analysis on 3 languages and one simple refactoring per language
     - javascript: variables should be declared at top of current scope (probably need AST of some sort)
     - java:       remove unused imports
     - python:     choose an idiom (`something is not None` rather than `not something is None`)
  - comments on pull requests with raw patch that can be applied with git am
  - different interfacing; slightly more complex language dependent analysis


# Later Goals: