# RAG with PostgreSQL pgvector

A complete Retrieval-Augmented Generation (RAG) implementation using Azure OpenAI, PostgreSQL with pgvector extension, and Azure Blob Storage. This notebook is designed to run on Azure Machine Learning Studio.

## Overview

This project demonstrates how to build a RAG pipeline that:
1. **Ingests documents** from Azure Blob Storage (PDF, DOCX, and text files)
2. **Chunks and embeds** document content using Azure OpenAI embeddings
3. **Stores vectors** in PostgreSQL with the pgvector extension
4. **Retrieves relevant context** using vector similarity search
5. **Generates grounded answers** using Azure OpenAI chat completions

## Architecture

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│  Azure Blob     │────▶│  Document       │────▶│  Azure OpenAI   │
│  Storage        │     │  Extraction     │     │  Embeddings     │
└─────────────────┘     └─────────────────┘     └────────┬────────┘
                                                         │
                                                         ▼
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│  Azure OpenAI   │◀────│  RAG Query      │◀────│  PostgreSQL     │
│  Chat           │     │  Engine         │     │  + pgvector     │
└────────┬────────┘     └─────────────────┘     └─────────────────┘
         │
         ▼
┌─────────────────┐
│  Grounded       │
│  Response       │
└─────────────────┘
```

---

## Prerequisites

Before running this notebook, you need to set up the following Azure resources:

- Azure Subscription
- Azure Machine Learning Workspace
- Azure OpenAI Service (with model deployments)
- Azure Blob Storage Account
- Azure Database for PostgreSQL Flexible Server

---

## Azure Setup Guide

### 1. Setting Up Azure Machine Learning Studio

Azure ML Studio provides a managed Jupyter environment to run this notebook.

#### Step 1: Create an Azure Machine Learning Workspace

1. Go to [Azure Portal](https://portal.azure.com)
2. Click **Create a resource** → Search for **Machine Learning**
3. Click **Create** and fill in the details:
   - **Subscription**: Select your subscription
   - **Resource group**: Create new or select existing
   - **Workspace name**: e.g., `rag-ml-workspace`
   - **Region**: Choose a region (e.g., `East US`)
4. Click **Review + create** → **Create**
5. Wait for deployment to complete

#### Step 2: Launch Azure ML Studio

1. Go to your Machine Learning resource
2. Click **Launch studio** button
3. You'll be redirected to [ml.azure.com](https://ml.azure.com)

---

### 2. Setting Up Compute Instance

A compute instance is a managed cloud VM for running notebooks.

#### Step 1: Create Compute Instance

1. In Azure ML Studio, go to **Compute** in the left sidebar
2. Click the **Compute instances** tab
3. Click **+ New**
4. Configure the compute:
   - **Compute name**: e.g., `rag-compute`
   - **Virtual machine type**: CPU
   - **Virtual machine size**:
     - For development: `Standard_DS3_v2` (4 cores, 14 GB RAM)
     - For production: `Standard_DS4_v2` (8 cores, 28 GB RAM)
5. Click **Create**
6. Wait for the status to show **Running** (takes 3-5 minutes)

#### Step 2: Open Jupyter Environment

1. Once the compute is running, click **JupyterLab** or **Jupyter**
2. Upload the `rag.ipynb` notebook
3. Upload the `.env` file with your credentials

#### Step 3: Configure Auto-Shutdown (Cost Saving)

1. Select your compute instance
2. Click **Edit**
3. Enable **Idle shutdown**
4. Set idle time (e.g., 30 minutes)
5. Click **Update**

---

### 3. Setting Up Azure Blob Storage

Azure Blob Storage will hold your documents (PDFs, DOCX, text files).

#### Step 1: Create Storage Account

1. Go to [Azure Portal](https://portal.azure.com)
2. Click **Create a resource** → Search for **Storage account**
3. Click **Create** and configure:
   - **Subscription**: Select your subscription
   - **Resource group**: Use the same as your ML workspace
   - **Storage account name**: e.g., `ragdocumentstorage` (must be globally unique)
   - **Region**: Same region as your ML workspace
   - **Performance**: Standard
   - **Redundancy**: LRS (Locally-redundant storage) for dev, GRS for production
4. Click **Review + create** → **Create**

#### Step 2: Create a Container

1. Go to your Storage Account
2. In the left sidebar, click **Containers** under Data storage
3. Click **+ Container**
4. Configure:
   - **Name**: e.g., `documents` or `target`
   - **Public access level**: Private (no anonymous access)
5. Click **Create**

#### Step 3: Upload Documents

1. Click on your container
2. Click **Upload**
3. Select your PDF, DOCX, or text files
4. Click **Upload**

Supported file formats:
- `.pdf` - PDF documents
- `.docx` - Microsoft Word documents
- `.txt` - Plain text files

#### Step 4: Get Connection String

1. Go to your Storage Account
2. In the left sidebar, click **Access keys** under Security + networking
3. Click **Show** next to key1
4. Copy the **Connection string**
5. Save this for your `.env` file as `BLOB_CONN_STR`

---

### 4. Setting Up Azure Database for PostgreSQL Flexible Server

PostgreSQL with pgvector extension stores document embeddings for similarity search.

#### Step 1: Create PostgreSQL Flexible Server

1. Go to [Azure Portal](https://portal.azure.com)
2. Click **Create a resource** → Search for **Azure Database for PostgreSQL Flexible Server**
3. Click **Create** and configure:

**Basics tab:**
- **Subscription**: Select your subscription
- **Resource group**: Use the same as your ML workspace
- **Server name**: e.g., `rag-postgres-server` (must be globally unique)
- **Region**: Same region as your ML workspace
- **PostgreSQL version**: 16 (recommended) or 15
- **Workload type**: Development (for testing) or Production
- **Compute + storage**:
  - For dev: `Burstable, B1ms` (1 vCore, 2 GB RAM)
  - For production: `General Purpose, D2s_v3` (2 vCores, 8 GB RAM)

**Authentication tab:**
- **Authentication method**: PostgreSQL authentication only
- **Admin username**: e.g., `pgadmin`
- **Password**: Create a strong password (save this!)

4. Click **Review + create** → **Create**
5. Wait for deployment (takes 5-10 minutes)

#### Step 2: Configure Firewall Rules

1. Go to your PostgreSQL server
2. In the left sidebar, click **Networking** under Settings
3. Under Firewall rules:
   - Check **Allow public access from any Azure service within Azure**
   - Click **+ Add current client IP address** (for local development)
   - For Azure ML: Add the compute instance's IP or allow Azure services
4. Click **Save**

#### Step 3: Enable pgvector Extension

1. In your PostgreSQL server, go to **Server parameters** under Settings
2. Search for `azure.extensions`
3. Add `VECTOR` to the list of allowed extensions
4. Click **Save**
5. Wait for the server to update

#### Step 4: Connect and Create Table

Connect using Azure Cloud Shell, pgAdmin, or any PostgreSQL client:

```bash
# Using psql (replace with your values)
psql "host=your-server.postgres.database.azure.com port=5432 dbname=postgres user=pgadmin password=your-password sslmode=require"
```

Run the following SQL commands:

```sql
-- Enable pgvector extension
CREATE EXTENSION IF NOT EXISTS vector;

