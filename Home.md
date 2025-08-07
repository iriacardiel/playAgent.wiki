# playAgent

Welcome to the playAgent wiki!

This repository is designed to develop an AI Agent, with short and long-term memory capabilities, tool usage, and a user-friendly interface. 

You can call it DORI!

This repository is an ongoing work in progress.

---

![alt text](https://github.com/iriacardiel/playAgent/blob/main/media/DORI_Home.png)

---

![alt text](https://github.com/iriacardiel/playAgent/blob/main/media/DORI_Chat.png)
---

# AI Agents vs. LLMs

AI agents differ from LLMs in their ability to have persistence and agency. 

## Persistence (Memory)

By managing the conversational context, the assistant maintains a contextual memory that allows forr:
- Coherent and fluid conversations.
- References to previous interactions.
- Generation of adaptive summaries based on the evolution of the conversation.

In the current version of the assistant, the LLM context is reduced to the conversational history, equivalent to a “short-term” memory that ends with the context window limit. 
In future iterations, work is being done on implementing a “long-term” memory to avoid this limitation and achieve complete persistence.

## Agency (Tools)

The assistant must have the agency to execute tools. This is possible thanks to the ability of LLMs to return structured outputs, containing the tool they wish to execute and with which arguments. This is then parsed to handle the execution and return the result back to the LLM.

The tools available to the assistant will be mentioned throughout the document, although for more details, please refer to the “Tools” appendix.

# What is an Assitant?

We refer to the end-to-end implementation of the Agent System (backend) integrated with a chat-type user interface (frontend) as an AI assistant.
500
<img src="https://raw.githubusercontent.com/iriacardiel/playAgent/main/media/Agent_Architecture.png" width="500">
750
<img src="https://raw.githubusercontent.com/iriacardiel/playAgent/main/media/Agent_Architecture.png" width="750">
1000
<img src="https://raw.githubusercontent.com/iriacardiel/playAgent/main/media/Agent_Architecture.png" width="1000">



The user interacts with the assistant through the solution's frontend, a chat interface that allows messages to be exchanged using natural language (both written text and voice).
The Agent System represents the backend of the solution, consisting of the LLM with access to tools and memory. Through the tools, the system acquires “agency” and the ability to connect to external services. Through memory, the system acquires persistence to be able to carry out a complete conversational experience. 

