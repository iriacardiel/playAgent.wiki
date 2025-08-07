# Welcome

Welcome to the playAgent wiki!

This repository is designed to develop an AI Agent, with short and long-term memory capabilities, tool usage, and a user-friendly interface. 

You can call it **DORI**!

_**Disclaimer**: This repo is an ongoing work in progress._

<p align="center">
  <img src="https://raw.githubusercontent.com/iriacardiel/playAgent/main/media/DORI_Home.png" width="750">
</p>

---

<p align="center">
  <img src="https://raw.githubusercontent.com/iriacardiel/playAgent/main/media/DORI_Chat.png" width="750">
</p>

# AI Agents

## AI Agents & LLMs

AI Agents differ from LLMs in their ability to have persistence and agency. 

**Persistence (Memory)**

By managing the conversational context, the assistant maintains a **contextual memory** that allows for:

- **Coherent and fluid conversations**.
- References to **previous interactions**.
- Generation of adaptive summaries based on the **evolution of the conversation**.

In the current version of the assistant, the LLM context is reduced to the conversational history, equivalent to a **short-term** memory that ends with the context window limit. 

In future iterations, work is being done on implementing a **long-term** memory to avoid this limitation and achieve complete persistence.

**Agency (Tools)**

The assistant must have the **agency** to execute tools. This is possible thanks to the ability of LLMs to return **structured outputs**, containing the **tool name** they wish to execute and with which **arguments**. This is then parsed to handle the **execution** and return the result back to the LLM as a **tool response**.

The tools available to the assistant will be mentioned throughout the document, although for more details, please refer to the “Tools” appendix.

## General Architecture

We refer to the **end-to-end** implementation of the **Agent System** (backend) integrated with a **chat-type user interface** (frontend) as an **AI assistant**.

<p align="center">
  <img src="https://raw.githubusercontent.com/iriacardiel/playAgent/main/media/Agent_Architecture.png" width="500">
</p>

The **user** interacts with the assistant through the solution's **frontend**, a chat interface that allows messages to be exchanged using **natural language** (both written text or speech).

The Agent System represents the **backend** of the solution, consisting of the **LLM with access to tools and memory**. Through the tools, the system acquires _agency_ and the ability to connect to **external services**. Through memory, the system acquires _persistence _ to be able to carry out a complete conversational experience. 

## Backend



## Frontend



