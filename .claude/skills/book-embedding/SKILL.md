---
name: book-embedding
description: |
  Automate vector embedding generation for Docusaurus books using OpenAI text-embedding-3-small,
  Qdrant Cloud free tier, and intelligent chunking strategies. Converts MDX/Markdown content
  into searchable vector embeddings with metadata (chapter, section, page numbers). Supports
  incremental updates, batch processing, and text-selection context embeddings. Use this skill
  when preparing a Docusaurus book for RAG chatbot integration, semantic search, or Q&A functionality.
  Optimized for hackathons with 100% FREE infrastructure (Qdrant Cloud: 100K vectors, 1GB storage).
version: "1.0.0"
constitution_alignment: "v4.0.1"
---

# Skill: Book Embedding - Vector Embeddings for Docusaurus Books

**Purpose**: Automate the process of converting Docusaurus books into vector embeddings for RAG chatbot integration.

**Constitution Alignment**: v4.0.1 emphasizing:
- **Principle 1**: Specification Primacy (clear embedding schema)
- **Principle 6**: Minimal Viable Change (incremental embedding updates)
- **Nine Pillars** (Section I): Cloud-Native (Qdrant free tier), AI-First (OpenAI embeddings)

**Status**: Reusable skill for all Docusaurus + RAG projects
**Application**: Any Docusaurus book requiring semantic search, RAG chatbot, or Q&A functionality

---

## Core Principles

### 1. Intelligent Chunking Strategy
❌ **DON'T**: Embed entire documents, use fixed character counts, ignore semantic boundaries
✅ **DO**: Chunk by semantic units (paragraphs, code blocks, sections), overlap chunks for context, preserve metadata

**Why**: Smaller, semantically meaningful chunks = better retrieval accuracy. Overlapping chunks prevent context loss at boundaries.

**Chunking Rules**:
- **Target chunk size**: 300-500 tokens (optimal for text-embedding-3-small)
- **Overlap**: 50 tokens (preserves context between chunks)
- **Semantic boundaries**: Split on headings, paragraphs, code blocks
- **Metadata preservation**: Chapter title, section title, page number, source file path

### 2. Incremental Update Strategy
❌ **DON'T**: Re-embed entire book on every change, delete and recreate all vectors
✅ **DO**: Track file hashes, update only changed files, use upsert operations

**Why**: Embedding 1000s of chunks is slow and expensive. Incremental updates = faster iteration during development.

**Update Detection**:
```python
import hashlib

def get_file_hash(file_path: str) -> str:
    """Generate hash of file content to detect changes"""
    with open(file_path, 'rb') as f:
        return hashlib.sha256(f.read()).hexdigest()

# Track hashes in metadata database
# Only re-embed files with changed hashes
```

### 3. Free Tier Optimization (Hackathon Ready)
❌ **DON'T**: Use paid vector databases, exceed embedding API limits, store redundant data
✅ **DO**: Use Qdrant Cloud free tier (100K vectors), batch API calls, deduplicate content

**Why**: $0/month infrastructure is critical for hackathons. Free tiers are production-ready.

**Cost Optimization**:
- **Qdrant Cloud Free Tier**: 100K vectors, 1GB storage, 1 cluster
- **OpenAI Embeddings**: text-embedding-3-small ($0.02/1M tokens)
- **Typical book**: 50K tokens = **$0.001 cost** (negligible)
- **Batch API calls**: 100 chunks per request (rate limit: 3000 RPM)

---

## Embedding Pipeline Architecture

### Phase 1: Content Extraction
**Input**: Docusaurus project directory (`docs/`, `blog/`)
**Output**: Structured content with metadata

**Extraction Logic**:
```python
import frontmatter
from pathlib import Path

def extract_docusaurus_content(docs_dir: Path) -> list[dict]:
    """Extract all MDX/MD files with frontmatter metadata"""
    documents = []

    for file_path in docs_dir.rglob("*.{md,mdx}"):
        with open(file_path, 'r', encoding='utf-8') as f:
            post = frontmatter.load(f)

            # Extract metadata from frontmatter
            metadata = {
                "title": post.get("title", file_path.stem),
                "sidebar_label": post.get("sidebar_label"),
                "sidebar_position": post.get("sidebar_position"),
                "file_path": str(file_path.relative_to(docs_dir)),
                "source": "docusaurus"
            }

            # Parse chapter/section from file path
            # Example: docs/part1/chapter1/lesson1.md
            parts = file_path.parts
            if len(parts) >= 4:
                metadata["part"] = parts[-3]
                metadata["chapter"] = parts[-2]

            documents.append({
                "content": post.content,
                "metadata": metadata
            })

    return documents
```

