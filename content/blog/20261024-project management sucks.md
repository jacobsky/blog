+++
title = "Project Management has a Problem"
date = 2026-10-24
tags = ["project development", "software", "development"]

draft = true
[extra]
mermaid = true
+++

After reading one of the latest anthropic blogs about how they conduct code reviews and basically reading it as an advertisement for why "reviewing code like a frontier AI lab that ships slop" it got me really thinking about just... project management in general.

Behavior-driven Development, Domain-driven development, Data-driven Development, Test Driven Development, Feature-driven, Spec-Driven, Outcome-Driven, Lean, Scrum, Agile, Kanban, Continous Flow.... I'm tired boss.

While I initially latched on to the idea that it's a problem was specifically related to the driving, the more that I think about it, the more that I realize it's really just the fact that most project management solutions don't really solve communication.

## Problem the first, Something Driving Development

My hot take is that it's not "having something drive aspects of your development", but rather the fact that most of these let "an object without meaningful agency" take the wheel in the development process and become the main driving factor.

Driving development is something that has to shift with priorities. Sometimes it's features, sometimes it's compliance, sometimes it's just getting all your testing up to snuff so you can proceed forward with confidence. Other times it's budget. But the key thing is that the driving forces are what establish the outcomes, but the drivers continue to be the developers that help steer the project in the correct direction to meet those needs. Offloading the decision making and driving of a project to something that isn't human is _always_ wrong.

## Problem the second KPIs

In theory, KPIs are simple metrics that can help people to observe a projects longterm health, but in practice, it quickly follows goodhart's law and makes them targets that hide the actual true operational status, health, etc. They quickly become useless as everyone works just hard enough to ensure that the metrics look good no matter how they have to cook the books. This is part of why you'll see things like cloud providers _obscuring their availability metrics_ or doctoring "downtime" to be only a specific subset of problems with a service that they are legally and contractually obligated to report.

## Problem the Third Communication breakdown

Communication breakdown. I think the biggest thing that leaves me feeling rather exhausted with most project management stuff is that there is the inconsistency by which most project management solutions operate.

If jujutsu (the VCS not the martial arts) taught me anything, shitty tools (like git, jira, anything made by microslop) are ultiamtely the biggest drains on a project's motivation. Why? Because they add a huge unnecessary amount of tired, exhausting, and needlessly obtuse ceremony to every interaction. The purpose of a tool is to simplify by adding structure or an abstraction to what you are doing.

To follow with the very intentional version control example: The reason why git _sucks to use_ is because it gets in the way. Want to work on a new feature? Okay, start a new branch. Oh, you were in the middle of working on a feature and need to swap? Better figure out how to commit your work _or_ be well versed in the dance to make a worktree. Want to actually send your changes to a remote repository? You better already know if you are team rebase or team merge.

When you consider how a proper tool (like JJ) actually just solves a problem and stays out of your way (changes get saved as you work, branching is taken care of for you, it's all changes anyways, to merge v rebase doesn't matter).

Project management needs to be the same way. While flexibility for implementation is good, the process needs to be simple and direct. The goal of project management is ultimately to facilitate communication. Things like being able to figure out the progress of a task without bothering the person working on it, allowing you to organize the task lists in a visual way everyone on the team can immediately check and track. Etc.

## There's good ideas

Project anagemnet as a whole does serve some very important purposes. That being linking the information from one group (the tech folk) to the business folks, and allowing there to be taginble  that help a lotsuch that it allows for you to speed up the development process by reducing the need for direct alignment instead of

## Bad Execution
