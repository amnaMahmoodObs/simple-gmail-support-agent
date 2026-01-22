# Customer Support Agent - Simple (n8n Workflow)

A streamlined AI-powered workflow that classifies support emails and auto-responds using a knowledge base backed by Pinecone vector storage.

## What It Does

```
Email received → AI classifies (Customer Support vs Other)
↓
┌───────────────┴───────────────┐
↓                               ↓
Customer Support                Other
↓                               ↓
Query knowledge base            No action
↓
Generate response
↓
Add label + Send reply
```

## Features

- **Email Classification**: Automatically categorizes incoming emails as Customer Support or Other
- **Knowledge Base RAG**: Retrieves relevant FAQ information from Pinecone vector store
- **AI-Powered Responses**: Uses Google Gemini to generate helpful, human-like replies
- **Automatic Labeling**: Marks processed emails as IMPORTANT in Gmail

## Tech Stack

| Tool | Purpose |
|------|---------|
| n8n | Workflow automation |
| Google Gemini | Email classification + response generation |
| Pinecone | Vector database for knowledge base |
| OpenAI | Text embeddings |
| Gmail | Email trigger + replies |

## Quick Start

1. Import `Customer Support Agent (Simple).json` into n8n
2. Set up credentials (Gmail, Google Gemini, Pinecone, OpenAI)
3. Populate your Pinecone index with FAQ data (namespace: "FAQ")
4. Update the system prompt with your company name
5. Activate workflow

## Credentials Required

| Credential | How to Get |
|------------|------------|
| Gmail OAuth2 | n8n OAuth flow |
| Google Gemini API | [Google AI Studio](https://aistudio.google.com/) |
| Pinecone API | [pinecone.io](https://www.pinecone.io/) |
| OpenAI API | [platform.openai.com](https://platform.openai.com) |

## Knowledge Base Setup

Create a Pinecone index and populate it with your FAQ data. The workflow uses:
- Index name: `n8ntest` (customize as needed)
- Namespace: `FAQ`
- Embedding dimensions: 512

## Workflow Nodes

| Node | Purpose |
|------|---------|
| Gmail Trigger | Polls for new emails every minute |
| Text Classifier | Routes Customer Support vs Other emails |
| Customer Support Agent | AI agent that generates responses |
| Knowledgebase | Pinecone vector store tool for RAG |
| Add label to message | Marks email as IMPORTANT |
| Reply to a message | Sends the AI-generated response |

## Customization

Update the system prompt in the "Customer Support Agent" node to match your company:
- Replace "Lumos Support Assistant" with your brand name
- Adjust the tone and guidelines as needed
- Modify the closing signature

## License

MIT - Use it, modify it, share it.

## Author

**Your Name**
- [LinkedIn](https://www.linkedin.com/in/amna-mahmood-70715149/)
- [Twitter](https://x.com/AmahmoodMahmood)

---

Star this repo if you found it useful!
