This document aims to capture all the current details of how we’re running sprint-based, two-week development cycles for most of the AIFoundry projects. It is a running document in the sense that it tracks what is happening in reality. If we need to change what we do \-- let’s capture those aspects in the comments. Once we agree that a process change needs to be applied, we’ll promote comments into the document’s main body.

Our development process is currently structured in two-week ***sprints***. We use [GitHub Projects](https://github.com/orgs/aifoundry-org/projects) as a Tracker to keep tabs on what gets delivered in each sprint and facilitate our sprint planning. Other tools (such as Google docs) may be used on an ad-hoc basis, but GitHub Projects is the only tool that is supporting our sprint mechanics. Or to put it another way: “if it ain't in the GitHub Projects \- it is NOT supposed to be worked on during the sprint”.

Each two-week sprint consists of a set of stories that have been promoted to the backlog during ***Sprint Planning***. Sprint planning happens every other Tuesday (6 days before the sprint that is being planned begins). Each sprint ends with a ***Sprint Demo*** that happens every other Tuesday (two days after the sprint ends).

## Sprint Stories

A sprint story designates a chunk of work that is expected to be completed by an individual engineer within a given sprint. Each story MUST be classified into the following categories:

* ***Feature***: stories that provide verifiable business value to the team’s customer (e.g., “Add a Special Instructions field to the device page,” “As an enterprise manager, I want to see my history load in half a second so that I can find previous items,.” The delivery team gives each feature a story point estimate during iteration planning. Valid story states are unscheduled, unstarted, started, finished, delivered, accepted, or rejected. Features are the only type of stories that get difficulty estimation (see below).
* ***Bug***: represent unintended behavior that can be related to features (e.g., “Login box is the wrong color” or “Device reboots under heavy load”). Bugs have the same states as features. Note that we currently don’t estimate bugs since we assume a fairly constant load of bug fixing on the team. A different way to look at it is: all bugs get estimated at 0 points. If they are more than that \--, they have to become features.
* ***Chore***: stories that are necessary but provide no direct, obvious value to the customer (e.g., “Update SSL Certs”). Because they don’t typically require extra validation when they’re finished, the states for chores are just unscheduled, unstarted, started, and accepted, just as Bugs Chores don’t get an explicit point estimation.

Stories classified as “Feature” MUST have a demoable outcome at the end of the sprint. Stories classified as “Bug” and “Chore” are encouraged to have a demoable outcome (which a lot of times can be structured as a guided tour of debugging tools and techniques used to diagnose and resolve the problem).

Each story MUST have a clear synopsis and description.

There MUST be a designated engineer on the story before it can be put into the backlog during sprint planning. We try to discourage stories that are active:

* stories that have multiple designated engineers (you can alway CC other instead)
* larger than a single sprint (they need to be broken up into smaller stories)

To help with the latter point, we use the following scoring of each story. Each story MUST be scored before it can be promoted into the backlog:

* 0 points: a story is expected to be done in less than a day
* 1 point: a story is expected to be done in a couple of days
* 2 points: a story is expected to take at least one week, but less than two weeks
* 3 points: a story is expected to take two weeks and may even spill into the next sprint

During sprint planning, 3 point stories are being actively monitored for whether they still need to be broken up into smaller chunks. Scoring of the stories and prioritization of stories before promoting them into the backlog is done during each team’s sprint pre-planning meetings and is expected to be driven by project leads of each individual area. Note that we are currently NOT scoring Bugs and Chores (since we assume a fairly constant load on those). We may decide to do this later on as per some suggestions here: https://www.pivotaltracker.com/blog/bugs-chores-estimate-estimate.

## Sprint Epics

***Epics*** are a mechanism of grouping stories into buckets of long-running developmental tracks. By default, we always have at least one Epic for EVE-OS and one Epic for ZEDCloud (these are catch-all buckets for stories that don’t fit neatly into more precise buckets). An example of a specific Epic is “Storage,” which tracks our end-to-end rearchitecting of Storage subsystems in EVE-OS and ZEDCloud. New Epics are rarely created, and when they are needed, they MUST be discussed at the Sprint Planning meeting. Each Epic MUST have a Project Lead name associated with it.

## Sprint Planning

We expect that before an official sprint planning, each project lead has gone through the process of scoring and prioritizing stories that are going to be proposed for the next sprint. Dima and Robert are responsible for making sure that this process converges between different project leads, and they are also responsible for catch-all Epics (EVE-OS and ZEDCloud). Proposed stories MUST be arranged in the icebox above the delimiter so that they can be reviewed by Product Owners (Roman and Padraig) before the sprint planning.

There MUST be enough demoable stories proposed for each sprint.

We go Epic by Epic during each sprint planning, and a Project Lead associated with an Epic gets to propose stories for the next sprint. This is the time when questions from the rest of the R\&D team get addressed. Once the story is committed to the next sprint, it is expected to be delivered within a single sprint.

Every Engineer in the team should have stories assigned to them for the duration of the sprint, and that they have deliverables for every sprint.

At the end of each sprint planning, we tag all the stories assigned to a given sprint with a label that reads sprint-YEARMMDD, where YEAR MM DD is a date on which this sprint is expected to complete.

## Daily standups

Each “team” is expected to have daily standups that are conducted by either a project owner. Daily standups are expected to be quick (all technical discussions are acknowledged but vectored off to different meetings) and answer three basic questions for each team member:

* What are you planning to work on today?
* Do you expect to be blocked by anything, or do you need help?
* Do you need to revise stories committed to this sprint (re-score, flag as slipping, etc.)?

## Story Status Update:

We need a clear definition of the different status updates

- When does status change to “Restart”?
- Accept / Reject \- when does status change to “Accept / Reject”?
- What does “Deliver” mean?
- What does “Finish” mean?
- What does “Start” mean?

I know the above points are silly to explain, but I believe we need a concise way to describe what each state means and what it does not.

Story Documentation / Status Update:
We need to state clearly our expectations on how details are documented in each story.  Sometimes, the stove moves into the delivery state without any comments.  Sometimes, we get a link to a PR or Jira.  I would like the developer to document most of the details inside the pivotal story with links to supporting evidence, blockers, etc.

##

## Sprint Demos

Sprint demos are the time when all the stories completed in a given sprint get accepted. All demoable stories MUST be accepted by Product Owners (Padraig). The rest of the stories MUST be accepted by Project Owner. All stories that have slipped must be re-prioritized for the next sprint. The process of accepting/rejecting the stories within 24hrs of the Sprint Demo.
The respective owners should complete the

As part of the Sprint demo and accepting stories the product owner should review all design docs and ensure they exist either in confluence or GitHub that capture the design details

If the feature requires changes to the UI or APIs, a story to update the documentation should be created.

## Retrospectives

Retrospectives are currently done by all team members, and they immediately follow the sprint demos. Retrospectives are expected to be free-form meetings answering the following questions regarding past sprint:

* What went well?
* What didn’t go well?
* What’s the proposal for improvement?

While the above questions are used as an overall framework of the meetings, there are expected recurring themes. For example, in the “what didn’t go well?” bucket, we expect to have a lot of discussions about stories that slipped into the next sprint or were mis-scored.

The product owner should review the teams’ velocity and make changes as necessary to ensure the teams are being productive and closing out stories consistently.

While not strictly part of the sprint process, the product owner needs to review the overall progress towards completing the EPICs and release goals and timelines.