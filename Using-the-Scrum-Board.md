# Using Scrum Board
The scrum board is where we will be organizing our sprints. The board is separated into 3 views:
* The global view: 
Shows every task in it's status column, allowing us to transfer the task from one to another and visualize the current state of the project.
* the Current sprint view:
Shows the current sprint tasks.
* the personal tasks view:
Shows only the tasks assigned to you.

> ⚠️ **If you modify a filter in a view, do not save it as it will apply to everyone.**

## Adding Tasks
Here is a quick explanation of how to add tasks to the board.

1. Go to projects (not in the repo, but in the organization) on any of the views.
2. Click on _add item_
3. Name your task. Give a clear and concise title, ex: "Fix sign in bug when using chrome" or "Add delete ingredient button on fridge screen"
4. Define the properties ex: sprint number, task type, etc

## Task Properties
### Status
One of the following:
- Product Backlog: for user stories
- Sprint Backlog: for the tasks to be done for a certain user story or just to be done
- In Development: tasks currently being worked on by someone
- In Review: tasks that are waiting for a review
- Done: tasks that are done

### Sprint
Simply the number of the sprint.

### Task Type
One of the following:
- Frontend: Anything related to view/UI
- Backend: Anything related to the model or view model
- Design: task that change the direction of the app ex: Figma tasks, user stories
- Config: tasks that change the function of the repo, ex changes to resources, libraries, readme, CI
- Other: an uncategorized task

### Priority
- P0 is currently essential to the app, should be finished this sprint
- P1 is not essential, but still fairly important
- P2 is additional, doesn't need to be done necessarily this sprint

### Nature
Either a:
- User story
- Bug, for fixing or reporting bugs
- Feature, working on features
- Technical Task, more general things like  working on the CI

### Epic
The user story or feature this task contributes to.

### Estimated and Actual time
Before doing a task give an estimate of how much time it will take you to finish the task. Once you've finished the task, simply give the actual time it took.

### Sprint
The number of the sprint this task belongs to.

### User Story Issue Number
It's important to relate a task to  it's user story to check what has been done and what is to do to complete it.
The number corresponds to the one the number of the issue corresponding to the user story.

## How to Use it
1. First write the user story in the ``Product Backlog`` column.
2. After Deciding to Complete this user story in the current sprint set the ``Sprint`` parameter of the user story to the number of the current sprint and transform the user story into an ``issue``.
3.  After this, divide the user story into multiple tasks in the ``Sprint Backlogs``, set their ``Sprint`` parameter to the number of the current task.
4. In the description of the task write a sentence to inform to what User Story it is related to :
        ``Related to #$number_of_the_user_story$``
5. When you start working on the task, transfer it to the ``In Developpement`` column.
6. If the task you are currently completing needs a PR review, in the PR:
    * In the ``Projects``section select the ``PlateSwipe Project``, select the arrow pointed downwards and set the ``Sprint`` parameter to the number of the current sprint.
    * In the section ``Developpement`` link your PR to the issue it is solving.
7. Put your PR into the ``In Review`` column.
8. After your PR has been reviewed and merged, you can put the task in the ``Done`` column and don't forget to close the issue if it has not been done automatically by the merge of the PR.