### Phase 2: Content Chunking
**Input**: Extracted documents
**Output**: Semantically meaningful chunks with metadata

**Chunking Strategy**:
```python
from langchain.text_splitter import RecursiveCharacterTextSplitter

def chunk_document(content: str, metadata: dict, chunk_size=400, overlap=50) -> list[dict]:
    """Split document into overlapping chunks preserving semantic boundaries"""

    # Configure splitter to respect markdown structure
    splitter = RecursiveCharacterTextSplitter(
        chunk_size=chunk_size,
        chunk_overlap=overlap,
        separators=[
            "\n## ",      # H2 headings (strong semantic boundary)
            "\n### ",     # H3 headings
            "\n\n",       # Paragraph breaks
            "\n",         # Line breaks
            ". ",         # Sentences
            " ",          # Words
            ""            # Characters (fallback)
        ],
        keep_separator=True
    )

    chunks = splitter.split_text(content)

    # Add chunk index to metadata
    return [
        {
            "content": chunk,
            "metadata": {
                **metadata,
                "chunk_index": i,
                "total_chunks": len(chunks)
            }
        }
        for i, chunk in enumerate(chunks)
    ]
```

**Special Handling for Code Blocks**:
```python
import re

def extract_code_blocks(content: str) -> list[dict]:
    """Extract code blocks separately for better embedding"""
    code_block_pattern = r'```(\w+)?\n(.*?)\n```'
    code_blocks = re.findall(code_block_pattern, content, re.DOTALL)

    return [
        {
            "content": f"Code example ({lang}):\n{code}",
            "metadata": {"type": "code", "language": lang}
        }
        for lang, code in code_blocks
    ]
```

### Phase 3: Embedding Generation
**Input**: Chunks with metadata
**Output**: Vector embeddings

**OpenAI Embedding API**:
```python
from openai import OpenAI
import os

client = OpenAI(api_key=os.getenv("OPENAI_API_KEY"))

def generate_embeddings(texts: list[str], model="text-embedding-3-small") -> list[list[float]]:
    """Generate embeddings for batch of texts"""

    # Batch API call (max 100 texts per request)
    response = client.embeddings.create(
        input=texts,
        model=model,
        dimensions=1536  # text-embedding-3-small default
    )

    return [item.embedding for item in response.data]

def batch_embed_chunks(chunks: list[dict], batch_size=100):
    """Process chunks in batches to respect rate limits"""
    embeddings = []

    for i in range(0, len(chunks), batch_size):
        batch = chunks[i:i+batch_size]
        texts = [chunk["content"] for chunk in batch]

        batch_embeddings = generate_embeddings(texts)
        embeddings.extend(batch_embeddings)

        # Rate limit: 3000 RPM for text-embedding-3-small
        # Sleep if needed (unlikely for hackathon-sized books)

    return embeddings
```

### Phase 4: Vector Storage (Qdrant)
**Input**: Embeddings + metadata
**Output**: Searchable vector database

**Qdrant Collection Setup**:
```python
from qdrant_client import QdrantClient
from qdrant_client.models import Distance, VectorParams, PointStruct

def setup_qdrant_collection(
    client: QdrantClient,
    collection_name: str = "docusaurus_book",
    vector_size: int = 1536
):
    """Create Qdrant collection for book embeddings"""

    # Check if collection exists
    collections = client.get_collections().collections
    if collection_name not in [c.name for c in collections]:
        client.create_collection(
            collection_name=collection_name,
            vectors_config=VectorParams(
                size=vector_size,
                distance=Distance.COSINE  # Cosine similarity for semantic search
            )
        )

def upsert_embeddings(
    client: QdrantClient,
    collection_name: str,
    chunks: list[dict],
    embeddings: list[list[float]]
):
    """Insert or update embeddings in Qdrant"""

    points = [
        PointStruct(
            id=i,  # Use file_path hash + chunk_index for stable IDs
            vector=embedding,
            payload={
                "content": chunk["content"],
                **chunk["metadata"]
            }
        )
        for i, (chunk, embedding) in enumerate(zip(chunks, embeddings))
    ]

    # Upsert (insert or update)
    client.upsert(
        collection_name=collection_name,
        points=points
    )
```

