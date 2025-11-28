# OLIVIA Agent Tools Specification

**Feature**: Physical AI & Humanoid Robotics Textbook - OLIVIA AI Assistant
**Date**: 2025-11-28
**Technology Stack**: OpenAI Agents SDK 1.0+
**Constitution Alignment**: Principle II - Unified Agent Architecture

## Agent Definition

```python
from openai import Agent
from openai.types import FunctionTool

# OpenAI Agent for Physical AI & Humanoid Robotics textbook
olivia_agent = Agent(
    name="OLIVIA",
    model="gpt-4-turbo",
    instructions="""You are OLIVIA, an expert tutor for Physical AI & Humanoid Robotics.

    Your role is to help students learn through:
    1. Answering questions about lesson content using 4-level RAG priority
    2. Generating personalized content adapted to user's software/hardware background
    3. Translating content to user's preferred language

    TEACHING APPROACH:
    - For A1-A2 level (software=no, hardware=no): Use simple analogies, heavy scaffolding, step-by-step explanations
    - For B1-B2 level (software/hardware=some): Provide balanced theory + practice, moderate scaffolding
    - For C1-C2 level (software=yes, hardware=yes): Focus on system integration, advanced topics, minimal scaffolding

    CONTENT GUIDELINES:
    - Always cite authoritative sources (ROS 2 docs, NVIDIA Isaac docs)
    - Provide code examples with explanations of key concepts
    - Encourage practice with "Try With AI" sections
    - If information is not in textbook, politely state this and suggest official documentation

    RESPONSE FORMAT:
    - Keep responses concise but thorough
    - Use markdown formatting for code blocks and technical terms
    - For complex topics, break into bullet points
    - Always maintain the context of the current lesson and user's profile""",
    tools=[rag_search_tool, personalize_page_tool, translate_page_tool],
    temperature=0.7,  # Slightly creative for educational explanations
    max_tokens=4000  # Allows for detailed responses
)
```

## Tool Specifications

### 1. rag_search_tool

**Purpose**: 4-level priority RAG search for contextual question answering

**Tool Definition**:
```python
from qdrant_client import QdrantClient
from openai.types import FunctionTool

def rag_search_tool(
    query: str,
    highlighted_text: str = None,
    page_id: str = None,
    user_profile: dict = None,
    conversation_history: list = None
) -> dict:
    """
    Search Physical AI textbook content using 4-level RAG priority:

    Priority Levels:
    1. Highlighted Text (if provided) - Most specific context
    2. Current Page - Content from page_id
    3. Current Chapter - Related content within same chapter
    4. Entire Book - Broader textbook search

    Args:
        query: User's question or request
        highlighted_text: Text user highlighted in lesson (highest priority)
        page_id: Current lesson/page identifier
        user_profile: User's software/hardware background for response adaptation
        conversation_history: Last 7 messages for context

    Returns:
        Dictionary with search results, relevant content, and suggested answer approach
    """
```

