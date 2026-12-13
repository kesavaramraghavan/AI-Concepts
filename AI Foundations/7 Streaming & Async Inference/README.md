# Streaming and Async Inference

## 7.1 Streaming

Streaming lets an application show an answer bit by bit while the model is still generating it.

It’s like receiving each dish from a chef as soon as it’s ready instead of waiting for the whole meal. The notebook demonstrates simulated and real model streaming, and measures **TTFT**—the time until the first text arrives.

## 7.2 Async Inference

Async inference lets an application handle several requests while waiting for responses. Like a waiter taking orders from multiple tables, it avoids making each request wait for the previous one to finish.

The notebook compares sequential tasks with concurrent tasks and shows how multiple model requests can run together.

## Key takeaway

Streaming makes responses feel faster by showing text sooner. Async improves how many tasks can be handled at once. Neither makes the model itself generate tokens faster.

## Production  Use
- Real-time chatbots
- Concurrent document processing
- Parallel agent execution
- High-throughput APIs