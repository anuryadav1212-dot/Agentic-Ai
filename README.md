# SkillForge
### What are we building?
A coding agent is a program where a large language model reads a code project, edits files, runs tests, reads errors and tries again.
```
🤖 Coding agent  ->  🐞 runs bug-fixing tasks  ->  📜 every step is saved (trace)
      ^                                                      |
      |                                                      v
✨ better instructions  <-  🧪 test each change  <-  🔍 find why runs failed
```
##### Why optimize?
The same model can do much better or worse depending on its instructions, tools and the control loop. Changing them is far cheaper than training a model.

### The Fundamental Question
Did the agent really get better or did it just get lucky?

### The Plan 
| Phase | When | You will | You finish with | 
| --- | ---- | ---- | ----- |
| Evaluate | Weeks 1 to 2 | Learn LLMs and APIs, build a coding agent | An agent that fixes small bugs and saves traces |
|Evaluate| Next 2 weeks | Build tasks, measure a baseline, study failures | Pass rate, cost, steps and a list of failure types |
| Optimize | Last 2 weeks | Change instructions, test each change | A report saying what improved and what did not |

The resources for all weeks would be structured on the [notion](https://app.notion.com/p/SkillForge-Mentee-Guide-42831d02548f81bf9fdeeb753e1b9b5f) page.

### Before you start
#### Get a gemini api key
- Go to https://aistudio.google.com/docs/api-key
- Click on create or view a Gemini API key
- On top right corner, click create API key.
- Give your project any name(create a project if you don't have one) eg: WiDS and optionally name your api key
- Copy the api key.
- Set the api key environment variable as per the steps on https://aistudio.google.com/docs/api-key (go down to setting up your environment) according to your OS.
