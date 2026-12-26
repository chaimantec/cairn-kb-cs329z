# Tool interfaces: REST, function calling and MCP

**Covered in:** [lecture 4](04-tool-use.md), 1:02:30–1:15:12, and briefly in [lecture 1](01-intro-to-agentic-systems.md), 1:00:03. Slide numbers are lecture 4's.

[Training a model to use tools](learning-to-use-tools.md) has to be repeated for each new tool. The alternative is to describe tools in a standard format, so that any model can read the description at runtime and call them (slide 48, ≈1:04:05).

## Three generations

| | REST API | Function calling | MCP |
| --- | --- | --- | --- |
| Written for | people | the model | the ecosystem |
| The tool is described by | endpoints and documentation | a JSON schema per tool | a server that lists its tools |
| How the caller learns about the tool | by reading the docs, then writing the request by hand | from schemas kept in the application's code | by asking the server at runtime |
| Limitation on the slides | the model must know the URL, parameter names and response shape | a tool written for one API must be rewritten for the next | none given |

(Slides 49–51.) Yang's plain-language version: REST is like English documentation for humans, function calls are schemas that models can read, and MCP is a protocol that every application can reuse (≈1:06:27).

![Slide 49 — Standard Interfaces: Three Generations](../raw/images/04-tool-use/slide-49.png)

*Lecture 4, slide 49: Each generation with a short example: a weather lookup for REST and function calling, the two protocol messages for MCP. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture04.pdf)*

## REST

The request is a URL and the reply is data, with a small vocabulary of actions: GET to read, POST to create, PUT to update and DELETE to remove (slide 50, ≈1:06:27).

```http
GET  https://api.weather.com/v1/current?city=Stanford

200  {"temp_f": 74, "conditions": "sunny"}
```

## Function calling

The application gives the model a schema, and the model answers with a tool name and typed arguments instead of free text (slide 51, ≈1:08:00):

```json
{ "name": "get_weather",
  "description": "Current weather",
  "parameters": {
    "type": "object",
    "properties": { "city": {"type": "string"} },
    "required": ["city"] } }
```

```json
{ "tool_call": {
    "name": "get_weather",
    "arguments": {"city": "Stanford"} } }
```

The model does not run anything. The harness validates the call, executes it and returns the result (slide 49). How a harness makes sure the JSON is well formed is the subject of [structured output](structured-output.md).

## The Model Context Protocol

MCP puts one protocol between AI applications on one side and data sources and tools on the other (slide 52, ≈1:08:46). It has three roles (slide 53, ≈1:09:36–1:11:14):

- The **host** is the application you use, such as Claude Desktop.
- A **server** provides tools: local files, a database, a remote service.
- A **client** is the connection object that the host creates for a server. It does the handshake, lists tools, forwards calls and returns results.

![Slide 53 — MCP Architecture: MCP Host, MCP Client, MCP Server](../raw/images/04-tool-use/slide-53.jpg)

*Lecture 4, slide 53: One host with four clients. Clients 3 and 4 both connect to the same remote server. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture04.pdf)*

The host never learns anything about a particular file system or database. It only has to speak MCP, which makes the protocol a layer of abstraction (≈1:11:14).

MCP connects an agent to tools. For connecting agents to each other, lecture 8 covers [Agent2Agent](multi-agent-communication.md#the-agent2agent-protocol).

**Discovery: `tools/list`** (slide 54, ≈1:11:14). The client asks "what tools do you have?" and gets a list in which each tool has a name, a description and a JSON input schema. Whether the tool fits is then decided from its description.

**Execution: `tools/call`** (slide 55, ≈1:12:01). The request names a listed tool and gives arguments that follow its schema:

```json
{ "jsonrpc": "2.0", "id": 3,
  "method": "tools/call",
  "params": {
    "name": "weather_current",
    "arguments": { "location": "Stanford", "units": "imperial" } } }
```

(The slide's request also has a `_meta` field.) The result is an array of content that the host hands back to the model.

## Example: a course management system

You are not expected to write those messages yourself (≈1:12:48). Slide 56 wraps an existing REST API with the FastMCP library, reading the API's own OpenAPI specification:

```python
spec = (await api.get("/openapi.json")).json()

mcp = FastMCP.from_openapi(
    openapi_spec=spec,
    client=api,
    name="Course MCP",
)
# → list_assignments, get_submissions, post_grade
```

Each REST route becomes a tool. The last one is the problem: anyone could build an agent that connects, and not everyone should be able to post a grade (≈1:13:34).

**Two separate credentials** (slide 57, ≈1:14:23). The MCP server sits between the agent and the course's API. *Inbound* authentication checks the agent's token when it calls the server. *Outbound* authentication uses the server's own token for the course API. The agent never sees the API's token, and the API never sees the agent's.

![Slide 57 — Example: Inbound vs. Outbound Auth](../raw/images/04-tool-use/slide-57.png)

*Lecture 4, slide 57: The server holds the LMS token; the agent only holds a token for the server. [Deck](https://web.stanford.edu/class/cs329z/slides/lecture04.pdf)*

## Versions and types

A student asked what replaces the type checking of older distributed systems, now that calls are strings, and how versions of the semantics are handled (≈28:06). Yang's short answer is that models do suffer from this: a generated call can be wrong in ways that an external type check will reject (≈28:52). The answer does not address versioning separately. For how such errors are counted, see [evaluating tool use](evaluating-tool-use.md).
