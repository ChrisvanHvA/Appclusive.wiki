# Version Control :cop:

> Git is a version control system that developers use all over the world. It helps you track different versions of your code and collaborate with other developers. - Anna Skoulikari [(freecodecamp)](https://www.freecodecamp.org/news/what-is-git-learn-git-version-control/)

Since multiple developers will be working on this project, we established a few 'git rules' in order to make sure everything runs smoothly.

## Git branches :deciduous_tree:
Anna Skoulikari writes and explains how branches are really important because they make it a lot easier to collaborate with other people and to work on multiple features. That last aspect is especially interesting for us. Using branches is going to be beneficial for our workflow to seperate features into branches. [Bitbucket](https://www.atlassian.com/git/tutorials/using-branches) explained in a Git tutorial that by seperating features into branches, it will be possible to work on several features at the same time, but it also keeps the main branch free from questionable code.

So, to summarize, using branches makes it harder for code to get merged into the main code base (main branch), and it gives us the opportunity to test and clean up said code before merging it into the main branch.

## Git leader and pull requests

The team appointed Maijla as the 'git leader' due to her experience as a developer. Developers of this project should not directly merge code into the main without running this through the git leader first (this usually never happens). In other cases, when working on a branch and the feature or aspect of the app has been completed, developers will need to create a pull request.

Using pull requests will allow the git leader, and other developers, to review code and make sure it is up to standards (as mentioned in [Coding standards](https://github.com/noyamirai/cmd-online/wiki/standards)) and doesn't contain any merge conflicts. These pull request can then in turn be linked to our to-do list (issues) and helps us keep our project schedule up-to-date. The branch can only be merged into main after approval from the requested reviewer.

Another rule we established was that any type of commit message is fine, as long as it clearly states what you did. 
