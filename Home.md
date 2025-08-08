Welcome to the playAgent wiki!

# AI Agents & LLMs

AI Agents differ from standard LLMs in two key aspects: **persistence** and **agency**.

## Persistence (Memory)

By managing conversational context, an AI Agent can maintain **contextual memory**, enabling:

- **Coherent, fluid conversations**.
- References to **past interactions**.
- Adaptive summaries based on the **conversation’s progression**.

In the current implementation, the LLM’s context is limited to the **conversation history** — equivalent to short-term memory, bounded by the context window. Once this limit is reached, earlier context is lost.

Future versions will incorporate **long-term memory** to overcome this limitation, enabling the agent to retain knowledge across sessions and achieve full persistence.

## Agency (Tools)

An AI Agent must be able to **take action** by invoking tools.  
This is made possible through the LLM’s ability to produce **structured outputs** containing:

- The **tool name** to be executed.
- The **arguments** required.

The system parses this output, executes the tool, and sends the **tool’s result** back to the LLM as a structured **tool response**.

# General Architecture

> We define an **AI Assistant** as the end-to-end solution comprising the **Agent System** (backend) integrated with a **chat-style user interface** (frontend).

<p align="center">
  <img src="https://raw.githubusercontent.com/iriacardiel/playAgent/main/media/Agent_Architecture_logos.png" width="500">
</p>

**Interaction Flow**:

1. The **user** communicates via the **frontend** (chat interface — text or speech).
2. The **Agent System** (backend) processes input using:
   - **LLM + Tools** → provides agency.
   - **Memory** → provides persistence.
3. Tools enable integration with **external services**.
4. Memory ensures continuity in the conversation.

The following sections detail the backend and frontend architectures, along with the frameworks and libraries used.

# Backend

The backend contains the main modules that define the agent’s capabilities.

## Large Language Model (LLM)

The **LLM** is the agent’s core. It receives:

- **System instructions** (System Prompt)
- **Conversation context**

It then produces a response.

**Deployment options:**
- **Open-source LLMs** with **local inference** via [Ollama](https://ollama.com/) for full control over data and environment.
- **Proprietary models** via API (requires API keys).

**Key capabilities:**
- **Tool calling** – controlled invocation of tools.
- **Instruct mode** – fine-tuned to follow explicit instructions.
- **Local hosting** – self-hosted via Ollama server.

> **Recommendations:**  
> - `Mistral-Small-3.2-24B-Instruct-2506` (Mistral AI)  
> - `gpt-oss:20b` (OpenAI-compatible, open source, released 06/08/2025)

**Integration:**  
Implemented with **LangChain**, enabling:
- Standardized message handling
- System Prompt construction
- Ollama integration
- Easy extension to other models/services

<p align="center">
  <img src="https://raw.githubusercontent.com/iriacardiel/playAgent/main/media/backend_llm_logos.png" width="750">
</p>


## Tools

Tools extend the LLM’s capabilities beyond text generation. Examples include:

- Custom functions
- External API calls
- Data processing utilities

**Registration process (LangChain):**
1. Define the function.
2. Specify argument/output types and docstring.

<p align="center">
  <img src="https://raw.githubusercontent.com/iriacardiel/playAgent/main/media/Agent_Tool_Definition.png" width="500">
</p>

3. LangChain builds a **metadata dictionary** describing the tool.

<p align="center">
  <img src="https://raw.githubusercontent.com/iriacardiel/playAgent/main/media/Agent_Tool_Dictionary.png" width="500">
</p>

4. This metadata is **injected into the System Prompt** so the LLM can call it correctly.

<p align="center">
  <img src="https://raw.githubusercontent.com/iriacardiel/playAgent/main/media/Agent_Tool_Insertion.png" width="500">
</p>


**Execution cycle:**
1. LLM outputs a tool call (name + arguments).
2. The system detects the call and executes the tool.
3. The result is sent back to the LLM.
4. The LLM continues the conversation using the tool’s output.

## Memory

The simplest form of memory is **short-term**, based solely on the conversation context.  
Each inference includes:

- **System Messages** – instructions
- **User Messages** – inputs
- **AI Messages** – model outputs
- **Tool Messages** – tool execution results

<p align="center">
  <img src="https://raw.githubusercontent.com/iriacardiel/playAgent/main/media/Agent_SysPrompt_example.png" width="500">
</p>

**Limitations:**
- Bounded by the LLM’s context window.
- Larger context → higher GPU use + slower inference.

**Planned upgrades:**
- **Long-term memory** for persistent knowledge retention.
- Retrieval of unfinished threads for session continuity.

**Resources:**
- [Agent Memory.pdf](https://github.com/iriacardiel/playAgent/blob/main/media/Agent%20Memory.pdf)  
- [Agent Memory.pptx](https://github.com/iriacardiel/playAgent/blob/main/media/Agent%20Memory.pptx)  
- [Draw.io Diagram](https://app.diagrams.net/#G1Th2fe_mDnsKn49gxp0HKeYTBQrXzjUQT#%7B%22pageId%22%3A%2250LRqIvkJEDwD7JDsqcG%22%7D)

## Implementation with LangGraph

<p align="center">
  <img src="https://raw.githubusercontent.com/iriacardiel/playAgent/main/media/langgraph-logo.png" width="200">
</p>

[LangGraph](https://github.com/langchain-ai/langgraph) integrates **LLMs, tools, and memory** into a graph-based workflow.

**Flow:**
1. **START Node** – receives new messages.
2. **LLM Node** – generates a response or requests a tool.
3. **Tool Node** – executes tools and returns results to LLM.
4. **END Node** – sends the final message to the frontend.

<p align="center">
  <img src="https://raw.githubusercontent.com/iriacardiel/playAgent/main/media/Agent_Graph_Schema.png" width="750">
</p>

- **LLM Node**: performs the inference on the LLM using the System Prompt. The System Prompt is dynamically constructed using the list of messages from the Agent State. The LLM's response is injected into the Agent State as a new AI Message. 

<p align="center">
  <img src="https://raw.githubusercontent.com/iriacardiel/playAgent/main/media/Agent_LLM_Node_schema.png" width="750">
</p>

- **Tool Node**: manages the execution of tools, identifying the tool required by the LLM in the last AI Message. Both their name and their arguments are extracted from it. The execution of the tool results in a new Tool Message that is injected into the Agent State.

<p align="center">
  <img src="https://raw.githubusercontent.com/iriacardiel/playAgent/main/media/Agent_Tool_Node_schema.png" width="750">
</p>


The **Agent State**:
- Persists throughout the conversation.
- Stores variables like the message list, tool results, and control flow data.
- Is updated with each new message.


# Frontend

The frontend uses [LangGraph Agent Chat UI](https://github.com/langchain-ai/agent-chat-ui) — a **React + Next.js** app designed for LangGraph agents.

<p align="center">
  <img src="https://raw.githubusercontent.com/iriacardiel/playAgent/main/media/frontend_logos.png" width="750">
</p>

**Integration:**
- **LangGraph SDK** – API communication.
- **Next.js API Passthrough** – request proxy.
- **LangChain Core** – message management.

**Features:**
- Chat UI compatible with any LangGraph server maintaining a `messages` key in state.
- Pre-built solution for quick deployment.

<p align="center">
  <img src="https://raw.githubusercontent.com/iriacardiel/playAgent/main/media/DORI_Home.png" width="750">
</p>

---

<p align="center">
  <img src="https://raw.githubusercontent.com/iriacardiel/playAgent/main/media/DORI_Chat.png" width="750">
</p>
