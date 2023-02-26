# Rules for Contributing
Please read the following in full before making a contribution
* Please create a new branch before making changes (details below)
* Pull Requests will be reviewed before being merged and you may be asked to make revisions


## 1. Pick Up An Issue
* Browse issues and find one you feel comfortable with working
* Look at the DoD (Definition of Done) to see what needs to be done for the issue to be considered complete
* Comment on the issue and ask to be assigned

## Completing Your Issue
* In your cloned repo, ensure you are in the master branch `git checkout master`
* Pull all the latest changes `git pull master`
* Create a new branch for your issue and give it a name relating to the issue `git checkout -b your-branch-name`
* Make your changes
* Add all changed files to your commit `git add .`
* Commit your changes `git commit`
     * Make sure your commit message is descriptive
     * The first line of your commit message MUST include the words: closes, fixes, resolves followed by the issue # (ex. fixes #5, or resolves #7)
     * The second line of your commit message should be more descriptive explaining what you did
* Push your commit `git push -u origin your-branch-name`
     * This command will give you a link which will direct you to a page where you can submit your pull request

## Requested Changes
If you get this after submitting your pull request, it means that your change needs a little more work before it can be merged. No problem! The person who requested the changes will specify what needs to be done. If you have any follw-up questions, just ask. Make sure that you make the changes to the same branch and commit them. GitHub will automatically track that changes have been made and that it needs re-review. You should also mark the requested changes as resolved once you are done making them!