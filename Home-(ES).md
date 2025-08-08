¡Bienvenid@ a la wiki!

# Agentes de IA y LLMs

Los **Agentes de IA** se diferencian de los **LLMs** tradicionales en dos aspectos fundamentales: **persistencia** y **capacidad de acción**.

## Persistencia - Memoria

Un Agente de IA puede gestionar el **contexto conversacional** para mantener una **memoria contextual** que le permite:

- Sostener conversaciones **coherentes y fluidas**.  
- Recordar y hacer referencia a **interacciones anteriores**.  
- Generar resúmenes adaptativos en función de la **evolución de la conversación**.  

En la implementación actual, el contexto del LLM se limita al **historial de la conversación**, lo que equivale a una memoria a corto plazo limitada por la **ventana de contexto**.  
Cuando se alcanza ese límite, la información más antigua se pierde.

En futuras versiones se incorporará **memoria a largo plazo**, permitiendo que el agente conserve conocimiento entre sesiones y logre una persistencia total.

## Capacidad de acción - agencia 

Un Agente de IA no solo debe responder, sino también **actuar** ejecutando herramientas.  
Esto es posible gracias a que el LLM puede generar **salidas estructuradas** que incluyen:

- El **nombre de la herramienta** a ejecutar.  
- Los **argumentos** necesarios para su uso.  

El sistema interpreta esta salida, ejecuta la herramienta y envía el **resultado** de vuelta al LLM como una **respuesta estructurada**.

# Arquitectura general

> Definimos un **Asistente de IA** como la solución completa que integra el **Sistema Agente** (backend) con una **interfaz de usuario tipo chat** (frontend).

<p align="center">
  <img src="https://raw.githubusercontent.com/iriacardiel/playAgent/main/media/Agent_Architecture_logos.png" width="500">
</p>

**Flujo de interacción**:

1. El **usuario** se comunica a través del **frontend** (interfaz de chat — texto o voz).  
2. El **Sistema Agente** (backend) procesa la entrada utilizando:
   - **LLM + Herramientas** → capacidad de acción.
   - **Memoria** → persistencia.  
3. Las herramientas permiten integrar el agente con **servicios externos**.  
4. La memoria garantiza la **continuidad de la conversación**.  

En las siguientes secciones se detalla la arquitectura del backend y el frontend, junto con los frameworks y librerías utilizados.

# Backend

El backend contiene los módulos principales que definen las capacidades del agente.

## Modelo de Lenguaje (LLM)

El **LLM** es el núcleo del agente. Recibe:

- **Instrucciones del sistema** (*System Prompt*).  
- **Contexto de la conversación**.  

Y produce la respuesta correspondiente.

