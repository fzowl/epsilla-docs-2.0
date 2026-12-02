# Voyage AI

On Epsilla Cloud, you can enable Voyage AI integration by providing your Voyage AI API key (we securely manage your keys using AWS KMS):

<figure><img src="../../.gitbook/assets/Screenshot 2024-05-18 at 8.52.45 AM.png" alt=""><figcaption></figcaption></figure>

## Embeddings

Epsilla integrates with Voyage AI with the following embedding models:

### Standard Embedding Models

| Name                                 | Dimensions          | Type     |
| ------------------------------------ | ------------------- | -------- |
| **voyageai/voyage-4-large**          | 1024 (configurable) | Standard |
| **voyageai/voyage-4**                | 1024 (configurable) | Standard |
| **voyageai/voyage-4-lite**           | 1024 (configurable) | Standard |
| **voyageai/voyage-code-4**           | 1024 (configurable) | Standard |
| **voyageai/voyage-finance-2**        | 1024                | Standard |
| **voyageai/voyage-law-2**            | 1024                | Standard |
| **voyageai/voyage-3.5**              | 1024 (configurable) | Standard |
| **voyageai/voyage-3.5-lite**         | 1024 (configurable) | Standard |
| **voyageai/voyage-3-large**          | 1024 (configurable) | Standard |
| **voyageai/voyage-code-3**           | 1024 (configurable) | Standard |
| **voyageai/voyage-3**                | 1024                | Standard |
| **voyageai/voyage-3-lite**           | 512                 | Standard |
| **voyageai/voyage-multilingual-2**   | 1024                | Standard |
| **voyageai/voyage-large-2**          | 1536                | Standard |
| **voyageai/voyage-2**                | 1024                | Standard |
| **voyageai/voyage-code-2**           | 1536                | Standard |
| **voyageai/voyage-lite-02-instruct** | 1024                | Standard |

{% hint style="info" %}
The **voyage-4** family (**voyage-4-large**, **voyage-4**, **voyage-4-lite**, **voyage-code-4**) is the current generation and is recommended for new tables. The older models remain available for existing tables.
{% endhint %}

{% hint style="info" %}
**voyage-4-large**, **voyage-4**, **voyage-4-lite**, **voyage-code-4**, **voyage-3-large**, **voyage-3.5**, **voyage-3.5-lite**, and **voyage-code-3** support configurable dimensions: 2048, 1024 (default), 512, and 256. They also support multiple quantization options (int8, uint8, binary, ubinary) for optimized storage and performance.
{% endhint %}

### Contextualized Embedding Models

Contextualized embeddings capture both local chunk details and global document context for improved retrieval accuracy.

| Name                      | Dimensions          | Features                                            |
| ------------------------- | ------------------- | -------------------------------------------------- |
| **voyage-context-4**      | 1024 (configurable) | Current — context-aware, dimension reduction support |
| **voyage-context-3**      | 1024 (configurable) | Legacy — context-aware, dimension reduction support  |

**Key Features:**
- Captures both local and global context
- Dimension reduction: 256, 512, 1024, 2048
- Output formats: float, int8, uint8, binary, ubinary
- Max 1,000 inputs, 120K tokens, 16K chunks per request, 32K tokens per chunk

{% hint style="info" %}
**How Epsilla uses contextualized embeddings.** When Epsilla generates embeddings automatically for a `STRING` field, each input string is embedded as its own independent document — it resolves to exactly one chunk and one vector, so results map one-to-one back to your records. Cross-input contextualization (embedding several inputs together so each one is influenced by the others in the same batch) is intentionally not applied, because the inputs Epsilla batches together are unrelated records rather than chunks of a single document. On the query/retrieval side, inputs are sent with `input_type="query"` and are never auto-chunked.
{% endhint %}

### Multimodal Embedding Models

Multimodal embeddings support text-based content (image support requires additional libraries in self-hosted deployments).

| Name                        | Dimensions          | Features                                       |
| --------------------------- | ------------------- | ---------------------------------------------- |
| **voyage-multimodal-3.5**   | 1024 (configurable) | Current — text embeddings, auto-truncate       |
| **voyage-multimodal-3**     | 1024                | Legacy — text embeddings, auto-truncate        |

**Key Features:**
- Text embeddings within Epsilla (image/video inputs require additional libraries in self-hosted deployments)
- Auto-truncation to context length
- Context length: 32,000 tokens
- Max 1,000 inputs, 320K tokens per request
- **voyage-multimodal-3.5** supports configurable dimensions: 2048, 1024 (default), 512, and 256

## Automatic API Routing

Epsilla automatically routes to the appropriate Voyage AI API based on the model name you specify:

- Models containing `voyage-context` → Contextualized Embeddings API
- Models containing `voyage-multimodal` → Multimodal Embeddings API
- All other models → Standard Embeddings API

**No code changes needed** - just use the model name that fits your use case!

