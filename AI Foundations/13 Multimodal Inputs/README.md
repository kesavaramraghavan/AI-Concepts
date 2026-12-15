# Multimodal Inputs

## What is it?

Multimodal AI works with more than one type of data, such as text, images, audio, video, and documents. It can combine these inputs when the selected model supports them.

Humans understand situations by reading, looking, listening, and watching together. Multimodal AI tries to do something similar.

| Modality | Example |
|---|---|
| Text | Customer email |
| Image | Damaged product photograph |
| Audio | Customer support recording |
| Video | Manufacturing inspection |
| Document | Invoice PDF |

## Text and Image

A vision-capable model can receive text and an image together. In the notebook, an instruction asks the model to describe a product image and identify any visible damage. This can help an e-commerce company review product return photographs.

## Invoice Image and Structured Extraction

The notebook also sends an invoice image to a vision-capable model and extracts details into a Pydantic schema. This combines multimodal inference, structured outputs, and validation.

The extracted fields include the invoice number, date, vendor name, total amount, and currency.

## Audio and Text

The audio example uses a two-stage pipeline. First, an audio transcription service converts speech into text. Then, a language model summarizes the transcript and identifies decisions, actions, responsible people, and deadlines.

## Production use

- Insurance claim analysis
- Invoice automation
- Meeting assistants
- Manufacturing quality inspection
- Document intelligence
- Customer support automation
- Multimodal RAG

**Remember:** Different modalities need different processing, evaluation methods, and cost considerations.