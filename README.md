What is AutoGen?
AutoGen is a framework for building multi-agent AI systems where multiple AI agents collaborate to solve complex tasks.

This Project Trip Planner has 4 Agents:
Planner_Agent
local_Agent
Language_Agent
Travel_summary_agent

Each agent has a specific role:

Planner: Creates the initial travel plan
Local Expert: Suggests authentic local activities
Language Expert: Provides language/communication tips
Summarizer: Integrates all suggestions into final plan

Model: gemma3:latest 
all agents use the same local LLM