## Usage

For Epsilla open source vector db, you just need to add a header in the data ingestion and semantic search queries [like this](../embeddings.md#voyage-ai-embedding).

Then you can start using the voyageai embedding models during vector table schema creation:

<figure><img src="../../.gitbook/assets/Screenshot 2024-01-31 at 12.10.07 PM.png" alt=""><figcaption></figcaption></figure>

### Example: Complete Workflow with Standard Embeddings

Here's a complete example showing how to create a table, insert documents, and perform semantic search:

{% tabs %}
{% tab title="Python" %}
```python
from pyepsilla import vectordb

# Connect to Epsilla
client = vectordb.Client(
    protocol='http',
    host='localhost',
    port='8888'
)

# Load database
client.load_db(db_name="MyDB", db_path="/tmp/epsilla")
client.use_db(db_name="MyDB")

# Create table with VoyageAI embeddings
status_code, response = client.db.create_table(
    table_name="KnowledgeBase",
    table_fields=[
        {"name": "ID", "dataType": "INT", "primaryKey": True},
        {"name": "Doc", "dataType": "STRING"}
    ],
    indices=[
        {"name": "DocIndex", "field": "Doc", "model": "voyageai/voyage-4"}
    ]
)

# Insert documents (embeddings generated automatically)
status_code, response = client.db.insert(
    table_name="KnowledgeBase",
    records=[
        {"ID": 1, "Doc": "Artificial intelligence is transforming technology."},
        {"ID": 2, "Doc": "Machine learning enables computers to learn from data."},
        {"ID": 3, "Doc": "Neural networks are inspired by biological neurons."}
    ],
    headers={
        "X-VoyageAI-API-Key": "vo-your-api-key-here"
    }
)

# Semantic search
status_code, response = client.db.query(
    table_name="KnowledgeBase",
    query_field="Doc",
    query_text="What is AI?",
    limit=2,
    headers={
        "X-VoyageAI-API-Key": "vo-your-api-key-here"
    }
)

print("Search results:", response)
# Output shows the most semantically similar documents
```
{% endtab %}

{% tab title="JavaScript" %}
```javascript
import { EpsillaDB } from '@epsilla-inc/epsilla-node-client';

// Connect to Epsilla
const client = new EpsillaDB({
  protocol: 'http',
  host: 'localhost',
  port: 8888
});

// Load and use database
await client.loadDB('MyDB', '/tmp/epsilla');
await client.useDB('MyDB');

// Create table with VoyageAI embeddings
await client.createTable('KnowledgeBase',
  [
    {"name": "ID", "dataType": "INT", "primaryKey": true},
    {"name": "Doc", "dataType": "STRING"}
  ],
  [
    {"name": "DocIndex", "field": "Doc", "model": "voyageai/voyage-4"}
  ]
);

// Insert documents (embeddings generated automatically)
await client.insert('KnowledgeBase',
  [
    {"ID": 1, "Doc": "Artificial intelligence is transforming technology."},
    {"ID": 2, "Doc": "Machine learning enables computers to learn from data."},
    {"ID": 3, "Doc": "Neural networks are inspired by biological neurons."}
  ],
  {
    headers: {
      "X-VoyageAI-API-Key": "vo-your-api-key-here"
    }
  }
);

// Semantic search
const results = await client.query('KnowledgeBase', {
  queryField: 'Doc',
  queryText: 'What is AI?',
  limit: 2,
  headers: {
    "X-VoyageAI-API-Key": "vo-your-api-key-here"
  }
});

console.log('Search results:', results);
// Output shows the most semantically similar documents
```
{% endtab %}
{% endtabs %}

### Example: Using Contextualized Embeddings

```python
# Create table with contextualized embeddings
status_code, response = db.create_table(
    table_name="MyContextualTable",
    table_fields=[
        {"name": "ID", "dataType": "INT", "primaryKey": True},
        {"name": "Doc", "dataType": "STRING"}
    ],
    indices=[
        {"name": "Index", "field": "Doc", "model": "voyage-context-4"}
    ]
)
```

### Example: Using Multimodal Embeddings

```python
# Create table with multimodal embeddings (text-only)
status_code, response = db.create_table(
    table_name="MyMultimodalTable",
    table_fields=[
        {"name": "ID", "dataType": "INT", "primaryKey": True},
        {"name": "Doc", "dataType": "STRING"}
    ],
    indices=[
        {"name": "Index", "field": "Doc", "model": "voyage-multimodal-3.5"}
    ]
)
```

## Learn More

- [VoyageAI Contextualized Embeddings Documentation](https://docs.voyageai.com/docs/contextualized-chunk-embeddings)
- [VoyageAI Multimodal Embeddings Documentation](https://docs.voyageai.com/docs/multimodal-embeddings)
- [VoyageAI API Reference](https://docs.voyageai.com/reference)
