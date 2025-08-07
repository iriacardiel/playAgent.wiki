# AI Agents & LLMs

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

# General Architecture

We refer to the **end-to-end** implementation of the **Agent System** (backend) integrated with a **chat-type user interface** (frontend) as an **AI assistant**.

<p align="center">
  <img src="https://raw.githubusercontent.com/iriacardiel/playAgent/main/media/Agent_Architecture_logos.png" width="500">
</p>

The **user** interacts with the assistant through the solution's **frontend**, a chat interface that allows messages to be exchanged using **natural language** (both written text or speech).

The Agent System represents the **backend** of the solution, consisting of the **LLM with access to tools and memory**. Through the tools, the system acquires _agency_ and the ability to connect to **external services**. Through memory, the system acquires _persistence _ to be able to carry out a complete conversational experience. 

The frameworks and libraries required to build the Agent will be detailed in the following sections, where we will go deeper into the backend and frontend architectures.

# Backend

The following describes the main modules that characterize the assistant's backend and the architecture chosen for its implementation. 

## Large Language Model – LLM

The **core of the Agent is an LLM**, which receives both the conversational context and the system instructions (System Prompt) to generate its responses.

The Agent might use a **open-source LLMs** with local inference with Ollama, eliminating dependence on cloud solutions.
Additionally, it is possible to use other **propietary models** via API, by configuring the corresponding API Keys (like OpenAI).

The selected model should offer capabilities such as:

- **Tool calling**: allows the model to invoke tools in a controlled - Instruct mode: the model has been fine-tuned to reliably follow explicit instructions. This makes it particularly suitable for tasks where the model is expected to act as a helpful and obedient assistant, beyond simply continuing text in a free-form manner.
- **Local deployment** via the Ollama server (self-hosted): allows the model to be run on your own servers, ensuring total control over the data and the execution environment.