-- Create the documents table
CREATE TABLE IF NOT EXISTS "documents-rag-notebook" (
    id SERIAL PRIMARY KEY,
    filename TEXT NOT NULL,
    content TEXT NOT NULL,
    embedding vector(1536)  -- 1536 dimensions for text-embedding-ada-002
);

-- Create index for fast similarity search (run after adding data)
CREATE INDEX IF NOT EXISTS documents_rag_embedding_idx
ON "documents-rag-notebook" USING ivfflat (embedding vector_l2_ops)
WITH (lists = 100);
```

#### Step 5: Get Connection Details

Save these for your `.env` file:
- **PG_HOST**: `your-server.postgres.database.azure.com`
- **PG_DB**: `postgres` (default database)
- **PG_USER**: Your admin username (e.g., `pgadmin`)
- **PG_PASSWORD**: Your admin password
- **PG_PORT**: `5432`

---

### 5. Setting Up Azure OpenAI Service

Azure OpenAI provides the embedding and chat models.

#### Step 1: Create Azure OpenAI Resource

1. Go to [Azure Portal](https://portal.azure.com)
2. Click **Create a resource** → Search for **Azure OpenAI**
3. Click **Create** and configure:
   - **Subscription**: Select your subscription
   - **Resource group**: Use the same as your ML workspace
   - **Region**: Select a region with model availability (e.g., `East US`, `West Europe`)
   - **Name**: e.g., `rag-openai-service`
   - **Pricing tier**: Standard S0
4. Click **Review + create** → **Create**

#### Step 2: Deploy Models

1. Go to your Azure OpenAI resource
2. Click **Go to Azure OpenAI Studio** or visit [ai.azure.com](https://ai.azure.com)
3. Go to **Deployments** → **+ Create new deployment**

Deploy the following models:

**Embedding Model:**
- **Model**: `text-embedding-ada-002`
- **Deployment name**: `text-embedding-ada-002`
- **Tokens per minute**: 120K (adjust based on needs)

**Chat Model:**
- **Model**: `gpt-4.1-mini` or `gpt-4`
- **Deployment name**: `gpt-4.1-mini`
- **Tokens per minute**: 40K (adjust based on needs)

#### Step 3: Get API Credentials

1. Go to your Azure OpenAI resource in Azure Portal
2. In the left sidebar, click **Keys and Endpoint** under Resource Management
3. Copy:
   - **Endpoint**: e.g., `https://your-resource.openai.azure.com/`
   - **Key 1**: Your API key

