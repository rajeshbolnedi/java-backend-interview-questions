# LangChain4j & Spring AI

10 questions. Each answer is one or two technical points.

- **What is LangChain4j, and how does it compare with Spring AI?**

  - Both are Java libraries that call many model providers through one API, and both give you memory, tools, RAG, and vector stores.
  - LangChain4j is framework-agnostic. Spring AI is the Spring-native option, built around `ChatClient` and advisors. I pick the one that matches the stack.

- **What are AI Services in LangChain4j?**

  - I declare a Java interface, and `AiServices.builder` creates a proxy that fills in the prompt, memory, tools, RAG, and parsing into a POJO.
  - That is the API I call. I do not assemble the chat request by hand in the service.

- **How does chat memory work, and how do you keep a separate conversation per user?**

  - `MessageWindowChatMemory` keeps the last N messages. `TokenWindowChatMemory` keeps the last N tokens.
  - A `ChatMemoryProvider` keyed by `@MemoryId` separates users. I back it with Redis or a database so a restart does not wipe the conversation.

- **How does tool or function calling work in LangChain4j?**

  - A method marked `@Tool("description")` is registered on the AI Service. The model sees the name, the description, and the JSON schema, and asks for a call.
  - LangChain4j runs the method and sends the result back. The description matters more than clever code. I validate the arguments before anything destructive runs.

- **Walk through building RAG over company PDFs in LangChain4j.**

  - Load the PDFs, split them with overlap, embed the chunks, and store them in pgvector or a similar store.
  - At query time a retriever pulls the top chunks by score and passes them into the AI Service. A metadata filter and a reranker are how I keep the wrong document out.

- **How do you get structured output (a Java object) from the LLM reliably?**

  - The AI Service method returns a record or a POJO. LangChain4j asks the model for JSON, using the provider's schema mode when it exists.
  - I still validate the object and retry when parsing fails. I do not trust the first JSON blob blindly.

- **How do you stream LLM responses to a UI?**

  - A streaming chat model returns a `TokenStream` or a `Flux<String>`.
  - The service pushes those tokens to the browser with server-sent events. The UI appends them. It does not wait for the full answer.

- **How do you add guardrails to a Java LLM app?**

  - I check input and output for prompt injection, PII, and a failed moderation check. Tool arguments are validated.
  - A tool that changes data needs a person to approve it. The model does not get a direct database login.

- **How do you test and monitor a LangChain4j service in production?**

  - Unit tests use a mocked chat model. A fixed set of questions checks retrieval and the final answer.
  - In production I trace latency, token count, and cost, and I keep the failures people report so the prompt can be fixed.

- **How do you control cost and latency of LLM calls?**

  - An easy request goes to a smaller model. I cache a repeated answer, trim chat memory, and limit how many chunks I retrieve.
  - A timeout, a max token count, and a per-user rate limit stop one caller from running up the bill.

## System flow

```mermaid
flowchart LR
  subgraph ingest [Index]
    pdf[PDFs] --> split[Split]
    split --> embed[Embedding model]
    embed --> vectors[(Vector store)]
  end
  subgraph request [Request]
    app[Java application] --> guard[Input guardrail]
    guard --> ai[AI Service]
    ai --> memory[Chat memory]
    ai --> retrieve[Retriever]
    retrieve --> vectors
    vectors --> chunks[Top chunks]
    chunks --> rerank[Reranker]
    memory --> window[Context window]
    rerank --> window
    window --> model[Model]
    model --> tool[Tool]
    tool --> model
  end
  subgraph response [Response]
    model --> parser[Output parser]
    parser --> out[Output guardrail]
    out --> stream[Stream or response]
    stream --> app
    parser --> memory
    app --> cache[Answer cache]
    app --> limit[Timeout and rate limit]
    app --> monitor[Latency and cost]
  end
```