_**Recomendations**:  Mistral-Small-3.2-24B-Instruct-2506 (Mistral AI) / gpt-oss:20b_ (Open AI open-source model compatible with Ollama (released 06/08/2025)

To facilitate interaction with the LLM, the **LangChain** library has been used, which provides a modular and scalable architecture. This allows for the **standardization of message typing**, the **construction of the System Prompt**, and **integration with the Ollama server**, facilitating the future incorporation of other models or services.

## Tools

The LLM is capable of **invoking tools** to generate more **accurate and relevant responses** based on user requests. These tools can include **custom functions, external services, or any component that extends the model's capabilities** beyond pure text generation.

During system initialization, the **available tools are explicitly linked to the LLM**. At a high level, the LangChain library allows these tools to be registered as a list of functions. To do this, simply define each function by specifying the **explicit typing of its arguments and outputs and a descriptive documentation string** (docstring). 

With this information, LangChain automatically builds a **metadata dictionary** for each tool, describing its interface and functionality.

<p align="center">
  <img src="https://raw.githubusercontent.com/iriacardiel/playAgent/main/media/Agent_Tool_Definition.png" width="500">
</p>

With this information, LangChain automatically builds a **metadata dictionary** for each tool, describing its interface and functionality.

<p align="center">
  <img src="https://raw.githubusercontent.com/iriacardiel/playAgent/main/media/Agent_Tool_Dictionary.png" width="500">
</p>


The details of the available tools will be **dynamically inserted into the System Prompt** received by the LLM, providing it with all the information necessary to invoke them correctly. When the LLM decides to use a tool, it generates a special message with empty content, but with structured metadata indicating the tool to be used and with what arguments.

<p align="center">
  <img src="https://raw.githubusercontent.com/iriacardiel/playAgent/main/media/Agent_Tool_Insertion.png" width="500">
</p>

The agent system is responsible for:

1. **Detecting tool calls** in LLM messages.
2. **Executing the corresponding tool**.
3. **Returning the result of the execution** to the model in the form of a new message.

Once the LLM receives the result, it uses it to generate a new inference. 

## Memory

In the simplest case, the Agent must operate with **short-term memory**, based on the context of the conversation. 

For each inference, the message history is provided to the LLM with:

- System instructions (_System Messages_)
- User interventions (_User Messages_)
- Responses generated by the model (_AI Messages_)
- Outputs from external tools invoked during the interaction (_Tool Messages_)

<p align="center">
  <img src="https://raw.githubusercontent.com/iriacardiel/playAgent/main/media/Agent_SysPrompt_example.png" width="500">
</p>

In this version, memory is limited by the model's context window. Exceeding this limit leads to higher GPU memory consumption and increased inference latency. 

Currently, no long-term memory has been incorporated to allow the conversation duration to be scaled infinitely. However, there are plans to include persistent memory mechanisms with the aim of providing the system with continuous learning capabilities and retention of relevant knowledge over time.

It should be noted that, although the system does not automatically remember past conversations, it is possible to retrieve previous threads that have been left unfinished. This allows the user to resume a previous conversation, although each thread is still limited by the model's context window.

**Agent Memory Notes**

This section contains notes and resources related to the agent's memory system, including its architecture, design, and implementation details.

- [Agent Memory.pdf](<https://github.com/iriacardiel/playAgent/blob/main/media/Agent Memory.pdf>)
- [Agent Memory.pptx](<https://github.com/iriacardiel/playAgent/blob/main/media/Agent Memory.pptx>)
- [DrawIO](https://app.diagrams.net/#G1Th2fe_mDnsKn49gxp0HKeYTBQrXzjUQT#%7B%22pageId%22%3A%2250LRqIvkJEDwD7JDsqcG%22%7D)

## Implementing the Agent with LangGraph

The **LangGraph framework** facilitates the **integration of LLMs, tools, and memory**, as well as information flows.

<p align="center">
  <img src="https://raw.githubusercontent.com/iriacardiel/playAgent/main/media/langgraph-logo.png" width="200">
</p>

The agent is constructed as a graph, with nodes through which the information contained in a state flows. The graph is invoked with each new message from the user and returns new messages generated by the LLM.

<p align="center">
  <img src="https://raw.githubusercontent.com/iriacardiel/playAgent/main/media/Agent_Graph_Schema.png" width="750">
</p>

The graph begins at the **START Node**, where all new messages from the user (or other agents) enter. The first node is the **LLM Node**, where inference is performed with the LLM. If tool calls are required, they are routed to the **Tool Node** where they will be executed and their results returned to the **LLM Node**. When there are no more tool calls to execute, the graph exits through the **END Node**, which returns the messages to the front end. At all times, the nodes have access to the **Agent State**, with the necessary variables (for example: the list of messages).

### Agent State

One of LangGraph's key features is state management, which persists throughout the conversation. State is essential for storing variables needed to build short-term memory, retrieve tool results, control flow, and more. Its content is configurable, although it must include the message list as a base. The graph nodes have access to this state at all times. 

Each time the graph is invoked, new messages update the state, serving as the agent's short-term memory.

### Nodes

The graph consists of two nodes: an assistant node (LLM_node) and a tool node (tool_node).

- **LLM Node**: performs the inference on the LLM using the System Prompt. The System Prompt is dynamically constructed using the list of messages from the Agent State. The LLM's response is injected into the Agent State as a new AI Message. 

If a tool call is required, it is routed to the tool_node; otherwise, the response is returned directly to the front end.

<p align="center">
  <img src="https://raw.githubusercontent.com/iriacardiel/playAgent/main/media/Agent_LLM_Node_schema.png" width="750">
</p>

- **Tool Node**: manages the execution of tools, identifying the tool required by the LLM in the last AI Message. Both their name and their arguments are extracted from it. The execution of the tool results in a new Tool Message that is injected into the Agent State.

<p align="center">
  <img src="https://raw.githubusercontent.com/iriacardiel/playAgent/main/media/Agent_Tool_Node_schema.png" width="750">
</p>

# Frontend

**LangGraph [Agent Chat UI](https://github.com/langchain-ai/agent-chat-ui.git)**, an application based on **React and Next.js** designed specifically to integrate with LangGraph servers, was used to develop the application's frontend.

The integration with LangGraph is achieved through:

- **LangGraph SDK** facilitates communication through the API.
- **LangGraph Next.js API Passthrough** acts as a proxy for requests.
- **LangChain Core**, used for message handling and management.

This application offers a chat interface compatible with any LangGraph server that maintains a `messages` key in its state. It is a pre-built solution for creating chat interfaces with LangGraph agents, rather than a custom implementation from scratch.

<p align="center">
  <img src="https://raw.githubusercontent.com/iriacardiel/playAgent/main/media/DORI_Home.png" width="750">
</p>

---

<p align="center">
  <img src="https://raw.githubusercontent.com/iriacardiel/playAgent/main/media/DORI_Chat.png" width="750">
</p>