---

## Text-Selection Context Embeddings

**Feature**: Users can select text in the Docusaurus book and ask questions about ONLY that text.

**Implementation**:
```python
def create_context_embedding(selected_text: str, surrounding_context: str = ""):
    """
    Create embedding for user-selected text with surrounding context

    Args:
        selected_text: Text highlighted by user
        surrounding_context: 100 chars before/after selection (optional)
    """

    # Combine selection with context for better retrieval
    context = f"{surrounding_context}\n\n[SELECTED]:\n{selected_text}"

    embedding = generate_embeddings([context])[0]

    return {
        "embedding": embedding,
        "metadata": {
            "type": "user_selection",
            "selected_text": selected_text,
            "context": surrounding_context
        }
    }
```

**Frontend Integration** (Docusaurus):
```javascript
// TextSelectionHandler.tsx
import { useState } from 'react';

export function useTextSelection() {
  const [selection, setSelection] = useState(null);

  const handleSelection = () => {
    const selectedText = window.getSelection().toString();
    if (selectedText.length > 10) {
      // Get surrounding context (100 chars before/after)
      const range = window.getSelection().getRangeAt(0);
      const container = range.commonAncestorContainer.parentElement;
      const fullText = container.textContent;

      const startIdx = Math.max(0, range.startOffset - 100);
      const endIdx = Math.min(fullText.length, range.endOffset + 100);
      const context = fullText.slice(startIdx, endIdx);

      setSelection({ text: selectedText, context });
    }
  };

  return { selection, handleSelection };
}
```

---

## Incremental Update System

**Track File Changes**:
```python
import json
from pathlib import Path

def load_file_hashes(hash_file: Path = Path(".embedding_hashes.json")) -> dict:
    """Load previously computed file hashes"""
    if hash_file.exists():
        return json.loads(hash_file.read_text())
    return {}

def save_file_hashes(hashes: dict, hash_file: Path = Path(".embedding_hashes.json")):
    """Save file hashes to track changes"""
    hash_file.write_text(json.dumps(hashes, indent=2))

def get_changed_files(docs_dir: Path) -> list[Path]:
    """Identify files that have changed since last embedding"""
    old_hashes = load_file_hashes()
    new_hashes = {}
    changed_files = []

    for file_path in docs_dir.rglob("*.{md,mdx}"):
        current_hash = get_file_hash(file_path)
        new_hashes[str(file_path)] = current_hash

        if old_hashes.get(str(file_path)) != current_hash:
            changed_files.append(file_path)

    save_file_hashes(new_hashes)
    return changed_files
```

**Update Only Changed Content**:
```python
def incremental_embedding_update(docs_dir: Path, qdrant_client: QdrantClient):
    """Re-embed only changed files"""
    changed_files = get_changed_files(docs_dir)

    if not changed_files:
        print("No changes detected. Embeddings are up to date.")
        return

    print(f"Re-embedding {len(changed_files)} changed files...")

    for file_path in changed_files:
        # Extract content
        documents = extract_docusaurus_content(file_path.parent)

        # Chunk
        all_chunks = []
        for doc in documents:
            chunks = chunk_document(doc["content"], doc["metadata"])
            all_chunks.extend(chunks)

        # Embed
        embeddings = batch_embed_chunks(all_chunks)

        # Upsert to Qdrant (will update existing or insert new)
        upsert_embeddings(qdrant_client, "docusaurus_book", all_chunks, embeddings)

    print("Incremental update complete!")
```

---

## Full Pipeline Script

