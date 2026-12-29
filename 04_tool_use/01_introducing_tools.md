# Introducing tool use

This lesson is concepts only, so there is no code to run.

Course video: https://www.youtube.com/watch?v=vRJwiUTwgNo

**The key idea:** by itself, Claude only knows what it learned in training. Tools let it ask your code for anything else, such as today's weather or a record in your database.

## The problem

Ask Claude "What's the weather in San Francisco, California?" without tools, and the best it can do is say that it has no access to current weather.

## How it works

**Claude never runs the tool itself.** It asks, your code does the work, and you send back the result.

```mermaid
sequenceDiagram
    participant You as Your code
    participant Claude
    participant API as Weather API
    You->>Claude: 1. Question + the tools it can use
    Claude->>You: 2. Please get the weather for San Francisco
    You->>API: 3. Look up the weather
    API->>You: Current conditions
    You->>Claude: 4. Here is the result
    Claude->>You: Final answer
```

1. **Initial request.** You send the question, along with a description of the tools Claude can ask for.
2. **Tool request.** Claude decides it needs more information and says exactly what: here, the weather for one city.
3. **Data retrieval.** Your code calls the weather API.
4. **Final response.** You send the data back, and Claude answers the original question with it.

So one question from a user can take two requests to Claude: one that ends with Claude asking for a tool, and one that ends with the answer.

## What tools are good for

- **Current information:** weather, stock prices, news
- **Your own systems:** databases, internal services, other APIs
- **Structured requests:** Claude tells you which tool it wants and with what inputs, in a form your code can read

Because your code sits in the middle, you decide what Claude can reach, and you can check a request before you act on it.

## How this connects to the rest of the course

- **From section 1:** Claude doesn't remember earlier requests, so step 4 has to include the whole conversation, just like in [02_multi_turn_conversations.ipynb](../01_api_basics/02_multi_turn_conversations.ipynb).
- **Towards agents:** an agent is, at its core, this same exchange in a loop. Claude asks for a tool, sees the result, decides what to do next, and repeats until the task is done.