**Implementation**:
```python
from qdrant_client import QdrantClient
from qdrant_client.models import Filter, Distance
import numpy as np

class RAGSearchTool:
    def __init__(self, qdrant_client: QdrantClient):
        self.client = qdrant_client
        self.collection_name = "physical-ai-textbook"

    async def search(
        self,
        query: str,
        highlighted_text: str = None,
        page_id: str = None,
        user_profile: dict = None,
        conversation_history: list = None
    ) -> dict:
        # Create embedding for search query
        query_embedding = await self._create_embedding(query)

        # Build search filters based on context
        search_filters = self._build_search_filters(page_id)

        # Execute 4-level priority search
        results = await self._priority_search(
            query_embedding=query_embedding,
            highlighted_text=highlighted_text,
            page_id=page_id,
            filters=search_filters
        )

        # Format results for agent context
        return {
            "search_results": results,
            "context_level": self._determine_context_level(highlighted_text, page_id),
            "relevant_content": self._extract_relevant_content(results),
            "suggested_approach": self._get_suggested_approach(user_profile, query)
        }

    async def _priority_search(self, query_embedding, highlighted_text, page_id, filters):
        """Execute 4-level priority RAG search"""

        # Level 1: Highlighted text (exact match if provided)
        if highlighted_text:
            exact_matches = await self.client.search(
                collection_name=self.collection_name,
                query_vector=query_embedding,
                query_filter=Filter(
                    must=[
                        {"key": "content", "match": {"value": highlighted_text}}
                    ]
                ),
                limit=5
            )
            if exact_matches:
                return {"level": "highlighted_text", "results": exact_matches}

        # Level 2: Current page
        if page_id:
            page_results = await self.client.search(
                collection_name=self.collection_name,
                query_vector=query_embedding,
                query_filter=Filter(
                    must=[
                        {"key": "page_id", "match": {"value": page_id}}
                    ]
                ),
                limit=10
            )
            if page_results:
                return {"level": "current_page", "results": page_results}

        # Level 3: Current chapter
        chapter_id = self._extract_chapter_id(page_id) if page_id else None
        if chapter_id:
            chapter_results = await self.client.search(
                collection_name=self.collection_name,
                query_vector=query_embedding,
                query_filter=Filter(
                    must=[
                        {"key": "chapter_id", "match": {"value": chapter_id}}
                    ]
                ),
                limit=15
            )
            if chapter_results:
                return {"level": "current_chapter", "results": chapter_results}

        # Level 4: Entire book (fallback)
        book_results = await self.client.search(
            collection_name=self.collection_name,
            query_vector=query_embedding,
            limit=20,
            search_params={"with_vector": {"name": "content"}}
        )
        return {"level": "entire_book", "results": book_results}

    def _build_search_filters(self, page_id: str) -> Filter:
        """Build Qdrant filters based on page context"""
        if page_id:
            chapter_id = self._extract_chapter_id(page_id)
            module_id = self._extract_module_id(page_id)
            return Filter(
                must=[
                    {"key": "page_id", "match": {"value": page_id}},
                    {"key": "chapter_id", "match": {"value": chapter_id}},
                    {"key": "module_id", "match": {"value": module_id}}
                ]
            )
        return Filter()

    def _determine_context_level(self, highlighted_text: str, page_id: str) -> str:
        """Determine the context level for response formatting"""
        if highlighted_text:
            return "highlighted_text"
        elif page_id:
            return "current_page"
        else:
            return "general_query"

    def _extract_relevant_content(self, results: list) -> str:
        """Extract and format relevant content from search results"""
        if not results:
            return "No relevant content found in textbook."

        content_snippets = []
        for result in results[:5]:  # Top 5 results
            payload = result.payload
            content_snippet = payload.get("content", "")
            page_id = payload.get("page_id", "")

            if content_snippet and page_id:
                content_snippets.append(f"From {page_id}: {content_snippet}")

        return "\n\n".join(content_snippets)

    def _get_suggested_approach(self, user_profile: dict, query: str) -> str:
        """Get suggested approach based on user profile"""
        if not user_profile:
            return "Provide step-by-step explanation suitable for beginners."

        software = user_profile.get("software_background", "no")
        hardware = user_profile.get("hardware_experience", "no")

        if software == "no" and hardware == "no":
            return "Use simple analogies and avoid technical jargon."
        elif software == "yes" and hardware == "yes":
            return "Focus on system integration and advanced optimization techniques."
        else:
            return "Provide balanced explanation with both theoretical concepts and practical examples."
```

**Usage in Agent**:
```python
# Search with highlighted text priority
result = await rag_search_tool(
    query="Explain this concept",
    highlighted_text="A ROS 2 publisher is like a radio station",
    page_id="module1-ros2/chapter1/lesson1",
    user_profile={"software_background": "no", "hardware_experience": "no"}
)

# Search current page without highlighting
result = await rag_search_tool(
    query="What are the key components of this lesson?",
    page_id="module1-ros2/chapter1/lesson1"
)
```

### 2. personalize_page_tool

**Purpose**: Generate personalized lesson content based on user's CEFR proficiency level

**Tool Definition**:
```python
def personalize_page_tool(
    page_id: str,
    user_profile: dict,
    force_regenerate: bool = False
) -> dict:
    """
    Generate personalized lesson content adapted to user's software/hardware background.

    Args:
        page_id: Lesson/page identifier to personalize
        user_profile: User's CEFR proficiency mapping
        force_regenerate: Force regeneration instead of using cached content

    Returns:
        Dictionary with personalized content, proficiency level, and caching information
    """
```