**Complete end-to-end embedding script**:
```python
#!/usr/bin/env python3
"""
embed_book.py - Generate vector embeddings for Docusaurus book

Usage:
    uv run python embed_book.py --docs-dir ./docs --collection my-book
    uv run python embed_book.py --incremental  # Update only changed files
"""

import argparse
from pathlib import Path
from qdrant_client import QdrantClient
from openai import OpenAI
import os

def main():
    parser = argparse.ArgumentParser(description="Embed Docusaurus book")
    parser.add_argument("--docs-dir", type=Path, default=Path("./docs"))
    parser.add_argument("--collection", type=str, default="docusaurus_book")
    parser.add_argument("--incremental", action="store_true")
    args = parser.parse_args()

    # Initialize clients
    qdrant = QdrantClient(
        url=os.getenv("QDRANT_URL"),
        api_key=os.getenv("QDRANT_API_KEY")
    )
    openai_client = OpenAI(api_key=os.getenv("OPENAI_API_KEY"))

    # Setup collection
    setup_qdrant_collection(qdrant, args.collection)

    # Get files to process
    if args.incremental:
        files = get_changed_files(args.docs_dir)
        print(f"Processing {len(files)} changed files...")
    else:
        files = list(args.docs_dir.rglob("*.md")) + list(args.docs_dir.rglob("*.mdx"))
        print(f"Processing all {len(files)} files...")

    # Extract content
    documents = extract_docusaurus_content(args.docs_dir)

    # Chunk
    all_chunks = []
    for doc in documents:
        chunks = chunk_document(doc["content"], doc["metadata"])
        all_chunks.extend(chunks)

    print(f"Generated {len(all_chunks)} chunks")

    # Embed
    print("Generating embeddings...")
    embeddings = batch_embed_chunks(all_chunks)

    # Store
    print("Storing in Qdrant...")
    upsert_embeddings(qdrant, args.collection, all_chunks, embeddings)

    print(f"✅ Successfully embedded {len(all_chunks)} chunks!")

if __name__ == "__main__":
    main()
```

---

## Environment Setup

**Required Environment Variables**:
```bash
# .env
OPENAI_API_KEY=sk-...                           # OpenAI API key
QDRANT_URL=https://xyz.cloud.qdrant.io          # Qdrant Cloud URL
QDRANT_API_KEY=your-qdrant-key                  # Qdrant API key
```

**Dependencies (UV Package Manager)**:
```toml
# pyproject.toml
[project]
dependencies = [
    "openai>=1.12.0",                # OpenAI embeddings API
    "qdrant-client>=1.7.0",          # Qdrant vector database
    "langchain>=0.1.0",              # Text splitting utilities
    "python-frontmatter>=1.0.0",     # Parse MDX frontmatter
    "tiktoken>=0.5.0",               # Token counting
]
```

**Installation**:
```bash
uv pip install -r requirements.txt
```

---

## Search & Retrieval (RAG Query)

**Semantic Search**:
```python
def search_book(
    query: str,
    qdrant_client: QdrantClient,
    collection_name: str = "docusaurus_book",
    limit: int = 5
) -> list[dict]:
    """
    Search book for relevant chunks

    Args:
        query: User question
        limit: Number of results to return

    Returns:
        List of matching chunks with metadata
    """

    # Generate query embedding
    query_embedding = generate_embeddings([query])[0]

    # Search Qdrant
    results = qdrant_client.search(
        collection_name=collection_name,
        query_vector=query_embedding,
        limit=limit,
        score_threshold=0.7  # Minimum similarity score
    )

    return [
        {
            "content": hit.payload["content"],
            "metadata": {k: v for k, v in hit.payload.items() if k != "content"},
            "score": hit.score
        }
        for hit in results
    ]
```

**Text-Selection RAG**:
```python
def search_in_selection(
    query: str,
    selected_text: str,
    qdrant_client: QdrantClient,
    collection_name: str = "docusaurus_book"
) -> list[dict]:
    """
    Search ONLY within user-selected text context

    This creates a temporary filter to limit search to chunks
    that overlap with the selected text.
    """

    # Generate query embedding
    query_embedding = generate_embeddings([query])[0]

    # Search with filter for selected text
    results = qdrant_client.search(
        collection_name=collection_name,
        query_vector=query_embedding,
        query_filter={
            "must": [
                {
                    "key": "content",
                    "match": {"text": selected_text[:100]}  # Partial match
                }
            ]
        },
        limit=3
    )

    return [
        {
            "content": hit.payload["content"],
            "metadata": {k: v for k, v in hit.payload.items() if k != "content"},
            "score": hit.score
        }
        for hit in results
    ]
```

---

## Monitoring & Debugging

**Check Collection Status**:
```python
def check_collection_stats(qdrant_client: QdrantClient, collection_name: str):
    """Print collection statistics"""
    info = qdrant_client.get_collection(collection_name)

    print(f"Collection: {collection_name}")
    print(f"Vector count: {info.points_count}")
    print(f"Vector size: {info.config.params.vectors.size}")
    print(f"Distance metric: {info.config.params.vectors.distance}")
```

