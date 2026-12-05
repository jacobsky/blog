+++
title = "Learning to Survive AI with your skills intact"
date = 2026-11-29
tags = ["learning", "software", "development", "AI"]

[extra]
mermaid = true
+++

If there is one proper "crisis" related to the proliferation of AI and AI agents in software engineering, it is the risk to the skilling of juniors and senior engineers alike. While vibe coded slop is also an issue, it's something that will only affect those that partake in lazy and short sighted meat proxy behavior (i.e. software factories, dumb uses of AI in agent pipelines for things like filtering emails, etc). The general issue with deskilling as well as loss of skill up pipeline is priming the software industry for an entire era of idiocracy level of incompetence.

AI agents aren't going anywhere, so it's worth determining the right solution to help make the most of our LLM shaped prison.

## 0rwx

From the mind behind the "No Boilerplate" series on Youtube comes [0rwx](0rwx.com) which serves as a new framework to help classify AI use within a project.

While the entire site is worth a read, it basically defines four levels of AI use from

- 0: AI does not directly read or modify your work. (Though you may use chatbots on the side for things)
- R: AI agent can read and provide feedback/critique/revision to you work
- W: AI Agent collarboration (they modify and work through what you do)
- X: Agent creates autonomously (e.g. Software factory, vibe coding, essay writing, art creation).

As some examples, my work which leverages a lot of AI typically falls into AI:W, this blog falls into AI:0, and my hobby projects primarily work with AI:R for the code review.

## How this fits my learning model

To prevent deskilling, I keep to the following rules.

Rule #1: AI:X is not allowed, _unless_ I accept that I simply do not care about the skill. (e.g. I'm just trying to solve a simple problem or trying to determine the feasibility)
Rule #2: AI:W is only allowed, when I know the shape of the code and can visualize exactly how I would write it.
Rule #3: If I cannot write the code, then I must make it AI:0/AI:R until I do. (I adhere to the "AI can be used like stack overflow/google/documentation" rule of thumb)

The key point is that learning is partially born through struggle, but part of that struggle is learning the questions to ask. There is absolutely nothing wrong with having extensive chat sessions with Gemini. In fact, I have found that it can be incredibly effective at working through problems one by one. The hardest part, though, is the sycophancy and urge to just take what it responds with at face value.

For juniors, I think that it's becoming a lot more important than ever, to give them AI free time and give them time to learn. Just because a junior can now produce as much (if not more) code than a senior engineer, it doesn't matter if they never build the skills.

There's a reason that juniors always started in the same places like, plumbing APIs, implementing CRUD services, writing  test code, implementing stored procedures, etc. They were all relatively boring, but important core skills that you need to understand. And you understand by doing.

## Examples from a real project I've Done

### Crossplatformitizing a Spring Boot App

Java is notably pretty cross platform by default, but when you work in an organization where their entire monolith's file management pipeline is built around windows directory paths and `\` in linux paths is **not** a directory separator, it was necessary to create a new proper path.

The simple thing is to basically make paths like `C:\my\path` instead look like `C:/my/path` oddly easy in linux, but due to the `toString()` usage strewn through dozens of modules in a way that would require a much more involved cleanup, we decided to be pragmatic and just ensure that the path separators are consistent between versions until we have completed our devops transformation (I joined in the "start-up" to "mature business" transition). With a large number of End to End automated tests (thanks clankers) we can engage in a more confident technical debt payoff. For now, we have to make smaller changes that don't break things.

Anyways, the work basically ended up looking like the following:

1. AI:0 Task - Making a drop in replacement for `java.file.nio.Path` that uses `/` as a separator for both input and output supports (and differentiates) Windows. This was critical to built myself as it's kinda the core bit.
2. AI:0 Task - Paths in this case, needed some constraints in the database. As I was a tad rusty on how these should be added in whatever the java stuff was, manually typing was good.
3. AI:R Task - Working on building a proper rg replacement that will match all `Path <variable> =` calls to become `VirtualPath` and introduce a ton of compiler errors.
4. AI:W Task - Fixing the copious number of compiler errors introduced above
5. AI:R Task - Reviewing the correctness of the above.

As per the rules, the critical bits are hand written, but the manual one by one compilation errors that were not easily regexed out was a perfectly boring use of AI to let solve things for me.

### Building an incremental Game

Incremental games are mostly about number goes up. It was my first godot project in a while, so the main goal here was remembering the way that the game engine worked for things.

The Work

1. AI:0 - Architecture, building out the base entities, and programming the basic game logic.
2. AI:R - Mostly reading and providing code reviews for the code and architecture.
3. AI:W/X - Configuring GUT unit tests. Oddly enough, as I was able to quickly validate most of my solutions as I was programming through a nice quick iteration, I felt rather confident that I could just (more or less) allow for the AI to write my test cases for me. The point of the tests cases **aren't** to define the spec, but rather to be a point in time confirmation that the code expectations haven't been violated*. Tests have always felt like a low value for learning and they often all work the same. You set up your test assumptions, execute a thing and then assert. Letting AI handle the heavy lifting of writing all the tests and allowing me to inspect them afterwards is a fantastic additional accelorator to the project.

The key point, use AI to remove issues an accelerate you.

*sidenote: I'm working on an option to allow for a formal proof tool like quint to validate the state transitions of each entity and all the existing functionality. Still in progress and the quint writing is AI:0 (i.e. hooman written)

### Learning

## A note for Seniors: We have to **slow the fuck down**

One side note that I feel isn't really considered as much is how much we have brought back shipping velocity as the new premium metric for measuring productivity. This runs counter to the needs of learning. There is a reason that most math classes don't point new students at [wolfram alpha](wolframalpha.com) before you have learned arithmetic and algebra. You start by _grinding_ and all students need to do the same.

We need to give our juniors the chances that we had prior to AI to let them string up APIs and database boilerplate. Allow them to just fuck around with the fundamental constructs of the languages that we use on a daily basis so that they can internalize the same kinds of understandings of what well structured programs look like; so that they can internalize useful programming patterns and paradigms; and just maybe so that they can learn what to ask their clankers for. There are plenty of things that clankers can do for them to help their learning, and it's critical that we not only allow, but encourage learners to fiddle with the internals.

Additionally, async code reviews on pull requests over email is a luxury for those that can understand the changes and understand the feedback. Juniors should exclusively do reviews in a meeting where they explain the changes. The whiteboard defense, as it were.

## A final note

Clankers have faaaar more uses than just code generation. I think we owe it to newcomers in the programming space to encourage them to do things the hard way. They can still use clanker tools to take care of tasks like reviewing and finding resources. It's actually optimal if they make heavy use of clankers to help cultivate a development environment ideal to them (such as helping them solve annoying nvim stuff, or learning the jj/git terminal commands, or building custom widgets/plugins for their IDE of choice) and answering questions for them.

What we cannot afford is to let the allure of speed cloud their judgement and allow novice programmers starting their journey to make the mistake of offloading their understanding to a clanker and accidentally turn themselves into a meet proxy.