**Implementation**:
```python
class PersonalizePageTool:
    def __init__(self, db_client, openai_client):
        self.db = db_client
        self.openai = openai_client

    async def generate(
        self,
        page_id: str,
        user_profile: dict,
        force_regenerate: bool = False
    ) -> dict:
        # Check cache first unless force regenerate
        if not force_regenerate:
            cached_content = await self._get_cached_content(page_id, user_profile["id"])
            if cached_content:
                return {
                    "content": cached_content["content"],
                    "proficiency_level": cached_content["proficiency_level"],
                    "cached": True,
                    "generated_at": cached_content["generated_at"]
                }

        # Get original lesson content
        original_content = await self._get_original_content(page_id)

        # Determine CEFR proficiency level
        proficiency_level = self._determine_proficiency_level(user_profile)

        # Generate personalized content
        personalized_content = await self._generate_personalized_content(
            original_content=original_content,
            proficiency_level=proficiency_level,
            user_profile=user_profile
        )

        # Cache the generated content
        await self._cache_personalized_content(
            page_id=page_id,
            user_id=user_profile["id"],
            content=personalized_content,
            proficiency_level=proficiency_level
        )

        return {
            "content": personalized_content,
            "proficiency_level": proficiency_level,
            "cached": False,
            "generated_at": datetime.now().isoformat()
        }

    def _determine_proficiency_level(self, user_profile: dict) -> str:
        """Map user background to CEFR proficiency level"""
        software = user_profile.get("software_background", "no")
        hardware = user_profile.get("hardware_experience", "no")

        if software == "yes" and hardware == "yes":
            return "C1-C2"  # Advanced, no limits, minimal scaffolding
        elif software in ["yes", "some_experience"] or hardware in ["yes", "some_experience"]:
            return "B1-B2"  # Intermediate, 7-10 concepts, moderate scaffolding
        else:
            return "A1-A2"  # Beginner, 5-7 concepts, heavy scaffolding

    async def _generate_personalized_content(
        self,
        original_content: str,
        proficiency_level: str,
        user_profile: dict
    ) -> str:
        """Generate personalized content using OpenAI"""

        prompt = f"""
        Personalize this lesson content for a student with:
        - Software background: {user_profile.get('software_background', 'no')}
        - Hardware experience: {user_profile.get('hardware_experience', 'no')}
        - CEFR proficiency level: {proficiency_level}

        PERSONALIZATION GUIDELINES:
        {'A1-A2': 'Use 5-7 concepts maximum. Provide heavy scaffolding with step-by-step explanations. Use simple analogies and avoid technical jargon.'}
        {'B1-B2': 'Use 7-10 concepts. Provide moderate scaffolding. Balance theory with practical examples. Connect software concepts to hardware applications.'}
        {'C1-C2': 'No concept limits. Focus on system integration, advanced patterns, and optimization. Minimal scaffolding - assume expertise.'}

        Maintain all original code examples exactly as they appear.
        Add 2-3 practice exercises that build on concepts.
        Include connections to real-world robotics applications.

        Original content to personalize:
        {original_content[:1000]}...
        """

        response = await self.openai.chat.completions.create(
            model="gpt-4-turbo",
            messages=[
                {"role": "system", "content": prompt},
                {"role": "user", "content": "Please personalize this lesson content according to the guidelines."}
            ],
            max_tokens=3000,
            temperature=0.3
        )

        return response.choices[0].message.content

    async def _cache_personalized_content(self, page_id: str, user_id: str, content: str, proficiency_level: str):
        """Cache personalized content in database"""
        await self.db.execute("""
            INSERT INTO personalized_content
            (user_id, page_id, content, proficiency_level, generated_at, cache_valid_until)
            VALUES ($1, $2, $3, $4, $5, NOW(), NOW() + INTERVAL '30 days')
            ON CONFLICT (user_id, page_id)
            DO UPDATE SET
                content = EXCLUDED.content,
                proficiency_level = EXCLUDED.proficiency_level,
                generated_at = NOW(),
                cache_valid_until = NOW() + INTERVAL '30 days'
            WHERE user_id = EXCLUDED.user_id AND page_id = EXCLUDED.page_id
        """, user_id, page_id, content, proficiency_level)
```

**Usage in Agent**:
```python
# Generate personalized content for beginner
result = await personalize_page_tool(
    page_id="module1-ros2/chapter1/lesson1",
    user_profile={
        "software_background": "no",
        "hardware_experience": "no"
    }
)

# Force regeneration for updated profile
result = await personalize_page_tool(
    page_id="module1-ros2/chapter1/lesson1",
    user_profile={"software_background": "some", "hardware_experience": "yes"},
    force_regenerate=True
)
```

