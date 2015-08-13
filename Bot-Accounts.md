# Bot Accounts

**For now, all bots will act under the same account for simplicity and to avoid the hassle of creating an account for each bot added.**

------------------------

The following captures some ideas that might be useful in the future regarding:

- the responsibilities of different bot accounts (and bot)
- how the accounts (and bots) should work together
- why they are proposed to interact in such a way 

## The Organization Account
- projects that requires pull requests are forked to this account
- all the specific bot accounts have access to make changes to the forked repositories on the organization account
- all the bot accounts are member of the organization

## The Individual Bot Accounts
- Each analysis bot has an account of its own
- The account has push permissions to forked projects that signed up for their service
- A bot would use it's own account (author and email info) to:
 - create commits on and push code to their branches of the forked repository in the organization
 - submit pull requests to original repositories (if needed)
 - leave comments on existing pull requests (if needed)
 - create issues, comment on issues, etc.

## The Fetcher/Admin Bot Account
- has permission to fork repositories to the AnalysisBots organization
- has permission to add/remove permissions of the individual bot accounts
- The bot is responsible for:
 - handling requests of a bot to fork project
 - organizing sign up for different bots and related permission issues of the bot accounts
 - withdraw permission of bot whose performance is unsatisfactory (ie. project withdraw from a bot, complains from the community or bad feedback in terms of pull request acceptance rates)
 - cloning signed up projects (change remote to the forked repository as necessary)

## Reasons for this design
- We don't want to clone the same project multiple times
- We want to separate the changes and actions of each bot so people can distinguish between the changes though the commit author. We also want it so the performance of one bot will not influence the perception of other bots.
- The cloned repository and information about feedback, permission, sign up, etc. will be accessible through a common data-store possibly managed by the Fetcher/Admin bot
- We want to have mechanism to remove unsatisfactory bots
- We want to have high modularity and encourage researchers and interested people to write bots for this platform