**Test Embedding Quality**:
```python
def test_embedding_quality(qdrant_client: QdrantClient, collection_name: str):
    """Run sample queries to verify embedding quality"""

    test_queries = [
        "How do I install the CLI?",
        "What is spec-driven development?",
        "Explain the RAG chatbot architecture"
    ]

    for query in test_queries:
        print(f"\nQuery: {query}")
        results = search_book(query, qdrant_client, collection_name, limit=3)

        for i, result in enumerate(results, 1):
            print(f"{i}. Score: {result['score']:.3f}")
            print(f"   Chunk: {result['content'][:100]}...")
            print(f"   Metadata: {result['metadata']['title']}")
```

---

## Common Patterns & Anti-Patterns

### ✅ DO: Batch API Calls
```python
# Embed 100 chunks at once (respects rate limits)
embeddings = batch_embed_chunks(chunks, batch_size=100)
```

### ❌ DON'T: Embed One at a Time
```python
# ❌ SLOW: 1000 API calls for 1000 chunks
for chunk in chunks:
    embedding = generate_embeddings([chunk["content"]])[0]
```

### ✅ DO: Use Incremental Updates
```python
# Only re-embed changed files
changed_files = get_changed_files(docs_dir)
incremental_embedding_update(docs_dir, qdrant_client)
```

### ❌ DON'T: Re-embed Everything on Every Change
```python
# ❌ WASTEFUL: Re-embeds entire book (slow + expensive)
embed_all_files(docs_dir)
```

### ✅ DO: Preserve Metadata
```python
# Include chapter, section, file path for better context
metadata = {
    "title": "Chapter 1: Introduction",
    "part": "part1",
    "chapter": "chapter1",
    "file_path": "docs/part1/chapter1/intro.md"
}
```

---

## Quick Start Checklist

**Setup Phase**:
- [ ] Create Qdrant Cloud account (free tier)
- [ ] Get Qdrant cluster URL and API key
- [ ] Get OpenAI API key
- [ ] Add keys to `.env` file
- [ ] Install dependencies (`uv pip install -r requirements.txt`)

**Embedding Phase**:
- [ ] Run `python embed_book.py --docs-dir ./docs`
- [ ] Verify collection created in Qdrant dashboard
- [ ] Check vector count matches expected chunks
- [ ] Test sample queries (`test_embedding_quality()`)

**Integration Phase**:
- [ ] Connect FastAPI RAG endpoint to Qdrant
- [ ] Implement `/api/rag/search` endpoint
- [ ] Add text-selection search endpoint
- [ ] Test end-to-end RAG flow

**Maintenance Phase**:
- [ ] Set up incremental update cron job
- [ ] Monitor Qdrant usage (stay under 100K vectors)
- [ ] Track embedding costs (should be < $0.01/book)

---

## Free Tier Limits & Optimization

**Qdrant Cloud Free Tier**:
- **Vectors**: 100,000 (enough for ~200 chapters)
- **Storage**: 1GB
- **Clusters**: 1
- **Performance**: 10 queries/sec

**Typical Book Metrics**:
- **500-page book**: ~50K tokens
- **Chunks**: ~150 chunks (300-500 tokens each)
- **Embeddings cost**: $0.001 (text-embedding-3-small)
- **Qdrant usage**: 150 vectors (0.15% of free tier)

**Optimization Tips**:
- Deduplicate repeated content (e.g., code examples)
- Use incremental updates (don't re-embed unchanged files)
- Batch API calls (100 chunks per request)
- Set score_threshold=0.7 to filter low-quality matches

---

## Integration with RAG_&_Vector_Database_Skill

This skill complements the `RAG_&_Vector_Database_Skill`:
- **This skill**: Prepares embeddings (offline, one-time)
- **RAG skill**: Queries embeddings (online, real-time)

**Workflow**:
1. Use `book-embedding` skill to generate embeddings (one-time setup)
2. Use `RAG_&_Vector_Database_Skill` to build chatbot (query-time)

---

## Summary

This skill automates vector embedding generation for Docusaurus books:
- **Intelligent chunking**: 300-500 token chunks with overlap
- **Incremental updates**: Re-embed only changed files
- **Free tier**: Qdrant Cloud (100K vectors) + OpenAI ($0.001/book)
- **Text-selection**: Support for context-specific Q&A
- **Batch processing**: 100 chunks per API call

**Use this skill when**: Preparing a Docusaurus book for RAG chatbot integration.

**Success criteria**: All book content embedded in Qdrant, sample queries return relevant chunks, incremental updates working.
