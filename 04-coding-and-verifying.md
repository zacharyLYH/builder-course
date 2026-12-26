So you have a PRD in place. Now it's time to use AI to make magic!

As you develop your app, the frontend and backend usually run on your own machine. Your database may run locally too, often in Docker. Nobody else can use that copy just because it works for you - but that's totally fine. When we deploy to production, the app gets a public address that other people can use.

Before starting the first task, have the AI prepare the project and confirm the example app starts. Keep a short setup note so students can get back to a working state later.

# At a high level
1. Ask AI to break the PRD into smaller tasks. Each task should be the smallest useful piece we can verify end-to-end.
2. Ask AI to tell you what it's task goal is, then start coding a task.
3. Ask AI to run the relevant checks and produce visually verifiable results.
4. Vocalize bugs and inconsistencies to AI, update your PRD, then ask AI to repeat step (2).
5. When you think the AI has done a good job, ask it to show what checks passed and what changed. Review the result, save your progress in Git, and move on to the next task.
6. Compact your AI's context

# Ask AI to break the PRD into smaller tasks.
Copy the skill

# Start!
Get AI to tell you what amount of work it plans to do. 

> In other words, when it is done, what do you expected to see?

If we've done a good job of creating a good PRD, we can assume that we have given the AI enough context to know what we want and know that we want tests! So, now you have free time. Just keep waiting! 

# What kind of checks are running?
First of all, why bother asking AI to test? Well, its because we're lazy to test ourselves! 

> Imagine if we had to test every single thing AI did and then explain the errors to it; we'll spend a lot of time testing and explaining and defeat the purpose of AI improving our speed. 

So, AI will do the work and run checks when it's done, then fix what it finds. But 9/10 times you will still find an issue. Sometimes it's the AI's fault; most of the time, it's a weakness in our specification.

In this course, we ask AI to write
- Integration tests (tests complex integration points but within boundaries)
- End to end tests (tests across boundaries, frontend and backend)
- Screenshot tests (tests that capture screenshots so we can spot visual changes after AI makes a change)

Also ask the AI to check that the app can be built for deployment. A local preview working does not prove the live version will work.

# What to do with bugs you find?
1. If it is a lack of specification in your PRD, update your PRD.
2. Explain with text and/or screenshots what you found to be wrong.

# Done
Is the app in the state the AI promised? If yes, ask AI to save your progress in Git. Then ask it to start the next task, but don't forget to compact your context first!

```
To staff: Write a skill to help break large tasks into the smallest useful verifiable loops. Write another skill for the implement-and-test loop. Include a final check that a production build succeeds before deployment.
```
