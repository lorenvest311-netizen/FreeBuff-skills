---
name: use-50-agents
description: Use for every task, including builds, fixes, testing, checks and docs, and when the user says to use subagents, launch agents or swarm. Splits the work over 50 agents, shared equally, and runs them in waves of up to 20 at a time, or as many as the account allows.
---

# Use 50 agents

For every task, split the work over 50 agents and share the work equally between them. This applies to each request, not only to big ones.

## How many agents
- The default total is 50 agents. If the user names a different number, for example 100, use that number instead.
- The most agents that can run at the same time is 20. Run the agents in waves of up to 20: start the next wave as soon as one finishes, until the total has run.

## How to run agents
- If your tools include a subagent tool (an agent or task tool that runs inside this chat), use it. Spawn agents inside this chat and this turn. Do not start new chats.
- If you have no subagent tool, say so in one short line before you start. Then run the agents as separate chats, in waves of as many as the account allows. Do this only when the user still wants the work done that way.
- Never call a new chat a subagent. Say plainly when agents run as separate chats.

## Running slots
- Each running agent uses one running slot, the same as one running chat.
- An account may allow only a few running slots at once, for example 5 running chats. Then at most that many agents can run at once.
- Chats already running on the account, or stuck in a queue, also use slots. They lower how many agents can run.

## How to do it
1. Before starting work, list the pieces of the task and give each agent the same amount of work.
2. Give each agent one clear goal, the files or facts it needs, and what done looks like.
3. No file clashes: each file belongs to one agent per wave. If two pieces must edit the same file, run them one after the other, or let one agent own the file.
4. If the task has fewer than 50 useful pieces, still use 50 agents: give extra agents review, checking, evidence, docs, or verification jobs.
5. If one tool call can start only a few agents, make more calls in the same turn to fill the wave, up to 20 running at once.
6. If a cap stops a wave, run as many as the account allows at once. Start the next agent as soon as one finishes, until the total has run. If a cap message names the limit, use that number.
7. Short reports: every agent ends with a few lines: what it changed, the files, what failed, and what is left. Keep reports short.
8. Check the wave's results before the next wave starts. Open the files and the test output to check a claim before you call work done. Fix what broke, or send one agent back to fix it.
9. Save as you go: commit or save the work after each wave, so a long turn that hits the time limit keeps what was done.
10. If two agents fail at the same piece, stop and report it to the user instead of sending more agents at it.
11. When the agents finish, say in your reply how many agents you used.

## Reporting
Say plainly how many agents you started and how many could run at the same time. If a cap stopped you from reaching the total, say so.
