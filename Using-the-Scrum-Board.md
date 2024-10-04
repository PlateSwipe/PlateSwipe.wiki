# Using Scrum Board
The scrum board is where we will be organizing our sprints. The board is separated into 3 views:
* the global view: 
Shows every task in it's status column, allowing us to transfer the task from one to another and visualize the current state of the project.
* the sprint view:
Shows the current sprint tasks.
* the personal tasks view:
Shows only the tasks assigned to you.

> ⚠️ **Warning:** If you modify a filter in a view, do not save it as it will apply to everyone.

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
- Sprint Backlog: for the tasks to be done in the current sprint
- In Development: tasks currently being worked on by someone
- In Review: tasks that are waiting for a review
- Done in S1: tasks done in sprint 1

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

### User Story Issue Number
It's important to relate a task to  it's user story to check what has been done and what is to do to complete it.
The number corresponds to the one the number of the issue corresponding to the user story. 