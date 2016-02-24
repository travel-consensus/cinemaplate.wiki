# Project Workflow

## Workflow management: Waffle.io

We'll be using Waffle.io to manage our project. [Access the waffle.io board](https://waffle.io/travel-consensus/cinemaplate/join).

The tool allows you to automatically interact with it via regular GitHub work. Please fully read and reference this [documented Waffle.io workflow](https://github.com/waffleio/waffle.io/wiki/Recommended-Workflow-Using-Pull-Requests-&-Automatic-Work-Tracking).

The short reference version (_for reference after reading the above article_):

### 1. One issue = one branch.

When you take on an issue, create a branch specifically and only associated with that issue. Use the issue number in the branch name to automatically associate the two using Waffle:

`git checkout -b "feat/branch-name-#1"`

(where #1 = the associated GitHub issue).

### 2. Push the branch to the remote.

`git push origin feat/branch-name-#1`

When this is done, Waffle automatically moves the issue to "in progress".

### 3. Issue a pull request

**Note**: It looks like when you create a pull request it defaults to making the pull request to the original nodedoubt/cinemaplate repo we forked from. Please ensure that the pull request is actually being made to **travel-consensus/cinemaplate master**.

When you issue a pull request, name the pull request:

"closes #1"

This automatically moves to "Needs Review" in Waffle.

### 4. Merge into master

When your branch has been reviewed and merged, it will automatically move to "Done" in Waffle.

### 5. (If you didn't read the article, read the article. If you didn't read the steps above, read the steps above.) 

After that -- tl;dr: If you follow these naming conventions, you almost never need to actually change anything directly on Waffle. It should take care of itself. 

## Team communication

### Standups

At the beginning of each work session (called "hacking" on the MKS30 calendar) we will have a 5-10 minute standup (10 min max). This is abnormally frequent, but helpful given the extremely short project length. A standup consists of:

1. Status on your current workload.
2. What blockers you are facing (if any).

### Tracking work

All project conversations and decisions should be documented:

1. Slack: For general project communication.
2. [GitHub Issues](https://github.com/travel-consensus/cinemaplate/issues): Notes and comments directly related to your work on an issue -- implementation, blockers faced, etc. Err on overcommunicating here.
3. [Waffle.io](https://waffle.io/travel-consensus/cinemaplate): For a general overview of the state of the project. As stated above, you should not generally have to specifically change anything on Waffle, in order for it to update appropriately.

During each standup, I will document anything related to these issues that isn't yet documented.
