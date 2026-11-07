+++
title = "Project Management has a Problem"
date = 2026-11-08
tags = ["project development", "software", "development"]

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

Project managemnet as a whole does serve some very important purposes. There is an inherent need to establish a communication channels between people with drastically different responsibilities and view points.

Things like organizing projects into business goals, iteratively implementing tasks for quick feedback, and tracking progress are all good ideas, but the execution is generally flawed in a few ways.

## Flawed Execution

Naturally, the most people probably are aware of Goodhart's Law "Any Metrics that becomes a target ceases to be a good metric" and this still holds true for project management. Any kind of project that makes meeting certain criteria a part of performance evaluations is going to eventually devolve into everyone gaming the system. And this is true across organizations.

But that is often over simplifying things. It's not strictly metrics being flawed, but also how tasks are communicated. Task complexity is often abstracted behind something that "fits" the ceremony for the given process. Things like Story points, are equally as arbitrary as "How long to finish" for all but the simplest of tasks. Which causes a severe disconnect between

The disconnect only becomes more severe as you go further from the implementation. Much information about the actual struggles and results become about measurable deliverable features, functionality or bugfixes to the software this often fails to convey other valuable points like "exploration", "speccing", "establishing negative space in your spec" (determinine the 1000 ways to not make a lightbulb). Especially when you factor in how there is effectively a language barrier between Architypes and roles, the gaps of authority become apparent.

This leads to the final bit of flawed execution that I've seen. Authority. In most project management frameworks, the heirarchy is very specifically top to bottom in these frameworks and which leads to further disconnect as time to completion for tasks becomes more obscured at each level. An individual contributor doing it may be able to explain exactly what the problem is, but /if an IC has to explain directly/ the system isn't working. (Not cause and effect, like, the scheduling stuff).

Further emphasizing this is a bunch of needless ceremony that becomes more complicated than it needs to be. In some cases, the tooling used for the project management adds just as much of a burden as actually developing and working on the tasks. I have yet to find a tool that doesn't create (or lend itself to creating) more fiction.

And yeah. I dunno, I'm still exploring in my own thoughts how I might address this in my personal projects. So... to the one random internet stranger, if you are reading this there will be a follow-up at some point.
