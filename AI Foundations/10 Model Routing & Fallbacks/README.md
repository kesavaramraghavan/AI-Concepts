# Model Routing and Fallbacks

## 10.1 Model Routing

Model routing means choosing the most suitable model for each request. The choice can depend on task complexity, cost, speed, or model capability.

It is like a hospital. A general problem goes to a general physician, a heart problem goes to a cardiologist, and surgery goes to a surgeon. Different tasks need different expertise.

Routing can be based on rules, task type, remaining budget, or expected cost. A simple request can use a smaller model, while reasoning or complex analysis can use a more capable model.

For production use, the alternative model should also be affordable and produce results of acceptable quality.

## 10.2 Model Fallbacks

A fallback is an alternative model or service used when the primary option fails or is unavailable.

It is like arranging another cab after the preferred driver cancels. The goal is to continue the task instead of stopping immediately.

A fallback may be used after a timeout, connection error, server error, or rate-limit error. The notebook demonstrates both a simple backup and a real API fallback between models.

## Routing vs. Fallback

| Routing | Fallback |
|---|---|
| Happens when initially selecting a model | Happens after a failure or rejected result |
| Helps optimize cost, quality, or speed | Helps improve availability |
| Proactive | Reactive |

## Key takeaway

Routing chooses the right model before processing begins. Fallbacks provide a backup after the primary choice fails.