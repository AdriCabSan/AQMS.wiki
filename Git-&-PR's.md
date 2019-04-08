## Issues

### Labels

When you are creating a new issue you need to add labels to indicate status, type and priority. 

#### Status Labels

* **Status: Abandoned** - It is not longer relevant for the project. 
* **Status: Completed** - It was finished. 
* **Status: Blocked** - It depends on another task. 
* **Status: In Progress** - It is in progress. 
* **Status: On Hold** - It is ready to be taken. 
* **Status: Revision Needed** - Somebody needs to provide more information. 

#### Type Labels

* **Type: Feat** - It is a new feature.
* **Type: Fix** - It is a bug fix.
* **Type: Chore** - It does not affect src or test files.
* **Type: Docs** - It modify the documentation. 
* **Type: Style** - It does not affect the meaning of the code (white-space, formatting, missing semi-colons, etc)
* **Type: Test** - It add missing tests or fix them. 

#### Priority Labels

* **Priority: Critical** - It need to be completed right now. 
* **Priority: High** - It need to be completed for the next release. 
* **Priority: Medium** - It need to be completed for this sprint or the following sprint.
* **Priority: Low** - It need to be completed in the future. 

### Template

In order to be more explicit when you open an issue you need follow this template. 

>
> **Brief description**
> -----
> Help us understand the issue or todo. More clarity = Faster resolution.
>
> **Make sure your issue includes**
> ----
> - Appropriate tag s for _status_, _type_ and _priority_.
> - A gif / video that supports issue description (if needed).
> - Link(s) to related commit(s) or pull-request(s) (if needed). 
> - Link(s) to relevant resources to solve the issue (if needed).
> - Any sub-task list of necessary steps (if needed).
> - Any @mention for heads up (if needed).
>

## Git workflow

### Master and Develop branches

The central repo holds two main branches with an infinite lifetime **master** and **develop**.

#### Master

We consider master to be the main branch where the source code of HEAD always
reflects a production-ready state.

#### Develop

We consider develop to be the main branch where the source code of HEAD always
reflects a state with the latest delivered development changes for the next
release.

#### Master to Develop

When the source code in the develop branch reaches a stable point and is ready
to be released, all of the changes should be merged back into master. Therefore,
each time when changes are merged back into master, this is a new production
release by definition.

## Semantic Commits

We have very precise rules over how our git commit messages can be formatted. This leads to more readable messages that are easy to follow when looking through the project history. 

**Example:**
```
Fix[consultation]: Add hat wobble
^--^^------------^ ^------------^
|   |               |
|   |               +--> Description in present tense and Capitalised.
|   |
|   +---------------> Scope (Optional, lowercase)
|
+-------------------> Type: Feat, Fix, Chore, Docs, Revert, Refactor, Style, or Test. (Capitalised)
```

### Type
* **Feat:** A new feature
* **Fix:** A bug fix
* **Chore:** Other changes that don't modify src or test files
* **Docs:** Documentation only changes
* **Refactor:** A code change that neither fixes a bug nor adds a feature
* **Style:** Changes that do not affect the meaning of the code (white-space, formatting, missing semi-colons, etc)
* **Test:** Adding missing tests or correcting existing tests
* **Revert:** If the commit reverts a previous commit, it should begin with ``revert:``, followed by the header of the reverted commit. In the body it should say: ``This reverts commit <hash>``., where the hash is the SHA of the commit being reverted.

### Scope
The scope could be anything specifying place of the commit change. For example: consultations, person/medical-history, etc.

### Description
The commit summary contains succinct description of the change:
* Use the imperative, present tense: "Change" not "Changed" nor "Changes".
* Capitalize first letter
* no dot (.) at the end

## Pull Requests 

In order to have good PR follow this template:

> ## Description
> * Tell us what you did
> * Include tasks / migration / extra steps do you follow to complete it
> 
> ## Links
> * Include ;ink(s) to related 3rd party documentation, solved issue(s), commit(s) & PR(s)
>
> ***
> ### Remember
> - Follow Coding Guidelines by running `npx eslint yourfile.js` or `./node_modules/.bin/eslint yourfile.js`(optional,but will enhance code quality)
> - Run tests and add missing tests(not neccesary at the moment)
> - Update API Docs(when done)
> - Keep a clean commits history (squashed, atomic, semantic & meaningful)

## Workflow by example

Create a local feature branch from develop for development.

````
git checkout develop
git pull origin develop
git checkout -b feature/my-feature-branch
<note the "/feature" prefix>
````

Work in your feature branch and commit the changes.

````
git status
git add -A
git commit
````

Write a good commit message.

> The seven rules of a great Git commit message:
> 
> 1. Separate subject from body with a blank line
> 2. Limit the subject line to 50 characters
> 3. Capitalize the subject line
> 4. Do not end the subject line with a period
> 5. Use the imperative mood in the subject line
> 6. Wrap the body at 72 characters
> 7. Use the body to explain what and why vs. how

Share your feature branch.

````
git push origin feature/my-feature-branch
````

Open a Pull Request and ping project members for a code review.

Rebase frequently to incorporate changes in develop.

````
git checkout develop
git pull origin develop
git checkout [branch]
git rebase develop
<resolve conflicts>
````

Rebase your own feature branch to keep a clean history.

A good commits log:

````
* Add the models and forms for potatoes
* Add API to interact with potatoes, along with unit tests
* Add the comment dialog for reviewing potatoes
````

An ugly commits log:

````
* Add the models and forms for potatoes
* Decided that the is_spud field wasn't necessary and removed it
* Forgot forms partial
* Add API to interact with potatoes, along with unit tests
* One of the tests failed, fixed it
* Added the comment dialog for reviewing potatoes
* Fixed a typo
* Another typo
````

If everything's good, merge your branch to develop and push your changes.

````
git checkout develop
git merge [branch]
git push origin develop
````

Delete your local feature branch.

````
git branch -d [branch]
````

Delete your remote feature branch.

````
git push origin :[branch]
````

## Making a production-ready release

Create the release branch out from develop.

````
# On branch develop
git checkout -b release-[YYYMMDD]-[HHMM]
````

Branch name example: `release-20140325-1804`

As git-flow dictates: this new branch may exist there for a while, until the
release may be rolled out definitely. During that time, bug fixes may be applied
in this branch (rather than on the `develop` branch). Adding large new features
here is strictly prohibited. They must be merged into develop, and therefore,
wait for the next big release.

Once everything is ready, merge the release branch into master.

````
git checkout master
git merge release-[YYYYMMDD]-[HHMM]
````

Tag the release version.

````
git tag -a [YYYYMMDD]-[HHMM]
````

Merge the release branch into develop.

````
git checkout develop
git merge release-[YYYYMMDD]-[HHMM]
````

Finally, push the changes to the remote repository.

````
git push origin master
git push origin develop
git push origin --tags
````

***

### Resources

* [Pull Requests](https://github.com/ecaresoft/ecs-dev-guidelines/wiki/Pull-Requests)
* [Git merge and rebase](https://five.agency/git-merge-and-rebase-the-simple-explanation/)
* [A successful Git branch model](https://nvie.com/posts/a-successful-git-branching-model/)
* [Git Flow](https://discourse.ecaresoft.com/t/cirrus-git-flow/190/4)
* [What makes a good commit message?](https://hackernoon.com/what-makes-a-good-commit-message-995d23687ad#.w6cv0f8f6)
* [How to Write a Git Commit Message](http://chris.beams.io/posts/git-commit/)
* [Git commits: An Effective Style Guide](https://dev.to/pavlosisaris/git-commits-an-effective-style-guide-2kkn)