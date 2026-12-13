# Batch Processing

## What is it?

Batch processing means sending or processing many tasks together instead of handling them one at a time.

A simple example is washing clothes. Instead of washing one shirt in a separate load, you collect several shirts and wash them together. Batch processing does the same for work that can wait.

## How it works

The notebook shows three common examples:

- **Divide records into batches:** Split a large collection into smaller, more manageable groups.
- **Generate embeddings in batches:** Send multiple documents to an embedding model in each request.
- **Prepare an offline batch job:** Submit many requests for processing later and match the results using `custom_id`.

## Why use batch processing?

Batch processing is useful when you need to handle large workloads efficiently. It is often cheaper and has higher throughput than processing every item separately.

Offline batch jobs are designed for workloads that can tolerate delay. They are a good fit for:

- Processing thousands of ESG reports
- Generating document embeddings
- Classifying customer reviews
- Running evaluation datasets
- Nightly data enrichment

## Batch vs. streaming vs. async

| Feature      | Streaming             | Async                        | Batch                 |
| ------------ | --------------------- | ---------------------------- | --------------------- |
| Primary goal | Responsiveness        | Concurrency                  | Bulk processing       |
| Example      | Chat-style response   | Several API requests at once | 100,000 invoices      |
| Interaction  | Real-time             | Optional                     | Usually offline       |
| Main benefit | Faster first response | Better throughput            | Lower cost per record |

## Key takeaway

Use batch processing when the job is large, the result can wait, and efficiency matters more than immediate response.
