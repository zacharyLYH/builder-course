Thesis
Vibe coding has gone mainstream across white-collar teams, students, and productivity circles. At the same time, LLMs and their harnesses have become capable enough that building working software through conversation is no longer a gimmick - it works with a reasonable chance of success.

The core problem with vibe coding tools today is that they are optimised to deliver short- and medium-term results. A useful mental model for their incentive structure is a university coding project: you are incentivised to get something that kinda works out the door, not to build in the non-functional requirements that actually take a project from a school assignment to a long-term business.

Ask any non-technical person to talk to an AI and vibe code a rules-based, un-open-ended, and easily verifiable app, like a game, and the result will look pretty impressive. But look under the hood, and any experienced engineer can tell it will become unscalable in one way or another down the road. Whether it is scaling the number of features without breaking existing ones, or keeping costs under control, the cracks show up fast. And that is before you even consider adding more users and turning it into a modest business.

Why "Just Become a Real Engineer" Is the Wrong Answer
The usual response to this problem is: "You need to be a real software engineer."

I think that only applies to big enterprise products - systems with a large number of users, strict budget constraints, tight SLAs, compliance issues, real scalability bottlenecks, and other large-organisation needs.

The average Micro-SaaS project that vibe coding tooling already enables today does not have those constraints. Apps like:

Personal accounting software
An AI-enabled daily planner
A digital restaurant menu and order platform
You do not need a computer science degree and 10 years of experience to build and run these reliably. You need a different set of habits.

What We Will Solve (and What We Won't)
In this course, we are not going to teach coding. In fact, we take the stance of not teaching coding as a default. The whole point of vibe coding is to ideate at a product level without needing to reason about the code itself.

So how do we make sure the "unscalable" trap does not become a bottleneck in your app? Through three things:

Guardrails that keep the AI working within proven boundaries.
Basic engineering and software practices that prevent things from rotting over time.
High-level software verification so you know what you built actually works before you ship it.

Short of reading and grokking every line of code yourself (which is not the goal), instilling tried-and-true software development practices will meaningfully take a blindly vibe coded project and turn it into a structured, intentionally coded one.

What You'll Learn
1. Foundations & Architecture
3-tier architecture: Most Micro-SaaS software falls into this tried-and-true pattern.
Standardized web frameworks & tooling: Choosing the boring, standard stacks that LLMs are already heavily optimised for.
Version control: The basis for saving good work, so that completed and verified features do not turn into regressions in iterations a month from today.
Lingo: Knowing the right technical vocabulary so you can communicate clearly with the AI instead of guessing at descriptions.
Choosing a model and harness: Choosing a harness has repercussions on cost and capability. Defaulting to Claude / Codex is easy and inexpensive, but we can go cheaper and simultaneously own our AI stack.
2. Planning & Sketching
Low-fidelity wireframing: Rough sketching screens, layouts, and interactivity before touching an AI tool, so you are thinking through the product instead of letting the model improvise the structure.
Plan refining with AI: Use your AI of choice to refine your ideas. Let AI interview you, grill requirements, but make sensible default choices on its own too.
PRD writing: Turning those rough boxes and notes into clear requirements the AI can actually follow.
3. Steering the AI
LLM steering documentation: Writing and maintaining files like AGENTS.md and SKILLS.md to give your AI persistent rules and guardrails.
LLM context management: Knowing what to feed the model, when to reset, and how to keep the AI focused as the project grows.
4. UI/UX & Verification
UI/UX design: Structuring interfaces that are genuinely usable, not just AI-generated defaults.
Responsive design: Making sure your app holds up cleanly across desktop and mobile screens.
Visual UI debugging software: Inspecting and fixing layout or rendering issues without having to dive into CSS by hand.
Playwright and automated tests: Setting up repeatable checks to verify your app works end-to-end before you trust an AI's changes.
5. Shipping & Running It
Deployment: Taking your app from a local prototype to a live, accessible URL.
Cost control: Keeping LLM, hosting, and infrastructure bills predictable so a modest project stays viable.
CI: Keep deployments easy and repeatable.
6. Hands-On Practice
2x App Replications + Deployment: Replicating two complicated but genuinely useful apps from scratch, all the way through to live deployment.
Capstone Project: Building, verifying, and deploying your own intentionally coded Micro-SaaS.
