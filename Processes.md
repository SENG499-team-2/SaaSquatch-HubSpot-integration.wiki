# Introduction
The Processes page has everything related to SENG 499 Team 2's development process.

## Writing Trello Cards

Trello cards are used for tracking tickets which are actionable items that are to be completed by team members.

When writing a Trello follow these steps:
1. Choose an appropriate template for the ticket you're writing
2. Fill out the Description and Acceptance Criteria
3. Place the card into the Backlog
4. if you area assigned a ticket you are responsible for its completion by the assigned deadline. Ensure that it is in the doing column and that your scrum master is notified if you need, there are blockers, or you wont complete the ticket on schedule.

### Adding A Ticket In The Middle Of A Sprint

If the ticket is not urgent it can be estimated and assigned at the next sprint meeting. If the ticket is urgent please notify the Scrum master for your team and plan to schedule the ticket.

### A Ticket Is Too Large

If you discover a ticket you've been given is too large to be captured by one card, break down the tickets into as many cards as needed and coordinate with you Scrum master to assign and prioritize the tickets.

## Ticket Estimation
We'll use [Story points](https://www.scrum-tips.com/agile/scrum-agile/scrumtheory/definition-story-points/) for ticket estimation. We'll use the fibonacci numbers: 1, 2, 3, 5, 8, etc.. When using story points consider the following 3 factors when making an estimate:

* Complexity
* Uncertainty
* Effort

Velocity will be calculated at the end of each sprint.

## Writing Agile tickets [1]
**1. Value**

Each ticket should be tied to the value of the product. If asked, why are you working on this ticket you should be able to state the value that the ticket provides to the overall project. Better yet, write the value in your ticket as a user story:

As a **user**
I want to **function/unit of work**
So that **value**

**2. Small**

Each ticket must articulate a work item that can be completed within one sprint. If it is any longer it should be broken up into multiple tickets. Keeping tickets small allows us to more easily pair tests to work items. In addition, having smaller tickets with clear estimations makes planning our sprint easier.

**3. Independent and Negotiable**

Each ticket we write should able to be shipped without being blocked by any other ticket. This forces us to have awareness of coupling of tasks and to seek implementation solutions that work for the entire team.

**4. Estimable and Testable**

Take ownership of the task and the deadline. Work with your scrum master to assign a deadline that feels reasonable. Also, gauge the tickets difficulty in the form of story points. Story points are used to estimate the difficulty of implementing a given user story, which is an abstract measure of effort required to implement it. In simple terms, a story point is a number that tells the team about the difficulty level of the story. Difficulty could be related to complexities, risks, and efforts involved [2]. As for testing, each ticket must have a given when then acceptance criteria. Furthermore, these criteria should also appear in the test files relevant to the feature.

[1] https://www.heady.io/blog/foundations-of-agile-ticket-writing-a-4-part-series#

[2] https://www.visual-paradigm.com/scrum/what-is-story-point-in-agile/


## Pull Requests

### Main Branch

Steps for making a pull request:
1. Submit the pull request
2. Add a Trello card labelled 'Whole Team' to the blocked list detailing the request

Steps for merging a pull request:
1. Have the Scrum master and at least one other developer review and accept the changes
2. The last developer to review the request merges in the changes
3. The developer who merged in the request then moves the associated Trello card to Done

### Team Level

Steps for making a pull request:
1. Submit the pull request
2. Add a Trello card with the appropriate team label to the blocked list detailing the request

Steps for merging a pull request:
1. Have at least one other developer on your team review the request
2. The last developer to review can then merge the request into the team's branch
3. The developer who merged the request then moves the associated Trello card to done

## Git Branching Model

### The Main Branch

Teams are encouraged to integrate their branches into main as soon as possible. Conflicts will happen. Scrum masters will do their best to plan items that will reduce conflicts but they're still going to occur.

If a conflict does occur, the team that tried to merge will try to resolve the conflict by adjusting their changes. If it's not possible for one team to handle the conflict, then the teams involved will stop what they are working on and collaborate to resolve the conflict.

The main branch is never to be left in a state that is known to have conflicts. If the conflict cannot be resolved the main branch will be rolled back and the teams will meet to coordinate their items with each other.

### Team Branches

Each team should have one main branch with the name of their team. For example, *Frontend* would have a branch *frontend*.

Every team will have one branch with the same name as their team. If at the end of a Sprint a team is dissolved or renamed, their branch is to be merged into the main branch and deleted.

Each member will checkout their own branch from the team branch. Frequent integration is encouraged as it will help with integrate all of the team branches.

## Stand Up
Team members need to answer the following three questions for every stand up:

1. What did I do yesterday?
2. What were my obstacles?
3. What am I working on?

### Synchronous
Synchronous stand up sessions are held on Monday, Wednesday, and Friday. The meeting leader will go first in answering the three questions and then will call on the other team members to answer the three questions.

### Asynchronous
Asynchronous stand up are held on Tuesday and Thursday as these days do not have synchronous stand up sessions. Luciano will start the thread in Slack on these days and other team members will reply with their answers.