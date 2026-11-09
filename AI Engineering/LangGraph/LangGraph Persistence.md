**Date:** 06.10.2026
**Tags:** #LangGraph #persistence 
**Sources:** https://docs.langchain.com/oss/python/langgraph/persistence
https://docs.langchain.com/oss/python/langgraph/checkpointers

---
LangGraph provides two complementary persistence systems: Checkpointers and Stores.
Checkpointers short term, Stores long term. We will discuss after their differences.


# 1. Checkpointers

A checkpointer saves a snapshot of graph state at each super-step, organized into **threads**. Each node is a seperate super step, parallel nodes sharing same super step. Checkpoints gather state and relevant metadata at every super-step.

Checkpointers are required for the following features: **Human-in-the-loop , memory, time travel (turning back to the backsteps into graph executions for review and debugs), fault tolerance (if a node fails you can restart your graph from the last successful step), pending writes.**

## Threads

A thread is unique ID to each checkpoint saved by a checkpointer - collection of checkpoints- .

When invoking a graph with a checkpointer, you **must** specify a `thread_id` as part of the `configurable` portion of the config: 

```python 
{"configurable": {"thread_id": "1"}}
```

## Checkpoints

A state of a thread. A snapshot of the graph state saved at each super-state and represented b a StateSnapshot obj. 

Each checkpoint has a `checkpoint_ns` (checkpoint namespace) field that identifies which graph or subgraph it belongs to:

```python 
checkpoint_ns = config["configurable"]["checkpoint_ns"]
```


## Get and update state

### Get state

 You can view the _latest_ state of the graph by calling `graph.get_state(config)` This returns a StateSnapshot obj. 

```python 
# get the latest state snapshot
config = {"configurable": {"thread_id": "1"}}
graph.get_state(config)

# get a state snapshot for a specific checkpoint_id
config = {"configurable": {"thread_id": "1", "checkpoint_id": "1ef663ba-28fe-6528-8002-5a559208592c"}}
graph.get_state(config)
```


You can get the full history of the graph execution for a given thread by calling [`graph.get_state_history(config)`](https://reference.langchain.com/python/langgraph/graphs/#langgraph.graph.state.CompiledStateGraph.get_state_history). This will return a list of `StateSnapshot` objects

```python
config = {"configurable": {"thread_id": "1"}} list(graph.get_state_history(config))
```

### Replay

Replay re-executes steps from a prior checkpoint. Invoke the graph with a prior `checkpoint_id` to re-run nodes after that checkpoint.

### Update state

You can edit the graph state using [`update_state`](https://reference.langchain.com/python/langgraph/graphs/#langgraph.graph.state.CompiledStateGraph.update_state). This creates a new checkpoint with the updated values — it does not modify the original checkpoint.

### Durabilty modes

LangGraph supports three durability modes that let you balance performance and data consistency: 
- **"exit"**: Gives best performance but intermatie states can not save ,so you cannot recover from system failures (like process crashes) mid-execution.
- **"sync"**: For each step, the graph waits until state is fully written to the database and the transaction is commited before next step. While this sacrifies performance due to I/O latency, it ensures zero data loss and maximum durability.
- **"async"**: When a step completes, the recording process runs asynchronously in the background, allowing the graph to proceed immediately to the next step without waiting. This represents a balance between performance and durability,if process crashes but there is a risk that the final state will not have been writen to disk.


## Checkpoint Libraries

### Serializer

When checkpointers save the graph state, they need to serialize the channel values in the state. This is done using serializer objects.

langgraph_checkpoint defines protocol for implementing serializers provides a default implementation (JsonPlusSerializer) that handles a wide variety of types, including LangChain and LangGraph primitives, datetimes, enums and more.

But JsonPlusSerializer can not know every type (like pandas.DataFrame). For solution JsonPlusSerializer(pickle_fallback=True) using python's pickle mechanism, but it will be risky.

### Encryption

For security, `EncryptedSerializer`  encrypted data with AES algorithm before write data into disk/DB. 

![[Pasted image 20261011154942.png]]