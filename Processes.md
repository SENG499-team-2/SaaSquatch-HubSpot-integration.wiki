# Introduction
The Processes page has everything related to SENG 499 Team 2's development process.

## Demo
Demo criteria:
1. Implementation resolves the issue(s) 5%
2. Quality of the implementation 5%
3. Size and challenge of the implmentation 5%
4. Presentation
   1. Before state is explained 2%
   2. Issue/feature is clearly described 2%
   3. Code is merged in 1%

## Writing Trello Cards

Trello cards are used for tracking tickets which are actionable items that are to be completed by team members.

When writing a Trello follow these steps:
1. Choose an appropriate template for the ticket you're writing
2. Fill out the Description, Acceptance Criteria, Priority, and Estimation
3. Place the card into the Backlog

### Terms
* **Acceptance Criteria** contains the user stories written in Gherkin syntax associated with the ticket
* **Priority** in ascending order can be **Low**, **Medium**, **High**, **Critical**
* **Estimation** estimate for the ticket in Story points
* **Critical** is a special priority that means the ticket must be completed ASAP

### Adding A Ticket In The Middle Of A Sprint

If the ticket is not urgent it can be estimated and assigned at the next sprint meeting. If the ticket is urgent please notify the Scrum master for your team and plan to schedule the ticket.

### A Ticket Is Too Large

If you discover a ticket you've been given is too large to be captured by one card, break down the tickets into as many cards as needed and coordinate with you Scrum master to assign and prioritize the tickets.

## Ticket Estimation
We'll use [Story points](https://www.scrum-tips.com/agile/scrum-agile/scrumtheory/definition-story-points/) for ticket estimation. We'll use the fibonacci numbers: 1, 2, 3, 5, 8 where 8 is the maximum. If a card is larger than 8 consider breaking the ticket into smaller tickets. When using story points consider the following 3 factors when making an estimate:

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

What a pull request needs:
1. Include the sprint goal(s) relevant to the pull request's changes
2. Include a link to the trello ticket related to the pull request
3. A short description of what the pull request accomplishes or why it's necessary
4. Recommended feedback for others to repond with

Steps for making a pull request:
1. Submit the pull request
2. Add a Trello card labelled 'Whole Team' to the **In Review** list detailing the request

Steps for merging a pull request:
1. Have the Scrum master and at least one other developer review and accept the changes
2. Once the request is approved the developer who submitted the pull request merges their branch into main
3. The developer who merged in the request then moves the associated Trello card to Done

## Git Branching Model

We are using trunk based development. Each developer creates a branch for the feature they are working on. Pull requests are then submitted to the main branch. Whether or not a branch is deleted after is up to the developer who submitted the pull request.

## Stand Up
Team members need to answer the following three questions for every stand up:

1. What did I do yesterday?
2. What were my obstacles?
3. What am I working on?

### Synchronous
Synchronous stand up sessions are held on Monday, Wednesday, and Friday. The meeting leader will go first in answering the three questions and then will call on the other team members to answer the three questions.

### Asynchronous
Asynchronous stand up are held on Tuesday and Thursday as these days do not have synchronous stand up sessions. Luciano will start the thread in Slack on these days and other team members will reply with their answers.

## Use Webhooks Locally Using ngrok
[ngrok](https://dashboard.ngrok.com/) allows you to redirect traffic from a public domain to a local web server port. This is only for development testing. Please be careful redirecting traffic this way as ngrok is a third party app.

### Setup
1. Install and unzip ngrok: https://dashboard.ngrok.com/get-started/setup
2. Expose port `./ngrok http 8000`
3. Subscribe listed forwarding address to webhook for HubSpot through UI. App settings -> Webhooks. Add ngrok URL to subscribe with `/hubspot-webhook` to path. Make sure to activate this subscription.
4. Add the subscription URL to the environment variable `HUBSPOT_WEBHOOK_URI`.
5. Subscribe listed forwarding address to webhook for SaaSquatch through UI. Settings -> Webhooks -> Create Subscription. Subscribe the ngrok URL with `/hubspot-webhook` appended to path.

Note: ngrok will reset the path after 2 hours or if you quit and restart it. The subsribed webhook will need to be updated each time.


