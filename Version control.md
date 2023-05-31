> Git is a version control system that developers use all over the world. It helps you track different versions of your code and collaborate with other developers. - Anna Skoulikari [(freecodecamp)](https://www.freecodecamp.org/news/what-is-git-learn-git-version-control/)

Since multiple developers will be working on this project, we established a few 'git rules' in order to make sure everything runs smoothly.

## Git comments 💬
When commiting code, please use the following commit message structure:

- changed: message
- added: message
- removed: message

Example:

```
git commit -m "changed: tags in index.html"
```

## Git branches :deciduous_tree:
Anna Skoulikari writes and explains how branches are really important because they make it a lot easier to collaborate with other people and to work on multiple features. That last aspect is especially interesting for us. Using branches is going to be beneficial for our workflow to seperate features into branches. [Bitbucket](https://www.atlassian.com/git/tutorials/using-branches) explained in a Git tutorial that by seperating features into branches, it will be possible to work on several features at the same time, but it also keeps the main branch free from questionable code.

We will be using the following naming conventions for our branches:

```
s1-feature_name
```

The 's' represents 'sprint' and the number indicates the sprint number.