Save these for your `.env` file:
- **AZURE_OPENAI_ENDPOINT**: The endpoint URL
- **AZURE_OPENAI_API_KEY**: Key 1

---

## Configuration

Create a `.env` file in the project root with the following variables:

```env
# Azure AI Foundry Configuration
FOUNDRY_ENDPOINT=https://your-resource.services.ai.azure.com
FOUNDRY_KEY=your-foundry-api-key

# Azure OpenAI Configuration (for embeddings and chat)
AZURE_OPENAI_ENDPOINT=https://your-resource.openai.azure.com/
AZURE_OPENAI_API_KEY=your-azure-openai-api-key

# Model Deployment Names
EMBED_MODEL_ID=text-embedding-ada-002
CHAT_MODEL_ID=gpt-4.1-mini

# PostgreSQL Database Configuration
PG_HOST=your-server.postgres.database.azure.com
PG_DB=postgres
PG_USER=pgadmin
PG_PASSWORD=your-password
PG_PORT=5432

# Azure Blob Storage Configuration
BLOB_CONN_STR=DefaultEndpointsProtocol=https;AccountName=youraccount;AccountKey=yourkey;EndpointSuffix=core.windows.net
BLOB_CONTAINER=documents
```

### Configuration Reference

| Variable | Description | Example |
|----------|-------------|---------|
| `FOUNDRY_ENDPOINT` | Azure AI Foundry endpoint | `https://your-resource.services.ai.azure.com` |
| `FOUNDRY_KEY` | Azure AI Foundry API key | `your-api-key` |
| `AZURE_OPENAI_ENDPOINT` | Azure OpenAI endpoint | `https://your-resource.openai.azure.com/` |
| `AZURE_OPENAI_API_KEY` | Azure OpenAI API key | `your-api-key` |
| `EMBED_MODEL_ID` | Embedding model deployment name | `text-embedding-ada-002` |
| `CHAT_MODEL_ID` | Chat model deployment name | `gpt-4.1-mini` |
| `PG_HOST` | PostgreSQL host | `your-server.postgres.database.azure.com` |
| `PG_DB` | PostgreSQL database name | `postgres` |
| `PG_USER` | PostgreSQL username | `pgadmin` |
| `PG_PASSWORD` | PostgreSQL password | `your-password` |
| `PG_PORT` | PostgreSQL port | `5432` |
| `BLOB_CONN_STR` | Azure Blob Storage connection string | `DefaultEndpointsProtocol=https;...` |
| `BLOB_CONTAINER` | Blob container name | `documents` |

