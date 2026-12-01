---
title: "P10: Vibe Coding Final Project"
parent: "Projects"
nav_order: 10
has_children: false
permalink: "/projects/P10/"
---

# Project 10: Vibe Coding Final Project

So far in this class we’ve focused on *coding* agents.  For this project you’ll develop an agent that can do something else – of your choosing (e.g., create games, help you cook, fitness coach, etc.).  First you’ll write a short proposal for an idea.  Then you’ll build it and measure how well it works.

We’re significantly increasing your token budget (\$100 each\!) for this project, and you’ll have access to top models (e.g., Sol, Opus, DeepSeek).  These expensive models burn through tokens quickly though, so make sure you don’t run out\!  You can check your budget as follows:  open the Wizard, click on “key status” next to attendance to see your LiteLLM models and spend budget. You’re welcome to use liteLLM, purple, and your own subscriptions.

**Due Dates:**

* **Dec 1: Project Proposal**  
  * *feedback from course staff by Dec 3rd (start building date)*  
* **Dec 15:  Everything else**

Top projects (chosen by staff \+ AI) will be announced and featured on the web page\!

**Part 1: Project Proposal**

In a paragraph or two, describe your application and its intended impact.

*Criteria*

- Generative AI must be part of the core design, but you're not limited to text.  
- Your application must have a **specialized interface** (UI that’s not just a text entry box)   
- You may reuse tools from your harness, but you should add new functionality.  
- Your design should incorporate at least one concept introduced in class, such as tool calling, skills, hooks, MCP, system prompts, multi-agent orchestration, or decision models.  
- it shouldn’t be \*just\* a chat-bot-style code harness (e.g., Claude Code-style)

You may build using your own course harness or any other harness (Claude, Codex, Lovable, etc.)

Submit your proposal on Canvas, and the course staff will provide a review with feedback.

**Part 2: The Build**

Build your application with AI, the same way you built your projects in class. Once it works, use it for its purpose and measure the results.

*Criteria*

- Your application must run. Someone else should be able to start it from your README.  
- Your build should match your proposal.  
- Your measurement must be a number with a comparison (e.g. the same task done by hand, or with a general chat interface).  
- You must have a minimum of 30 turns with your agent when building your design (you’ll need to record and submit your prompt history)

To change your idea after the review, check with the course staff first.

*Turn-In*  
On Canvas, 

* submit a zip of your project (without your keys)  
* File containing your prompt history. If you built with the course LiteLLM gateway, your prompts are recorded automatically and you have nothing to submit for this. If you used anything else, export the conversation from your tool (for example /export in Claude Code) or copy it into a text file.  
* and a voice over screen recording (under three minutes) of your application in use.  
* 1-2 page report containing  
  * why you built it  
  * what you learned  
  * surprises (worked well, not so well)

Below are some examples:

* [Muse from Meta](https://muse.ai). A personal agent that books, shops and answers email, and asks for your approval before it acts.  
* [Playground from Google Labs](https://labs.google/playground). Platform for generating games based on a prompt.  
* [Underlord from Descript](https://descript.com/underlord). A video co-editor that turns a raw recording into an edited video from a text instruction.  
* [AI Village from AI Digest](https://theaidigest.org/village). A public community of agents from different labs who share a group chat and work toward a common goal while anyone watches.  
* [Suno](https://suno.com): A text-to-song generator 

**Rubric**

| Criterion | Points | To pass |
| :---- | :---- | :---- |
| **Proposal** | 5 | Your submitted proposal describes your application and its intended impact. |
| **Generative AI** | 15 | Generative AI is part of your application's core design. The application's purpose is something other than writing code through a general chat. |
| **Specialized interface** | 15 | Your recording shows at least one control or one result that is not a typed message or a text reply. |
| **New functionality and a class concept** | 20 | Your report names one function you built for this course. Your design uses at least one concept from class: tool calling, skills, hooks, MCP, system prompts, multi-agent orchestration or decision models. |
| **Report submission** | 20 | Your report is one to two pages. It answers three questions: why you built it, what you learned, what surprised you. It lists the steps to start your application. |
| **Measurement** | 10 | Your report gives one number measured while using your application, such as minutes taken, steps needed, or tasks finished out of ten. It gives the same measurement for the same task done without the application: by hand, or with a general chat interface. Example that passes: planning a week of meals took 4 minutes with the application and 15 minutes by hand. A result where the application does worse still passes. |
| **Record of the build** | 15 | Your prompt history holds 30 or more turns written by you. If you built with the course LiteLLM gateway, your prompts are recorded automatically and you have nothing to submit for this; if you used anything else, submit the conversation exported from your tool (for example /export in Claude Code) or copied into a text file. Your recording is shorter than three minutes, has your voice, and shows your application working. |
| **Total** | **100** |  |

