# Planning
- You hired the most genius human programmer alive to build an app for you. But you don't tell them what you want to build and expect them to guess what you want. Well, intuitively we understand this doesn't work!
- AI is good, but it cannot read minds.
- Whether pre AI and post AI, you need impeccable understanding of what you want to build. 
- AI has a handicap. It doesn't have the cultural context and tacit understanding we will have between humans. So, to an extent, you even have to state the obvious to your Ai (which might not obvious to the AI at all)!
    - Example, Delete buttons are red, usually. AI might not guess that!

# 3 prerequisites
We need to give AI information about what we want it to build in as much detail as possible.
1. Articulate your product. 
    - Ask AI to interview you.
    - Ask AI to do research into what competitors are doing.
    - You have to understand the *purpose* of your product so well you can explain it to five different people without a script.
2. Wireframe
    - [Whimsical](https://whimsical.com/wireframes)
    - The goal is translate visual images in your brain into concrete data.
3. Write a Product Requirements Document (PRD)
    - This is a regular document that acts as the culmination of your vision and goal. 
    - Write a draft by hand. 
    - Ask AI to grill your PRD for gaps and holes in your idea then address each hole yourself. Do not allow AI to write your PRD for you.
    - Include what is out of scope, the main user flows, empty and error states, and what counts as done. This gives the AI fewer chances to guess.

# UI-UX principles
Good design helps people understand what they can do, do it easily, and recover when something goes wrong. Use these principles while sketching and reviewing each screen:

1. **Consistency**: Keep a similar theme and style throughout 
2. **Familiarity**: Use patterns people already understand.
3. **Good defaults**: Make the common next step obvious and easy. Do not make people fill in information the app already knows.
4. **Progressive disclosure**: Show the essentials first. Put less common options where people can find them without crowding the main screen.
5. **Error prevention and recovery**: Prevent easy mistakes where possible. Explain errors in plain language and give people a clear way to fix them.
6. **Responsive design**: Make the layout work on small and large screens. Check the actual flows on both, not just whether the page shrinks.
7. **Reduce noise**: Remove decoration and information that do not help people complete their task.
8. **Show system status**: Make loading, empty, saved, and offline states clear, not just the ideal fully loaded screen.

For every important flow, sketch the first-use, normal, empty, loading, success, and error states. Decide what information the app collects and what needs to persist between visits.

Thankfully, the internet has kind people that have created some nice looking React compatible components for free use already. All we have to do is copy them! Here are a few:
- https://ui.shadcn.com/docs/components
- https://magicui.design/docs/components
- https://www.mellowui.com/components
- https://reactbits.dev/get-started/index

Suggestion is to use as many precreated ones. Just find the one you like, copy the link, and paste into your PRD or AI session.

```
To staff: Familiarize yourself with Whimsical. Prepare a PRD template that guides students toward building the tic-tac-toe game and hosting it. Include user flows, acceptance criteria, empty and error states, and a clear out-of-scope section.
```
