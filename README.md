# Campfire AI Tools Case Study

At Campfire, a Y Combinator company, I worked as a senior engineer on AI-powered party games.

This case study focuses on the systems I worked on: ChatGPT-powered character interactions, Unity/Photon multiplayer systems, and internal tools that helped designers create and update game content without needing an engineer for every change.

**Role:** Senior Engineer  
**Focus:** AI gameplay systems, Unity multiplayer, designer tools, rapid prototyping  
**Company:** Campfire, Y Combinator  
**Steam Page:** https://store.steampowered.com/app/2976140/Campfire_Cozy_Friends/

---

## What I worked on

Campfire was building AI-powered social games, which meant the main challenge was not just connecting to an LLM. The real challenge was turning unpredictable AI behavior into something that felt playful, structured, and usable inside an actual game.

My work included:

- ChatGPT-powered character interactions
- Unity and Photon multiplayer systems
- A node-based quest system
- Internal tools for editing quests and game content
- Designer-facing workflows that reduced how often engineers were needed for content changes
- Rapid prototypes that helped the team figure out what AI-driven gameplay could feel like

---

## Product problem

AI is exciting, but by itself it can be too open-ended for a game.

A game still needs structure:

- What is the player trying to do?
- What does the character know?
- What state is the quest in?
- What should the AI be allowed to respond to?
- How does the designer control the experience?
- How do you keep the game from becoming a black box?

The interesting part of this work was making AI feel usable by designers and legible to players.

---

## Designer tools

One of the most important parts of my work was building tools that let designers create and change content without needing an engineer for every update.

The goal was to let designers work closer to the actual game experience.

Instead of hardcoding every quest or interaction, the system gave designers a way to define content, structure, and flow in a more visual and editable way.

That meant the team could move faster:

- Designers could test ideas sooner
- Engineers were less blocked by small content changes
- AI interactions could be shaped into actual game moments
- Rough ideas could become playable prototypes faster

---

## System overview

```mermaid
flowchart LR
  A[Designer-authored quest content] --> B[Node-based quest system]
  B --> C[Game state and multiplayer runtime]
  C --> D[AI character interaction]
  D --> E[Player-facing game moment]
  C --> F[Unity / Photon multiplayer systems]
```

---

## Why this work mattered

The hard part of AI product work is usually not the demo. It is making the system useful enough that real people can build with it.

This project was a good example of that.

The AI characters were only one part of the problem. The bigger product challenge was creating the structure around them: tools, workflows, state, multiplayer logic, and enough control that designers could make something intentional instead of just hoping the model did something interesting.

That is the kind of AI work I like most: not AI as a novelty, but AI as part of a real product system.

---

## My role

I worked across engineering, product, and design.

That included:

- Implementing gameplay and tool systems in Unity
- Building multiplayer systems with Photon
- Integrating ChatGPT-powered interactions
- Developing authoring workflows for designers
- Prototyping quickly as the product direction evolved
- Helping turn early AI gameplay ideas into working systems

---

## Tech

- Unity
- C#
- Photon
- ChatGPT API
- Multiplayer systems
- Internal tools
- Designer-facing workflows

---

## What I learned

This work shaped a lot of how I think about AI products.

The best AI tools do not just add a model to a workflow. They help people do something they already care about faster, better, or with more creative range.

For Campfire, that meant giving designers more control over AI-driven game content, while still keeping the experience structured enough to feel like a game.

---

## Notes

This is a public case study for work I did at Campfire. The full production codebase and internal product details are private. This repo only describes the high-level systems, product problems, and areas I contributed to.
