# Camel Forage naive AI RAG Example

This example demonstrates how to use Camel Forage to automatically configure an AI agent with RAG model based on a local file.

## Prerequisites

1. **Forage plugin** installed:
   ```bash
   camel plugin add forage --gav=io.kaoto.forage:camel-jbang-plugin-forage:1.6.3
   ```

2. **Ollama** running on `http://localhost:11434` with `granite4:3b` and `granite-embedding` models.
   Follow https://docs.ollama.com/quickstart for the installation instructions.

## Configuration

The `application.properties` file configures the AI agent:

- **chat model**: Provided by `ollama` - model **granite4:3b**
- **embedding model**: Provided by `ollama` - model **granite-embedding:latest**
- **knowledge base**: `company-knowledge-base.txt` - file with information used to populate in-memory embedding store

## Running the Example

### Using Camel JBang (YAML DSL)

```bash
camel run main-route.camel.yaml application.properties company-knowledge-base.txt
```

The forage plugin auto-discovers the required dependencies from the properties files, including the RAG ones (`forage-in-memory-store` and `forage-default-retrieval-augmentor`), so no `--dep` flags are needed.

Or run the script:

```bash
./run-rag-agent.sh
```


## Features Demonstrated

- Automatic AI agent with RAG is constructed via Forage and used in the camel route
- Zero boilerplate - no manual AI model related setup needed

## Execution result

The route once sends a question to the chat model `Describe the Miles of Camels Car Rental cancellations policy for cancelling 24 hours before pickup. What is the refund amount?`
The response is written into console. Based on the information from the `company-knowledge-base.txt`, the answer should contain a statement similar to this one: `full refund would be given when cancelling 24 hours before pickup.`

The RAG properties turn RAG on: as long as they are set, the plugin adds the RAG dependencies and the agent answers from the knowledge base. To see the answer without RAG, run the agent with only its model properties: remove (or comment out) the `#RAG` block of `application.properties`, keeping the three `forage.ollama.agent.model.kind`, `forage.ollama.agent.model.name` and `forage.ollama.agent.base.url` properties, then run:

```bash
camel run main-route.camel.yaml application.properties
```

The response does not contain full refund confirmation and should contain a disclaimer, that the terms may vary.
