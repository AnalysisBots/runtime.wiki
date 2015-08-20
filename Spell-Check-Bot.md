### Current State:

We have a minimal working spell bot that replace any spell mistake it found in the `README.md` with the first suggestion that `PyEnchant` gives. (`PyEnchant` gives suggestion based on aspell.) The bot will create pull request. 

### Necessary Improvements to be made:

- Take into account of the project name and avoid checking of embedded code and usernames of the contributors for this to be usable
- Better metrics of the spell suggestions to avoid providing the wrong suggestions
- Monitor the feedback provided on the pull request
- Check more files and more file 
- Allow custom filter? (words to ignore)