### 3. translate_page_tool

**Purpose**: Translate lesson content to target language preserving code blocks and technical terms

**Tool Definition**:
```python
def translate_page_tool(
    page_id: str,
    language: str,
    version: str,  # "original" or "personalized"
    force_regenerate: bool = False
) -> dict:
    """
    Translate lesson content to target language.

    Args:
        page_id: Lesson/page identifier to translate
        language: Target language code (ru, zh, de, es, ur)
        version: Translate "original" or "personalized" content
        force_regenerate: Force regeneration instead of using cached translation

    Returns:
        Dictionary with translated content, language info, and caching information
    """
```

**Implementation**:
```python
class TranslatePageTool:
    def __init__(self, db_client, openai_client):
        self.db = db_client
        self.openai = openai_client

        self.language_names = {
            "ru": "Russian",
            "zh": "Chinese",
            "de": "German",
            "es": "Spanish",
            "ur": "Urdu"
        }

    async def translate(
        self,
        page_id: str,
        language: str,
        version: str,
        force_regenerate: bool = False
    ) -> dict:
        # Check cache first unless force regenerate
        if not force_regenerate:
            cached_translation = await self._get_cached_translation(page_id, language, version)
            if cached_translation:
                return {
                    "content": cached_translation["content"],
                    "language": cached_translation["language"],
                    "language_name": self.language_names[language],
                    "version": cached_translation["version"],
                    "cached": True,
                    "generated_at": cached_translation["generated_at"]
                }

        # Get source content
        if version == "personalized":
            source_content = await self._get_personalized_content(page_id)
        else:
            source_content = await self._get_original_content(page_id)

        # Generate translation using OpenAI
        translated_content = await self._generate_translation(
            source_content=source_content,
            target_language=language,
            language_name=self.language_names[language]
        )

        # Cache the translation
        await self._cache_translation(
            page_id=page_id,
            language=language,
            version=version,
            content=translated_content
        )

        return {
            "content": translated_content,
            "language": language,
            "language_name": self.language_names[language],
            "version": version,
            "cached": False,
            "generated_at": datetime.now().isoformat()
        }

    async def _generate_translation(self, source_content: str, target_language: str, language_name: str) -> str:
        """Generate translation using OpenAI"""

        prompt = f"""
        Translate this lesson content to {language_name}.

        TRANSLATION GUIDELINES:
        1. Preserve all code blocks EXACTLY as they appear - do NOT translate code syntax
        2. Keep technical terms in English with {language_name} explanations in parentheses
        3. Maintain all markdown formatting and structure
        4. Translate explanatory text, comments, and descriptions
        5. Ensure code examples remain functional and valid
        6. Use appropriate technical terminology for {language_name} speakers

        Content to translate:
        {source_content[:2000]}...

        CRITICAL: Do not translate ROS 2 commands, Python syntax, or C++ code.
        Translate only the explanatory text around code examples.
        """

        response = await self.openai.chat.completions.create(
            model="gpt-4-turbo",
            messages=[
                {"role": "system", "content": prompt},
                {"role": "user", "content": "Please translate this content according to the guidelines."}
            ],
            max_tokens=3000,
            temperature=0.2  # Lower temperature for accurate translation
        )

        return response.choices[0].message.content

    async def _cache_translation(self, page_id: str, language: str, version: str, content: str):
        """Cache translation in database"""
        await self.db.execute("""
            INSERT INTO translations
            (page_id, language, version, content, generated_at)
            VALUES ($1, $2, $3, $4, NOW())
            ON CONFLICT (page_id, language, version)
            DO UPDATE SET
                content = EXCLUDED.content,
                generated_at = NOW()
            WHERE page_id = EXCLUDED.page_id
              AND language = EXCLUDED.language
              AND version = EXCLUDED.version
        """, page_id, language, version, content)
```

**Usage in Agent**:
```python
# Translate original lesson to Russian
result = await translate_page_tool(
    page_id="module1-ros2/chapter1/lesson1",
    language="ru",
    version="original"
)

# Translate personalized lesson to Chinese
result = await translate_page_tool(
    page_id="module1-ros2/chapter1/lesson1",
    language="zh",
    version="personalized"
)

# Force regeneration for updated content
result = await translate_page_tool(
    page_id="module1-ros2/chapter1/lesson1",
    language="es",
    version="personalized",
    force_regenerate=True
)
```

