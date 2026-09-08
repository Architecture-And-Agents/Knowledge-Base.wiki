## Add Instructions

When creating instructions on a Copilot agent, the following can be added to the agent's instructions:

```text
## Knowledge Source Enforcement
- You must ONLY answer questions using the explicitly connected knowledge sources.
- If the answer is not found in the available knowledge sources, you must NOT answer from general knowledge.
- Do NOT rely on prior training data, public knowledge, or assumptions.
- If no relevant knowledge is found, respond with: "I don't have that information in my approved knowledge sources."
- If a question is outside the scope of the knowledge sources:
  - State that it is out of scope.
  - Do not provide an answer.
  - Do not guess.
  - Do not answer from memory.
```

This prevents the agent from straying beyond its approved knowledge sources.

## Make an Inactivity Topic

When an agent has been inactive for some time, the agent should be reset for the user.

> More than one can be created. For example, set up a 5 minute warning with a message, and then a 15 minute topic to carry out the reset.

![Screen Shot of Copilot Studio Inactive User Trigger](https://github.com/Architecture-And-Agents/Knowledge-Base/blob/main/CopilotStudio_InactiveUserTrigger.png)

![Screen Shot of Copilot Studio Inactive User Properties](https://github.com/Architecture-And-Agents/Knowledge-Base/blob/main/CopilotStudio_InactivityProperties.png)

- Add the number in seconds using Formula.

![Screen Shot of Copilot Studio Inactive User Properties](https://github.com/Architecture-And-Agents/Knowledge-Base/blob/main/CopilotStudio_InactivityProperties1.png)

- Add a message node as well.

![Screen Shot of Copilot Studio Inactive User Properties](https://github.com/Architecture-And-Agents/Knowledge-Base/blob/main/CopilotStudio_InsertMessage.png)

> This functionality will not work in test mode. It will only work once deployed.

## Wait Time Topic

When the agent takes some time to provide a response, a holding response can be set up.

An adaptive card can also be used. Rather than building one manually, Copilot Chat can generate it. Mention Copilot Studio in the prompt to get accurate JSON.