---

## Running the Notebook

### Option 1: Azure ML Studio (Recommended)

1. Open Azure ML Studio
2. Start your compute instance
3. Open JupyterLab
4. Upload `rag.ipynb` and `.env` files
5. Open the notebook and run all cells

### Option 2: Local Development

1. Clone the repository:
   ```bash
   git clone <repository-url>
   cd rag-pg-vector
   ```

2. Create and activate a virtual environment:
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

4. Configure environment variables:
   ```bash
   cp .env.example .env
   # Edit .env with your credentials
   ```

5. Run Jupyter:
   ```bash
   jupyter notebook rag.ipynb
   ```

---

## Database Schema

This notebook uses the table `documents-rag-notebook` with the following schema:

```sql
CREATE TABLE "documents-rag-notebook" (
    id SERIAL PRIMARY KEY,
    filename TEXT NOT NULL,
    content TEXT NOT NULL,
    embedding vector(1536)
);
```

| Column | Type | Description |
|--------|------|-------------|
| `id` | SERIAL | Auto-incrementing primary key |
| `filename` | TEXT | Source document filename |
| `content` | TEXT | Text chunk content |
| `embedding` | vector(1536) | Embedding vector (1536 dims for ada-002) |

---

## Notebook Walkthrough

### Cell 0: Install Dependencies

```python
%pip install python-dotenv azure-ai-inference azure-storage-blob psycopg2-binary pdfplumber python-docx
```

Installs all required Python packages for the RAG pipeline.

---

### Cell 1: Load Environment Variables

```python
from dotenv import load_dotenv
load_dotenv()
```

Loads credentials from the `.env` file securely.

---

### Cell 2: Configuration Variables

Retrieves all configuration values from environment variables for Azure services.

---

### Cell 3: PostgreSQL Connection

```python
conn = psycopg2.connect(
    host=PG_HOST,
    dbname=PG_DB,
    user=PG_USER,
    password=PG_PASSWORD,
    port=PG_PORT
)
```

Establishes a secure SSL connection to Azure PostgreSQL.

---

### Cell 4: Azure Blob Storage Client

Creates a client to access documents stored in Azure Blob Storage.

---

### Cell 5: Text Extraction Function

Extracts text from PDF, DOCX, and plain text files using `pdfplumber` and `python-docx`.

---

### Cell 6: Azure AI Inference Clients

Initializes Azure AI Foundry clients (alternative SDK approach).

---

### Cell 7: Embedding Function

```python
def get_embedding(text: str):
    # Calls Azure OpenAI to generate 1536-dimensional embedding
```

Converts text to vector embeddings using `text-embedding-ada-002`.

---

### Cell 8: Document Ingestion Pipeline

```python
for blob in container_client.list_blobs():
    # Download → Extract → Chunk → Embed → Store
    cur.execute(
        'INSERT INTO "documents-rag-notebook" (filename, content, embedding) VALUES (%s, %s, %s)',
        (blob.name, chunk, vec)
    )
```

Processes all documents from Blob Storage and stores embeddings in PostgreSQL.

---

### Cell 9: Chat Response Function

Generates grounded responses using Azure OpenAI with retrieved context.

---

### Cell 10: Transaction Management

Handles database transaction rollback for error recovery.

---

### Cell 11: RAG Query Function

