# VoyageAI by MongoDB

On Epsilla Cloud, you can enable VoyageAI by MongoDB integration by providing your VoyageAI by MongoDB API key (we securely manage your keys using AWS KMS):

<figure><img src="../../.gitbook/assets/Screenshot 2024-05-18 at 8.52.45 AM.png" alt=""><figcaption></figcaption></figure>

## Embeddings

Epsilla integrates with VoyageAI by MongoDB with the following embedding models.

### Standard Embedding Models

The current generation is the **voyage-4** series, plus the domain-specific finance and legal models.

| Name                          | Dimensions          | Context | Type     |
| ----------------------------- | ------------------- | ------- | -------- |
| **voyageai/voyage-4-large**   | 1024 (configurable) | 32K     | Standard |
| **voyageai/voyage-4**         | 1024 (configurable) | 32K     | Standard |
| **voyageai/voyage-4-lite**    | 1024 (configurable) | 32K     | Standard |
| **voyageai/voyage-code-4**    | 1024 (configurable) | 32K     | Code     |
| **voyageai/voyage-finance-2** | 1024                | 32K     | Finance  |
| **voyageai/voyage-law-2**     | 1024                | 16K     | Legal    |

{% hint style="info" %}
The **voyage-4** series (**voyage-4-large**, **voyage-4**, **voyage-4-lite**, **voyage-code-4**) supports configurable dimensions: 2048, 1024 (default), 512, and 256. They also support multiple quantization options (int8, uint8, binary, ubinary) for optimized storage and performance. All embeddings created with the 4 series are compatible with each other.
{% endhint %}

{% hint style="info" %}
Legacy models (**voyage-3.5**, **voyage-3.5-lite**, **voyage-3-large**, **voyage-3**, **voyage-3-lite**, **voyage-code-3**, **voyage-2**, **voyage-large-2**, **voyage-code-2**, **voyage-lite-02-instruct**) remain accessible for existing tables, but the newer models are strictly better in quality and latency — prefer the voyage-4 series for new workloads.
{% endhint %}

### Contextualized Embedding Models

Contextualized embeddings capture both local chunk details and global document context for improved retrieval accuracy.

| Name                      | Dimensions          | Features                                   |
| ------------------------- | ------------------- | ------------------------------------------ |
| **voyage-context-4**      | 1024 (configurable) | Context-aware, dimension reduction support |

**Key Features:**
- Captures both local and global context
- Dimension reduction: 256, 512, 1024, 2048
- Output formats: float, int8, uint8, binary, ubinary
- Per-chunk context window: 32,000 tokens; up to 120K total tokens per request with auto-chunking

{% hint style="info" %}
The legacy **voyage-context-3** model remains accessible; **voyage-context-4** is the recommended contextualized model.
{% endhint %}

### Multimodal Embedding Models

Multimodal embeddings support interleaved text and visual content (image/video support requires additional libraries in self-hosted deployments).

| Name                        | Dimensions          | Features                          |
| --------------------------- | ------------------- | --------------------------------- |
| **voyage-multimodal-3.5**   | 1024 (configurable) | Text, image, and video embeddings |

**Key Features:**
- Text, image, and video inputs (video is exclusive to voyage-multimodal-3.5)
- Dimension reduction: 256, 512, 1024, 2048
- Context length: 32,000 tokens

{% hint style="info" %}
The legacy **voyage-multimodal-3** model (text and image only) remains accessible; **voyage-multimodal-3.5** is the recommended multimodal model.
{% endhint %}

## Automatic API Routing

Epsilla automatically routes to the appropriate VoyageAI by MongoDB API based on the model name you specify:

- Models containing `voyage-context` → Contextualized Embeddings API
- Models containing `voyage-multimodal` → Multimodal Embeddings API
- All other models → Standard Embeddings API

**No code changes needed** - just use the model name that fits your use case!

## Usage

For Epsilla open source vector db, you just need to add a header in the data ingestion and semantic search queries [like this](../embeddings.md#voyageai-by-mongodb-embedding).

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

Epsilla routes contextualized models to VoyageAI by MongoDB's `contextualized_embed` API. If you call that API directly with the Voyage SDK, follow the [official specification](https://docs.voyageai.com/docs/contextualized-chunk-embeddings) — the `inputs` parameter accepts `Union[List[List[str]], List[str]]`, so **both input formats are supported**:

```python
import voyageai

vo = voyageai.Client()  # reads VOYAGE_API_KEY from the environment

# Format 1 — List[List[str]]: pre-chunked documents.
# Each inner list holds the chunks of one document.
result = vo.contextualized_embed(
    inputs=[
        ["The garden was blooming.", "Butterflies visited the flowers."],
        ["The library was quiet.", "Old books lined every shelf."],
    ],
    model="voyage-context-4",
    input_type="document",
)

# Format 2 — List[str]: full documents, chunked automatically by Voyage.
result = vo.contextualized_embed(
    inputs=[
        "The garden was blooming. Butterflies visited the flowers.",
        "The library was quiet. Old books lined every shelf.",
    ],
    model="voyage-context-4",
    input_type="document",
    enable_auto_chunking=True,
)
```

### Example: Using Multimodal Embeddings

```python
# Create table with multimodal embeddings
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