**Opciones de despliegue:**
- **LLMs de código abierto** con inferencia local mediante [Ollama](https://ollama.com/), lo que da control total sobre los datos y el entorno.  
- **Modelos propietarios** accesibles por API (requieren claves de acceso).

**Capacidades clave:**
- **Llamadas a herramientas** – ejecución controlada de funciones externas.  
- **Modo instrucción** – ajustado para seguir directrices explícitas.  
- **Alojamiento local** – autogestionado mediante servidor Ollama.  

> **Recomendaciones:**  
> - `Mistral-Small-3.2-24B-Instruct-2506` (Mistral AI)  
> - `gpt-oss:20b` (compatible con OpenAI, código abierto, publicado el 06/08/2025)  

**Integración:**  
Se implementa con **LangChain**, que facilita:
- Manejo estandarizado de mensajes.  
- Construcción del *System Prompt*.  
- Integración con Ollama.  
- Extensión sencilla a otros modelos o servidores de modelos.

<p align="center">
  <img src="https://raw.githubusercontent.com/iriacardiel/playAgent/main/media/backend_llm_logos.png" width="750">
</p>

## Herramientas

Las herramientas amplían las capacidades del LLM más allá de la generación de texto. Ejemplos:

- Funciones personalizadas.  
- Llamadas a APIs externas.  
- Utilidades de procesamiento de datos.  

**Registro de herramientas en LangChain:**
1. Definir la función.  
2. Especificar los tipos de entrada/salida y la docstring.  

<p align="center">
  <img src="https://raw.githubusercontent.com/iriacardiel/playAgent/main/media/Agent_Tool_Definition.png" width="500">
</p>

3. LangChain genera un **diccionario de metadatos** describiendo la herramienta.

<p align="center">
  <img src="https://raw.githubusercontent.com/iriacardiel/playAgent/main/media/Agent_Tool_Dictionary.png" width="500">
</p>

4. Estos metadatos se **inyectan en el System Prompt**, para que el LLM sepa cómo llamarla correctamente.

<p align="center">
  <img src="https://raw.githubusercontent.com/iriacardiel/playAgent/main/media/Agent_Tool_Insertion.png" width="500">
</p>

**Ciclo de ejecución:**
1. El LLM solicita una herramienta (nombre + argumentos).  
2. El sistema detecta la solicitud y ejecuta la herramienta.  
3. El resultado se envía al LLM.  
4. El LLM continúa la conversación utilizando la salida de la herramienta.


## Memoria

La forma más sencilla de memoria es la **memoria a corto plazo**, basada únicamente en el contexto conversacional.  
Cada inferencia incluye:

- **Mensajes del sistema** – instrucciones.  
- **Mensajes del usuario** – entradas.  
- **Mensajes de la IA** – respuestas del modelo.  
- **Mensajes de herramienta** – resultados de ejecuciones.

<p align="center">
  <img src="https://raw.githubusercontent.com/iriacardiel/playAgent/main/media/Agent_SysPrompt_example.png" width="500">
</p>

**Limitaciones:**
- Restringida por la ventana de contexto del LLM.  
- Más contexto implica mayor uso de GPU y menor velocidad de respuesta.

**Mejoras previstas:**
- **Memoria a largo plazo** para retener conocimiento persistente.  
- Recuperación de hilos inconclusos para continuar sesiones.

**Recursos:**
- [Agent Memory.pdf](https://github.com/iriacardiel/playAgent/blob/main/media/Agent%20Memory.pdf)  
- [Agent Memory.pptx](https://github.com/iriacardiel/playAgent/blob/main/media/Agent%20Memory.pptx)  
- [Diagrama Draw.io](https://app.diagrams.net/#G1Th2fe_mDnsKn49gxp0HKeYTBQrXzjUQT#%7B%22pageId%22%3A%2250LRqIvkJEDwD7JDsqcG%22%7D)

## Implementación con LangGraph

<p align="center">
  <img src="https://raw.githubusercontent.com/iriacardiel/playAgent/main/media/langgraph-logo.png" width="200">
</p>

[LangGraph](https://github.com/langchain-ai/langgraph) permite integrar **LLMs, herramientas y memoria** en un flujo basado en grafos.

**Flujo:**
1. **Nodo START** – recibe mensajes nuevos.  
2. **Nodo LLM** – genera respuesta o solicita herramienta.  
3. **Nodo Tool** – ejecuta herramientas y devuelve el resultado al LLM.  
4. **Nodo END** – envía la respuesta final al frontend.

<p align="center">
  <img src="https://raw.githubusercontent.com/iriacardiel/playAgent/main/media/Agent_Graph_Schema.png" width="750">
</p>

- **Nodo LLM**: realiza la inferencia sobre el modelo usando el *System Prompt*, construido dinámicamente a partir de los mensajes en el *Agent State*. La respuesta del LLM se añade como un nuevo mensaje de la IA.

<p align="center">
  <img src="https://raw.githubusercontent.com/iriacardiel/playAgent/main/media/Agent_LLM_Node_schema.png" width="750">
</p>

- **Nodo Tool**: identifica la herramienta solicitada por el LLM en su último mensaje y extrae su nombre y argumentos. Tras la ejecución, se genera un nuevo mensaje de herramienta que se incorpora al *Agent State*.

<p align="center">
  <img src="https://raw.githubusercontent.com/iriacardiel/playAgent/main/media/Agent_Tool_Node_schema.png" width="750">
</p>

El **Agent State**:
- Persiste durante toda la conversación.  
- Almacena la lista de mensajes, resultados de herramientas y datos de control de flujo.  
- Se actualiza con cada nuevo mensaje.

# Frontend

El frontend utiliza [LangGraph Agent Chat UI](https://github.com/langchain-ai/agent-chat-ui), una aplicación **React + Next.js** pensada para agentes construidos con LangGraph.

<p align="center">
  <img src="https://raw.githubusercontent.com/iriacardiel/playAgent/main/media/frontend_logos.png" width="750">
</p>

**Integración:**
- **SDK de LangGraph** – comunicación con la API.  
- **Next.js API Passthrough** – proxy de solicitudes.  
- **LangChain Core** – gestión de mensajes.

**Características:**
- Interfaz de chat compatible con cualquier servidor de LangGraph que mantenga una clave `messages` en su estado.  
- Solución preconfigurada para desplegar rápidamente.

<p align="center">
  <img src="https://raw.githubusercontent.com/iriacardiel/playAgent/main/media/DORI_Home.png" width="750">
</p>

---

<p align="center">
  <img src="https://raw.githubusercontent.com/iriacardiel/playAgent/main/media/DORI_Chat.png" width="750">
</p>
