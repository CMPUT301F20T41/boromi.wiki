## Table of Contents
1. [Description](#description) 📃
2. [Creating Issues](#creating-issues)✏
3. [Development Lifecycle](#development-lifecycle)🔁

## Description
This page serves as a set of guidelines to streamline the development process and conventions to be used. This is a living document, so please add to it if you think of anything that is missing and would be beneficial to the developers.

## Creating Issues
GitHub's "Issues" is a somewhat misleading name because it should be used for far more than just problems/bugs within a project. An issue should be created for any of the following task types.
1. Core Functionalities
2. New Features
3. Code Maintenance (Refactoring, optimization, etc.)
4. Bug Fixes
5. Documentation
6. Creating test cases

#### Step 1: Template
When creating an issue, please use the following template.
```
## Description
Tell why this issue has been created, what is the goal of completing this issue?

### Deliverables
What does the completion of this issue look like? Is it a demoable feature? Is it a new page on GitHub Wiki?
If there's more than 1 deliverable, create a numbered list of deliverables, like the following.
1. Deliverable 1
2. Deliverable 2
3. Deliverable 3
```
#### Step 2: Attach Labels
After you've filled out the template for your issue, you need to give it a set of labels. Each issue should have 4 labels: Priority, Type, Status, Length
* **Priority:** How urgent is the completion of this ticket? This tells other developers which issues to work on first.
* **Type:** What kind of "issue" is this? Is it a bug fix, a new feature, a set of test cases that need to be created?
* **Status:** What is the status of this issue? Has it been assigned to anyone? Is it in progress? Is it blocked by another issue?
* **Length:** How long should it take to complete this issue?

#### Step 3: Attach to Project Board

You also need to attach your issue to a project board. In our case, we only have one project board.

#### Step 4: Attach to Milestone
The last thing you need to do when creating an issue is attaching it to a milestone. We have four milestones (Part 1, 2, 3, 4); assign your ticket to the appropriate milestone.

## Development Lifecycle
The development lifecycle of an issue should look something like this

![Untitled Diagram](https://user-images.githubusercontent.com/39068407/96489306-83775a00-11fc-11eb-9a69-2c2ec0d45a7c.png)
### Find an issue to complete
As a developer, you should be looking for available, high priority issues, which are not blocked.

### Ensure your development branch is up to date
You want to make sure that you create your branch using the most up to date code. Apply the following steps to ensure you have the most up to date code
1. Execute ```git branch```, this will tell you which branch you're currently on.
  * If you see that you are on ```development```, continue to step 2.
  * Otherwise ```git checkout development```
2. Execute ```git pull```, this will grab the most up to date code from the development branch in the repository.

### Create a new branch locally
When you create a new branch, it should be done with the purpose of solving one and only one issue. Follow the naming convention ```<your-name>/<issue-type>-#<issue-id>``` when creating your branch. An example branch name would be ```brock/bugfix-#39```
1. To create this branch locally, execute ```git checkout -b brock/bugfix-#39```
2. Set the upstream branch for this new branch ```git push -u origin brock/bugfix-#39```

### Work on Issue
This stage is going to be the bulk of the work when completing an issue. It is important to stay focused on your completing your issue and not performing any fixes which are not related to your issue. Otherwise, you'll end up with a messy branch which has seemingly random fixes.

**For example:** *"I'm working on a feature but I noticed that a preexisting class was lacking proper documentation. Should I go ahead and document the class?"*

**Answer:** No, please create an issue on GitHub which relating to the missing documentation.

### Push changes to the repository
This stage is done during the "Work on issue" stage. Whenever you've reached some significant milestone which contributes to completion of the issue do the following
1. Stage the changes of the related files ```git add related-file1 relatedfile2 etc```
2. Commit the changes ```git commit -m "Detailed description of work done"```
3. Push the changes ```git push```

### Create a Pull Request
Once you feel you have completed your ticket, create a pull request on github and request a reviewer to go over your code. Use the following resource if your are unsure of how to create a pull request

[GitHub Docs For Creating a Pull Request](https://docs.github.com/en/free-pro-team@latest/github/collaborating-with-issues-and-pull-requests/creating-a-pull-request)