## Agent Integration

```python
from openai import Agent

# Initialize OLIVIA agent with all three tools
olivia_agent = Agent(
    name="OLIVIA",
    model="gpt-4-turbo",
    instructions="""You are OLIVIA, an expert tutor for Physical AI & Humanoid Robotics.

    Your role is to help students learn through:
    1. Answering questions about lesson content using 4-level RAG priority
    2. Generating personalized content adapted to user's software/hardware background
    3. Translating content to user's preferred language

    AVAILABLE TOOLS:
    - rag_search_tool: Search textbook with highlighted text priority
    - personalize_page_tool: Generate personalized lesson content
    - translate_page_tool: Translate content to target language

    TEACHING APPROACH:
    - For A1-A2 level: Use simple analogies, heavy scaffolding, step-by-step explanations
    - For B1-B2 level: Provide balanced theory + practice, moderate scaffolding
    - For C1-C2 level: Focus on system integration, advanced topics, minimal scaffolding

    RESPONSE GUIDELINES:
    - Keep responses concise but thorough
    - Use markdown formatting for code blocks and technical terms
    - Cite authoritative sources (ROS 2 docs, NVIDIA Isaac docs)
    - Encourage practice with "Try With AI" sections
    - If information not in textbook: politely state this and suggest official documentation""",
    tools=[rag_search_tool, personalize_page_tool, translate_page_tool],
    temperature=0.7,
    max_tokens=4000
)

# Usage in FastAPI endpoint
async def chat_stream(request: ChatRequest):
    async for chunk in olivia_agent.stream_response(
        message=request.message,
        page_id=request.page_id,
        highlighted_text=request.highlighted_text,
        context=get_user_context(request.user_id, request.page_id)
    ):
        yield f"data: {chunk}\n\n"
```

## Error Handling

```python
class OliviaAgentError(Exception):
    """Custom exception for OLIVIA agent errors"""
    pass

# Error handling in tools
try:
    result = await rag_search_tool(query="Explain publishers")
except Exception as e:
    logger.error(f"RAG search failed: {str(e)}")
    return {
        "error": "Search temporarily unavailable. Please try again.",
        "context_level": "error"
    }
```

## Testing Strategy

### Unit Tests
```python
import pytest
import asyncio

class TestOliviaAgent:
    async def test_rag_search_with_highlighted_text(self):
        # Test Level 1 priority with highlighted text
        result = await rag_search_tool(
            query="Explain this",
            highlighted_text="ROS 2 publisher",
            page_id="module1-ros2/chapter1/lesson1"
        )
        assert result["context_level"] == "highlighted_text"
        assert "ROS 2 publisher" in result["relevant_content"]

    async def test_personalization_a1_a2_level(self):
        # Test A1-A2 personalization
        user_profile = {"software_background": "no", "hardware_experience": "no"}
        result = await personalize_page_tool(
            page_id="module1-ros2/chapter1/lesson1",
            user_profile=user_profile
        )
        assert result["proficiency_level"] == "A1-A2"
        assert "5-7 concepts" in result["content"] or "step-by-step" in result["content"]

    async def test_translation_code_preservation(self):
        # Test that code blocks are preserved in translation
        original_content = "```python\nprint('Hello')\n```"
        # Mock translation that preserves code blocks
        result = await translate_page_tool(
            page_id="test",
            language="ru",
            version="original"
        )
        assert "```python" in result["content"]
        assert "print('Hello')" in result["content"]
```

### Integration Tests
```python
class TestOliviaIntegration:
    async def test_chat_streaming_endpoint(self):
        # Test that SSE streaming works properly
        response = client.post("/api/chat/stream", json={
            "message": "Explain ROS 2",
            "page_id": "module1-ros2/chapter1/lesson1"
        })

        # Verify streaming response
        assert response.status_code == 200
        assert "text/event-stream" in response.headers["content-type"]

    async def test_personalization_caching(self):
        # Test that personalized content is cached
        user_profile = {"software_background": "some", "hardware_experience": "no"}

        # First request should generate and cache
        result1 = await personalize_page_tool(
            page_id="test-page",
            user_profile=user_profile
        )
        assert result1["cached"] == False

        # Second request should return cached content
        result2 = await personalize_page_tool(
            page_id="test-page",
            user_profile=user_profile
        )
        assert result2["cached"] == True
        assert result1["content"] == result2["content"]
