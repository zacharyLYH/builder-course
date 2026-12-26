# Browser-based 3-tier architecture
- Most apps you use in a browser follow this pattern:
    - Frontend, backend, database
- In this course we won't try to make you superheroes, but competent developers, so we will assume a simple 3-tier monolith for the rest of the course.

# Tech stack of choice
- Programming language: TypeScript
    - It is a widely used choice for web apps, and AI tools work well with it.
    - It includes checks that help catch common mistakes early.
- Frontend: React
    - The frontend is what you see when you access a website.
    - React is a library that helps us build interfaces out of reusable pieces. It lets you and your AI focus on what the user sees instead of hand-building every piece of the page.
        - Imagine building a car. If you had to build an engine from scratch, you would spend a lot of time on the engine instead of building the car!
- Backend: Hono
    - When you use your banking app, your screen shows you deducting money and the recipient's screen shows their balance increasing. That's the frontend. But something needs to actually subtract from your account and add to the recipient's. The frontend doesn't do this; the backend does. In other words, the backend is the "brains" of the operation.
        - In fact, if your banking app stopped giving you a nice frontend, you could in theory still instruct the backend to make transactions, because the backend has always been doing the heavy lifting!
    - Hono is a framework that helps us build the backend without writing all the plumbing from scratch.
- Database: SQLite
    - Your bank needs to store your amount somewhere. That is the database.
    - Sqlite is one such database that is known to be lightweight and easy to use.

# What is Git?
- Think Google Docs, but for saving and sharing project progress. It keeps a history of changes, so we can return to a working point if a later change causes trouble.
    - AI is very trained on using Git effectively

# OpenCode
- OpenCode is an AI coding tool, like Claude Code or Codex, with a different interface.
- OpenCode lets you connect to different AI models, including open-weight models.
- Our goal is to move you away from your comfort zone and give you experience using AI outside the beaten path!

# Prompting and context
- AI is trained on the data of the world. A good prompt redirects the AI closer to your preferences.
- Good thing is, prompting is not a hard skill! Simply tell it the best way you know how what your preferences are! Use our starter prompt!
- The only new concept here is: Compaction
    - Compaction summarises what has happened so far in the conversation. It helps the AI stay focused on the current task instead of carrying every detail from older tasks.

# Skills
- A skill file is just a prewritten prompt. We will use the word "skill" instead of "prewritten prompt".
- There are certain techniques to optimize writing skills, but we won't dive into that too much. 

# Local and production
- Local means the app is running on your own computer. Other people cannot use that copy just because it works for you.
- Production means the live version people can access. The live app has its own configuration, secrets, database, and logs to look after.
- The live app needs private settings, like a database connection or AI key. Add these through the hosting service, not in a public place.


```
To staff: Create a starter prompt that instructs the AI to stay high-level and concise, use E-prime, and keep the conversation at the product level unless the student asks for implementation detail.
```
