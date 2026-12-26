---
layout: work
type: work
title: "Machine Learning / AI Engineer Intern"
company: "Booz Allen Hamilton"
location: "Honolulu, HI"
startDate: "2026-10-26"
endDate: "2026-12-11"
dateRange: "October 2026 – December 2026"
published: true
labels:
  - Python
  - MCP
  - Agentic systems
summary: "Built a FastMCP server integrating local LLM tool calling with AFSIM for drone warfare simulations."
---
During my second internship with Booz Allen Hamilton, I was responsible for engineering an MCP library to allow a fully custom agent workflow to interact with an AFSIM wargaming simulation environment. The goal was to have the agent in charge and in command of an attacking team consisting of drones. To begin with, I familiarized myself with AFSIM's code and tools, and began outlining with the team the subagent stages we would use, with the motivation being to reduce hallucinations during the simulation and improve the agent's strategy. Our planned subagents included a planner agent, a selector agent, a describer, and an explainer agent. We also planned to make the simulation turn-based rather than let the simulation run continuously in real time, so that the agent's time spent reasoning would not affect its own performance.

Next, I set up an MCP library that could run locally on any laptop using FastMCP and verified that a local LLM running on the company's local hardware could reach out and call some placeholder MCP tools. Afterwards, I implemented MCP tools to allow the agent to perform basic actions in the AFSIM simulation, such as spawning groups of drones, sending drone groups to different locations, and advancing the simulation forward for a set amount of time while receiving initial and final world states. During my implementation, I had to create my own abstractions and libraries within Python to fill in for gaps AFSIM failed to provide, such as a class to synchronize individual drones to act together as a group and a class to abstract global coordinates into a grid-like mapping system to reduce agent hallucinations. I then tested agent performance in a wargaming scenario situated around Oahu, where I discovered that the model was able to achieve its goal, albeit in a random manner where it achieved its goal via luck and with a brute-force solution. However, when I compared the model's performance to what a single agent could achieve without any subagent stages, I discovered that the agent formed a much more realistic and efficient strategy that enabled it to reach its goal. We presented our findings to the company's internal stakeholders and suggested steps for improving the multi-agent system, such as adding classifier models and giving more context to each stage.

In the end, I engineered a custom MCP library in Python along with my own abstraction layer on top of AFSIM to enable any AI agent to control an attacking team in an AFSIM wargaming simulation. I proved how a single agent could understand the simulation scenario, formulate an intelligent plan, and execute its strategy by calling the proper MCP tools to achieve its goal. 

**Skills:** Python, MCP, Multi-Agent Harness, AFSIM, Modeling and Simulation