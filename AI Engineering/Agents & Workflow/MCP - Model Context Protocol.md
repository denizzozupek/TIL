**Date:** 02.10.2026
**Tags:** #tools #mcp #aiengineering 
**Sources:** https://modelcontextprotocol.io/docs/2026-07-28/getting-started/intro
https://modelcontextprotocol.io/docs/2026-07-28/learn/architecture

---
The Model Context Protocol (MCP) is an open-source standard connecting AI applications to external systems. This is the original definition of MCP. MCP provides an open-standard protocol for how AI clients talk to data sources and tools. But what does MCP actually do?

Normally, let's say we have $M$ AI applications and $N$ data sources. We would have to wrap them with custom wrappers, which results in $M \times N$ different wrappers. An $M \times N$ complexity means an integration explosion and high maintenance costs. MCP solves this and reduces the complexity to $M + N$. In the documentation, they use a good analogy: standardized USB-C. MCP makes maintenance much easier and more controllable.


# Concepts of MCP

## Participants

- **MCP Host:** AI application (VS Code, Claude Code etc.)
- **MCP Client:** A component that maintains a connection to an MCP server and obtains context from an MCP server for the MCP host to use.
- **MCP Server:** A program that provides context to MCP clients.

## Layers

- **Data Layer:** JSON-RPC based protocol for client-server communication
- **Transport Layer:**  Manages the communication mechanisms, message framing, connection establishment, and session authorization between clients and servers

### Data Layer

İncludes: 

- **Discovery:** Lets clients query a server’s supported protocol versions, capabilities, and identity through the `server/discover` request
- **Server Features ( AI Context & Capabilities):** Tools, Resources(APIs Logs etc) , Prompts.
- **Client Features:** Capabilities that the server can trigger _back_ through the client to interact with the environment or the end-user.
- **Ultility Features:** Supports additional capabilities like notifications for real-time updates and progress tracking for long-running operations


#### Data Layer Protocol

##### Statelessness and discovery

MCP is statelessness like HTTP. Every request carries the protocol version and the capabilities relevant to that request in its `_meta` field.  Servers advertise their supported versions and capabilities through the mandatory [`server/discover`](https://modelcontextprotocol.io/specification/2026-07-28/server/discover) request, which clients may send before any other request.

##### Primitives

 It is the part of MCP that defines the ways developers can share context from MCP servers to MCP clients.

MCP defines three core primitives that _servers_ can expose:

- **Tools**: Executable functions that AI applications can invoke to perform actions (e.g., file operations, API calls, database queries)
- **Resources**: Data sources that provide contextual information to AI applications (e.g., file contents, database records, API responses)
- **Prompts**: Reusable templates that help structure interactions with language models (e.g., system prompts, few-shot examples)

MCP also defines primitives that _clients_ can expose. These primitives allow MCP server authors to build richer interactions.

- **Elicitation**: Allows servers to request additional information from users. This is useful when server authors want to get more information from the user, or ask for confirmation of an action. Servers request user input with the `elicitation/create` method.

Each primitive type has associated methods for discovery (`*/list`), retrieval (`*/get`), and in some cases, execution (`tools/call`). MCP clients will use the `*/list` methods to discover available primitives. For example, a client can first list all available tools (`tools/list`) and then execute them. This design allows listings to be dynamic.


##### Notifications 

The protocol supports real-time notifications to enable dynamic updates between servers and clients. For example, when a server’s available tools change (such as when new functionality becomes available or existing tools are modified), the server can send tool update notifications to inform connected clients about these changes

### Transport Layer

- **Stdio Transport**: Uses standard input/output streams for direct process communication
- **Streamable HTTP transport**: Uses HTTP POST for client-to-server messages with optional Server-Sent Events for streaming capabilities. ( Remote server communication )


## Understanding MCP Servers

MCP servers are programs that expose specific capabilities to AI applications through standardized protocol interfaces.

### Core Server Features


Servers provide functionality through three building blocks: **Tools, Resources and Prompts.**


**Tools:** Tools are schema-defined interfaces that LLMs can invoke. MCP uses JSON Schema for validation. Each tool performs a single operation with clearly defined inputs and outputs. 

**Protocol operations:**

|Method|Purpose|Returns|
|---|---|---|
|`tools/list`|Discover available tools|Array of tool definitions with schemas|
|`tools/call`|Execute a specific tool|Tool execution result|


**Resources:** Resources provide structured access to information that the AI application can retrieve and provide to models as context.

**Protocol operations:**

|Method|Purpose|Returns|
|---|---|---|
|`resources/list`|List available direct resources|Array of resource descriptors|
|`resources/templates/list`|Discover resource templates|Array of resource template definitions|
|`resources/read`|Retrieve resource contents|Resource data with metadata|
|`subscriptions/listen`|Monitor resource changes|Stream of update notifications|

## Understanding MCP clients

#### Elicitation

Elicitation enables servers to request specific information from users during interactions, creating more dynamic and responsive workflows. Elicitation supports two modes: Form and URL mode. 

Elicitation follows the [Multi Round-Trip Requests](https://modelcontextprotocol.io/specification/2026-07-28/basic/patterns/mrtr) (MRTR) pattern. When a server needs user input while processing a request such as `tools/call`, it responds with an `InputRequiredResult` whose `inputRequests` field carries one or more `elicitation/create` requests. The client gathers the input and retries the original request, attaching the collected `inputResponses` and echoing back any `requestState` the server included.