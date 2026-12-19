# Class 3 Notes — Introduction to n8n and AI Agents

## Session overview

The class introduced **n8n** as a visual workflow-automation platform and discussed where AI agents fit into automated workflows. The notes below explain the concepts covered at an introductory level; no specific workflow export or agent configuration was provided for this class.

## Workflow automation

A workflow connects steps that move data or perform actions. In a visual automation tool such as n8n, each step is represented by a **node** and connections show how data moves between nodes.

Common building blocks include:

- **Trigger:** starts a workflow, for example when an event occurs or a schedule is reached.
- **Action:** performs a step such as sending a message or updating a record.
- **Connection:** passes data from one step to another.
- **Credentials:** allow a workflow to access an external service. These should be stored securely, never pasted into public notes.

A conventional workflow follows the steps and conditions that its author configured. It is useful when the process is known in advance and should behave consistently.

## AI agents

An AI agent is a system that uses a model to interpret a goal and may select from a set of available tools to make progress. A simplified cycle is:

```text
Goal and context
      ↓
Model decides whether a tool is needed
      ↓
Tool runs and returns a result
      ↓
Model uses the result to choose the next step or respond
```

In an n8n workflow, an agent can be connected to a language model and permitted tools. The model may choose which available tool to call based on the task. This differs from a fixed workflow where each action and branch is explicitly set by the workflow author.

Agents can handle tasks where the next step depends on the input, but their behavior can vary. Limit tools to what the task requires, test with safe examples, review important outputs, and require human approval before consequential actions such as sending external messages or changing records.

## Automation and agents together

A practical design can use a predictable workflow for known steps and an agent for a bounded decision, such as classifying a request or drafting a response. Keep sensitive or high-impact steps under explicit rules and review.

## Key takeaways

- A workflow is a connected set of automated steps.
- A trigger starts a workflow; action nodes do work; connections pass data.
- An AI agent may choose among permitted tools using model-generated decisions.
- Use an agent only where flexible decisions help, and test its behavior before relying on it.