```python
def rag_query(query, top_k=5):
    # 1) Generate query embedding
    # 2) Vector similarity search in PostgreSQL
    # 3) Retrieve top-k chunks
    # 4) Generate grounded answer
    cur.execute(
        'SELECT content FROM "documents-rag-notebook" ORDER BY embedding <-> %s::vector LIMIT %s',
        (q_vec_str, top_k)
    )
```

The core RAG function that combines retrieval and generation.

---

## How RAG Works

```
User Query: "What is the recipe for chocolate cake?"
                    │
                    ▼
         ┌──────────────────┐
         │ Generate Query   │
         │ Embedding        │
         └────────┬─────────┘
                  │
                  ▼
         ┌──────────────────┐
         │ Vector Similarity│
         │ Search (pgvector)│
         └────────┬─────────┘
                  │
                  ▼
         ┌──────────────────┐
         │ Retrieved Chunks │
         │ (Top 5 matches)  │
         └────────┬─────────┘
                  │
                  ▼
         ┌──────────────────┐
         │ Construct Prompt │
         │ with Context     │
         └────────┬─────────┘
                  │
                  ▼
         ┌──────────────────┐
         │ LLM Generates    │
         │ Grounded Answer  │
         └────────┬─────────┘
                  │
                  ▼
         Response: "The chocolate cake recipe includes..."
```

---

## Cost Estimation

| Resource | SKU | Estimated Monthly Cost |
|----------|-----|------------------------|
| Azure ML Compute | Standard_DS3_v2 (4 cores) | ~$150 (if running 24/7) |
| PostgreSQL Flexible | Burstable B1ms | ~$15 |
| Azure OpenAI | Standard S0 | Pay per token (~$0.0001/1K tokens) |
| Blob Storage | Standard LRS | ~$0.02/GB |

**Cost-saving tips:**
- Enable auto-shutdown on compute instances
- Use Burstable tier for PostgreSQL in development
- Stop compute when not in use

---

## Best Practices

### Security
- Never commit `.env` files to version control
- Use managed identities in production instead of API keys
- Rotate credentials regularly
- Enable SSL for all database connections
- Use private endpoints for production workloads

### Performance
- Create IVFFlat or HNSW indexes on the embedding column
- Use connection pooling with `psycopg2.pool`
- Cache frequently used embeddings
- Batch process documents for ingestion

### Chunking Strategies
- Consider semantic chunking (by paragraphs, sections)
- Add overlap between chunks to preserve context
- Experiment with different chunk sizes (500-2000 chars)
- Include metadata (page numbers, sections) with chunks

---

## Troubleshooting

### Common Issues

**"Missing required environment variables"**
- Ensure `.env` file exists in the notebook directory
- Check that all variables are defined (no typos)
- In Azure ML, upload the `.env` file to the same folder as the notebook

**"Connection refused" to PostgreSQL**
- Verify firewall rules allow Azure services
- Check that your IP is whitelisted
- Ensure SSL mode is enabled
- Verify the server name is correct

**"Embedding dimension mismatch"**
- Ensure your table uses `vector(1536)` for ada-002
- Different models produce different dimensions

**"Rate limit exceeded"**
- Azure OpenAI has rate limits per deployment
- Implement exponential backoff and retry logic
- Increase your quota in Azure Portal
- Add delays between API calls

**"Extension vector does not exist"**
- Enable VECTOR in server parameters under `azure.extensions`
- Restart the PostgreSQL server
- Run `CREATE EXTENSION vector;` after enabling

---

## Project Structure

```
rag-pg-vector/
├── rag.ipynb              # Main RAG notebook
├── rag_executed.ipynb     # Executed notebook with outputs (gitignored)
├── .env                   # Environment variables (gitignored)
├── .env.example           # Template for environment variables
├── .gitignore             # Git ignore rules
├── requirements.txt       # Python dependencies
├── README.md              # This file
└── article.md             # Technical deep-dive article
```

---

## License

MIT License - See LICENSE file for details.

## Contributing

Contributions are welcome! Please open an issue or submit a pull request.