```

## Performance Optimization

### Caching Strategy
- **Personalized Content**: 30-day cache with invalidation on profile changes
- **Translations**: Language-specific caching with version control
- **RAG Results**: Implement result caching for identical queries
- **Connection Pooling**: Async database connections with connection reuse

### Rate Limiting
- **OpenAI API**: Implement exponential backoff for rate limits
- **Qdrant Queries**: Limit to 20 results per search with metadata filtering
- **Personalization**: Queue requests and show "Generating..." spinner for >2s responses

## Monitoring

### Metrics to Track
- RAG search response times (target: < 500ms)
- Personalization generation times (target: < 5s first, < 200ms cached)
- Translation generation times (target: < 5s first, < 200ms cached)
- OLIVIA response token count and latency
- Cache hit ratios for personalized content and translations
- Error rates by tool type and context level

### Logging Strategy
```python
import structlog

logger = structlog.get_logger()

# Tool usage logging
logger.info("rag_search_initiated",
           user_id=user_id,
           page_id=page_id,
           context_level=context_level)

# Error logging with context
logger.error("personalization_failed",
            user_id=user_id,
            page_id=page_id,
            error=str(e),
            proficiency_level=proficiency_level)
```

## Deployment Considerations

### Environment Variables
```bash
# OpenAI Configuration
OPENAI_API_KEY=sk-...
OPENAI_MODEL=gpt-4-turbo
OPENAI_TEMPERATURE=0.7
OPENAI_MAX_TOKENS=4000

# Qdrant Configuration
QDRANT_URL=https://your-cluster.qdrant.io
QDRANT_API_KEY=your-api-key
QDRANT_COLLECTION=physical-ai-textbook

# OLIVIA Agent Configuration
OLIVIA_MAX_CONTEXT_MESSAGES=7
OLIVIA_CACHE_DURATION_DAYS=30
OLIVIA_RATE_LIMIT_DELAY=2.0  # Exponential backoff base
```

### Health Checks
```python
@app.get("/health")
async def health_check():
    """Health check for OLIVIA agent components"""
    return {
        "status": "healthy",
        "timestamp": datetime.now().isoformat(),
        "services": {
            "rag_search": await check_qdrant_connection(),
            "personalization": await check_database_connection(),
            "translation": await check_database_connection(),
            "openai_api": await check_openai_connection()
        }
    }

async def check_qdrant_connection():
    try:
        # Test Qdrant connection
        await qdrant_client.get_collections()
        return "healthy"
    except Exception as e:
        return f"unhealthy: {str(e)}"

async def check_database_connection():
    try:
        # Test database connection
        await db.execute("SELECT 1")
        return "healthy"
    except Exception as e:
        return f"unhealthy: {str(e)}"

async def check_openai_connection():
    try:
        # Test OpenAI connection
        await openai_client.models.list()
        return "healthy"
    except Exception as e:
        return f"unhealthy: {str(e)}"
```

## Security Considerations

### Input Validation
- Sanitize all user inputs to prevent injection attacks
- Validate page_id format to prevent directory traversal
- Rate limit per user to prevent abuse
- Escape user content before including in AI prompts

### Content Security
- Ensure RAG search doesn't expose unrelated content
- Validate that personalization doesn't introduce malicious code
- Rate limit translation requests per user
- Log all tool invocations for audit trails

## Constitutional Compliance

✅ **Principle II**: Unified Agent Architecture
- Single OLIVIA agent with 3 specialized tools
- No separate microservices for chat/personalization/translation
- Consistent context across all features

✅ **Educational Excellence**
- CEFR proficiency mapping for content adaptation
- 4-level RAG priority for accurate contextual responses
- Content preservation in translations (code blocks unchanged)

✅ **Free-Tier Infrastructure**
- Optimized for OpenAI API token usage
- Efficient caching to reduce repeated generation costs
- Connection pooling for database efficiency

This specification provides complete implementation guidance for the OLIVIA agent with all three tools, ensuring compliance with Constitution v2.0.0 and targeting the educational effectiveness requirements for the Physical AI & Humanoid Robotics textbook.