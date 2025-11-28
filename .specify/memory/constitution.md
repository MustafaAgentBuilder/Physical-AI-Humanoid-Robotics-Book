# Physical AI & Humanoid Robotics Textbook Constitution

<!--
SYNC IMPACT REPORT (Constitution v2.0.0)
==================================================
Version Change: 1.0.0 → 2.0.0 (MAJOR - Breaking changes)
Rationale: Integrated panaversity's proven pedagogical framework and clarified unified agent architecture

Modified Principles:
- Principle II: Clarified UNIFIED AGENT architecture (one OpenAI agent handles chat, personalization, translation)
- Principle V: Updated UI pattern to tabs on same URL (not separate pages/buttons)
- Principle VII: Added super-orchestra, summary-generator, quiz-generator, relay handoff pattern

Added Sections:
- Principle 0: Specification Primacy (from panaversity - show WHAT before HOW)
- 4-Layer Pedagogical Framework (Manual → AI Collaboration → Intelligence Design → Spec-Driven)
- Progressive Complexity with CEFR levels (A1-A2, B1-B2, C1-C2)
- Lesson Ending Protocol ("Try With AI" only - forbidden: "What's Next", "Summary", etc.)
- Quiz Requirements (chapter-end assessments using quiz-generator skill)
- Factual Accuracy Standards (tested code + cited claims - ZERO hallucinations)
- Agent Coordination Model (relay handoff: super-orchestra → chapter-planner → content-implementer → validator)

Breaking Changes:
- UI pattern: Buttons → Tabs (FULL LESSON / SUMMARY / PERSONALIZED / TRANSLATE on same URL)
- Agent architecture: Multiple microservices → ONE unified OpenAI agent (simpler deployment)
- Lesson endings: Unrestricted → ONLY "Try With AI" permitted (no "What's Next", "Key Takeaways", etc.)
- Quiz: Optional → MANDATORY at every chapter end
- Code validation: Lenient → STRICT (must have test logs showing code works)
- Citations: Optional → MANDATORY (all claims must cite authoritative sources)

Templates Requiring Updates:
⚠️ .specify/templates/spec-template.md - MUST add 4-layer pedagogical progression
⚠️ .specify/templates/plan-template.md - MUST add relay handoff agent coordination
⚠️ .specify/templates/tasks-template.md - MUST add quiz + summary generation tasks
✅ .specify/templates/phr-template.prompt.md - No changes needed
✅ .specify/templates/adr-template.md - No changes needed

Follow-up TODOs:
- Update CLAUDE.md with unified agent architecture + tab-based UI
- Implement 4-tab system (FULL LESSON / SUMMARY / PERSONALIZED / TRANSLATE)
- Integrate summary-generator skill for parallel summary creation
- Integrate quiz-generator skill for chapter-end assessments
- Build unified OpenAI agent with 3 tools (RAG, personalize, translate)

Date Updated: 2025-11-28
Author: AI Assistant (Claude Code)
Influenced By: Panaversity AI-Native Software Development Book Constitution v6.0.1
Reference: https://github.com/panaversity/ai-native-software-development/tree/main/.specify
-->

---

## Executive Summary

This constitution provides **reasoning frameworks for educational content governance**. It activates decision-making mode in AI agents rather than prediction mode.

**Core Philosophy**: Book FIRST → Features SECOND → Deployment THIRD

**Key Shift from Industry Standards**: We prioritize specification-first teaching, factual accuracy with citations, and agentic architecture (OpenAI Agents SDK) over static APIs.

---

## Core Principles

### 0. Specification Primacy (Panaversity Framework)

**Show specifications BEFORE implementation. Students must understand WHAT before seeing HOW.**

MUST requirements:
- Every feature/lesson MUST have specification written FIRST
- Specifications reviewed and approved BEFORE any code is written
- Ask decision framework: **"Does the student know WHAT before seeing HOW?"**
- Code examples serve as **implementation evidence** of specifications, not standalone content
- All architectural decisions documented in ADRs before implementation begins

**Rationale** (from panaversity): Students must build mental models of requirements before evaluating implementation quality. Seeing code first creates "solution bias" where learners judge quality without understanding the problem space. Specification-first teaching ensures comprehension precedes implementation.

---

### I. Educational Excellence First

**Content must prioritize technical accuracy and pedagogical effectiveness for Physical AI & Humanoid Robotics.**

MUST requirements:
- **Course Topic**: 13-week Physical AI & Humanoid Robotics curriculum
  - Module 1 (Weeks 1-5): ROS 2 Fundamentals
  - Module 2 (Weeks 6-7): Gazebo & Unity Simulation
  - Module 3 (Weeks 8-10): NVIDIA Isaac Platform
  - Module 4 (Weeks 11-13): Vision-Language-Action (VLA) & Conversational Robotics
- All content technically accurate and verifiable (ROS 2, URDF, Isaac SDK APIs)
- Target audience: Learners with varying **software/hardware backgrounds** (not programming/AI)
- Each lesson MUST support **4 content views**: FULL LESSON, SUMMARY, PERSONALIZED, TRANSLATE
- Multi-language support MANDATORY (Russian, Chinese, German, Spanish, Urdu)
- Accessibility compliance: WCAG 2.1 AA minimum
- Hardware requirements documented (RTX 4070 Ti+, Jetson Orin, RealSense cameras)

**Capstone Project**: Autonomous humanoid robot that:
1. Receives voice command (OpenAI Whisper)
2. Plans path (Nav2 with LLM reasoning)
3. Navigates obstacles (Isaac ROS VSLAM)
4. Identifies object (computer vision)
5. Manipulates object (ROS 2 control)

**Rationale**: Physical AI education demands hands-on simulation and real robot experience. Students need both theoretical understanding (specifications) and practical skills (tested code examples). Multi-language support enables global accessibility.

---

### II. Unified Agent Architecture (OLIVIA)

**ONE OpenAI agent handles ALL intelligent features: chat, personalization, and translation.**

MUST requirements:
- **Single agent implementation** using **OpenAI Agents SDK** (NOT separate microservices, NOT static API)
- **Agentic architecture**: Agent reasons about context, chooses tools dynamically, maintains conversation state

**Agent Tools** (3 total):
1. **rag_search_tool**: 4-level RAG priority
   - Level 1: Highlighted text (if user selected text)
   - Level 2: Current page content
   - Level 3: Current chapter content
   - Level 4: Entire book corpus (Qdrant Cloud)
2. **personalize_page_tool**: Generates personalized version
   - Uses signup context (software/hardware background from Better Auth)
   - Caches personalized content per user per page in Neon Postgres
   - Regenerates if user changes signup answers in settings
3. **translate_page_tool**: Translates content on-demand
   - Asks user: **"Translate Original or Personalized version?"**
   - User selects language (Russian, Chinese, German, Spanish, Urdu)
   - Caches translations per page per language per version in Neon Postgres

**Sidebar Chat (OLIVIA)**: ChatKit widget on every page
- Text-selection Q&A: Highlight text → Ask question → Get contextual answer
- Conversation memory: Last 7 messages prioritized, full history in Neon Postgres
- Streaming responses via SSE (Server-Sent Events)
- Adaptive teaching: Detects confusion (3+ questions same topic), adjusts teaching pace

**Architecture Code**:
```python
from openai import Agent

# ONE unified agent with 3 tools
agent = Agent(
    name="OLIVIA",
    model="gpt-4-turbo",
    instructions="""You are OLIVIA, an expert tutor for Physical AI & Humanoid Robotics.

    Use rag_search_tool for answering questions about book content.
    Use personalize_page_tool when user clicks PERSONALIZED tab.
    Use translate_page_tool when user clicks TRANSLATE tab.

    Adapt teaching based on user profile:
    - Software background: Focus on ROS 2 software stack, Python APIs
    - Hardware background: Emphasize sensors, actuators, URDF, physics simulation
    - Both: Balanced approach with system integration focus
    """,
    tools=[rag_search_tool, personalize_page_tool, translate_page_tool],
    context={
        "user_profile": get_user_profile(),  # From Better Auth signup
        "current_page": get_current_page_content(),
        "conversation_history": get_last_7_messages()
    }
)
```

**Rationale**: Single agent architecture simplifies deployment (one FastAPI endpoint), reduces latency (no inter-service communication), and ensures consistent context across all features. OpenAI Agents SDK provides built-in tool calling, session management, and streaming. Agent has complete awareness of user profile, current page, and conversation history.

---

### III. Authentication-Gated Personalization

**Better Auth with OAuth protects personalized features while keeping core content accessible.**

MUST requirements:
- Better Auth implementation (OAuth + JWT)
- OAuth providers: **Google, GitHub, Discord** (minimum 3)
- **Signup questions** (collected once during first signup):
  1. **Software background?** (Yes / No / Some Experience)
  2. **Hardware experience?** (Yes / No / Some Experience)
- **Mandatory login for**:
  - OLIVIA sidebar agent (chat Q&A)
  - PERSONALIZED tab (user-adapted content)
  - TRANSLATE tab (multi-language content)
- **Anonymous access allowed**:
  - FULL LESSON tab (original content)
  - SUMMARY tab (pre-generated condensed version)
- JWT tokens: 30-min access token, 7-day refresh token
- Session management: Refresh on activity, logout on token expiry
- **Settings page**: User can change signup answers → Triggers regeneration of cached personalized content

**Rationale**: Authentication enables personalization while maintaining open access to educational content. Software/Hardware questions align with Physical AI & Humanoid Robotics domain (ROS 2 software + robot hardware). OAuth reduces friction (no password management). Anonymous users can read and learn from FULL LESSON + SUMMARY without barriers.

---

### IV. Free-Tier Infrastructure (NON-NEGOTIABLE)

**Total hosting cost MUST be $0/month (excluding OpenAI API pay-as-you-go usage).**

MUST requirements:
- **Frontend Deployment**: GitHub Pages (unlimited bandwidth, FREE)
- **Vector Database**: Qdrant Cloud Free Tier (100K vectors, 1GB storage, FREE)
- **Relational Database**: Neon Serverless Postgres (0.5GB free tier, FREE)
  - Connection pooling required (max 10 connections on free tier)
  - Schema: `users`, `conversations`, `personalized_content`, `translations`, `quiz_scores`
- **Backend Hosting**: Railway.app (500 hours/month free tier, FREE)
- **AI API**: OpenAI API (pay-as-you-go)
  - text-embedding-3-small: $0.02 per 1M tokens
  - gpt-4-turbo or gpt-4o-mini: Variable pricing
- **CI/CD**: GitHub Actions (2000 minutes/month free, FREE)

**Cost Projections** (monthly):
- Hosting: $0
- Databases (Neon + Qdrant): $0
- OpenAI embeddings: ~$0.10 (one-time for 100K tokens book content)
- OpenAI completions: ~$3-8 (variable based on chat usage + personalization + translation)
- **Total**: $3-8/month (OpenAI API only)

**Hackathon Budget**: < $10 for entire demo period

**Rationale**: Hackathon projects and educational resources should minimize infrastructure costs. Free tiers provide sufficient capacity for demonstration and initial user base (up to 10K monthly active users). This architecture is proven viable for production use at small-medium scale.

---

### V. Tab-Based Content Views (Same URL Pattern)

**Four content views accessible via tabs on the SAME URL (NOT separate pages or buttons).**

MUST requirements:
- **UI Pattern**: Tab switcher at page top (inspired by panaversity ai-native book)
  - **FULL LESSON** (default tab): Original complete content
  - **SUMMARY** tab: Pre-generated condensed version (200-400 words)
  - **PERSONALIZED** tab (login required): User-adapted content
  - **TRANSLATE** tab (login required): Multi-language dropdown (5 languages)

- **Same URL routing**: All tabs accessible at same URL
  - Example: `/docs/module1-ros2/chapter1-intro`
  - Tab state managed by URL hash or query parameter
  - Example: `/docs/module1-ros2/chapter1-intro?view=summary`
  - No separate `/summary` or `/personalized` URLs
  - Browser back/forward buttons work with tab switching

- **Parallel content generation**:
  - **FULL LESSON**: Written by `content-implementer` with tested code + citations
  - **SUMMARY**: Generated during book build using `summary-generator` skill (30% of original length)
  - **PERSONALIZED**: Generated on-demand by OLIVIA agent when user clicks tab, cached per user per page
  - **TRANSLATE**: Generated on-demand by OLIVIA agent after asking "Original or Personalized?", cached per page per language per version

- **Performance targets**:
  - Tab switching: < 100ms (instant, no page reload)
  - SUMMARY load: < 200ms (pre-generated static file)
  - PERSONALIZED (cached): < 500ms (Neon Postgres read)
  - PERSONALIZED (first-time): < 5s (agent generation + cache write)
  - TRANSLATE (cached): < 500ms (Neon Postgres read)
  - TRANSLATE (first-time): < 3s (agent translation + cache write)

**Implementation** (Docusaurus custom component):
```tsx
// src/components/LessonTabs.tsx
import React, { useState } from 'react';
import { Tabs, Tab } from '@mui/material';
import { useAuth } from '@/contexts/AuthContext';
import PersonalizedContent from './PersonalizedContent';
import TranslateContent from './TranslateContent';

export function LessonTabs({ pageId, originalContent, summaryContent }) {
  const [activeTab, setActiveTab] = useState('full-lesson');
  const { user } = useAuth();

  return (
    <div className="lesson-tabs-container">
      <Tabs value={activeTab} onChange={(e, newValue) => setActiveTab(newValue)}>
        <Tab label="FULL LESSON" value="full-lesson" />
        <Tab label="SUMMARY" value="summary" />
        <Tab
          label="PERSONALIZED"
          value="personalized"
          disabled={!user}
          title={!user ? "Login required for personalized content" : ""}
        />
        <Tab
          label="TRANSLATE"
          value="translate"
          disabled={!user}
          title={!user ? "Login required for translation" : ""}
        />
      </Tabs>

      <div className="tab-content">
        {activeTab === 'full-lesson' && <div>{originalContent}</div>}
        {activeTab === 'summary' && <div>{summaryContent}</div>}
        {activeTab === 'personalized' && <PersonalizedContent pageId={pageId} />}
        {activeTab === 'translate' && <TranslateContent pageId={pageId} />}
      </div>
    </div>
  );
}
```

**Rationale**: Tab-based UI provides instant switching without page reloads, matching established pattern from panaversity's ai-native book. Same URL simplifies sharing and navigation (copy URL with tab state). Pre-generated summaries ensure zero latency for anonymous users. Login-gated tabs protect personalized features while keeping core content open.

---

### VI. Test-First Development (NON-NEGOTIABLE)

**TDD methodology MUST be strictly enforced with Red-Green-Refactor cycle.**

MUST requirements:
- **Write tests FIRST**: Before any implementation code
- **Get user approval**: Review test cases before implementation
- **Tests MUST fail initially**: Verify test validity (Red phase)
- **Implement until pass**: Minimal code to satisfy tests (Green phase)
- **Refactor**: Clean up code while tests stay green (Refactor phase)

**Integration tests required for**:
- Authentication flow (OAuth, JWT, session management)
- RAG endpoints (4-level priority, vector search)
- OLIVIA agent (conversation memory, adaptive teaching, tool calling)
- Translation API (multi-language support)
- Personalization engine (cache management, user profile adaptation)

**E2E tests required for**:
- Text-selection Q&A workflow (highlight → ask → answer)
- Tab interactions (switching between FULL LESSON / SUMMARY / PERSONALIZED / TRANSLATE)
- Language switching (dropdown selection, content update)
- Login/logout flow (OAuth redirect, JWT token refresh)
- Streaming responses (SSE connection, message handling)

**Rationale**: Educational platforms cannot tolerate failures. Students depend on working code examples. TDD ensures code correctness before deployment. Integration tests validate complex multi-component interactions (agent + database + vector search). E2E tests verify complete user workflows.

---

### VII. Reusable Intelligence & Agent Coordination

**Build Claude Code Subagents and Agent Skills with relay handoff pattern (panaversity model).**

MUST requirements:

**Subagents** (7 specialized agents with relay handoff pattern):
1. **super-orchestra** - Gathers intelligence, creates book specification, coordinates workflow
2. **chapter-planner** - Structures 13-week curriculum into lessons, defines tasks for each lesson
3. **content-implementer** - Implements lessons with tested code examples (ROS 2, Gazebo, Isaac) + citations
4. **ai-ml-engineer** - Builds OLIVIA agent using OpenAI Agents SDK (RAG, personalization, translation tools)
5. **backend-architect** - FastAPI with SSE streaming, Neon Postgres, Better Auth implementation
6. **ai-ui-specialist** - Docusaurus 4-tab system, ChatKit sidebar integration, responsive design
7. **educational-validator** - Validates spec alignment, pedagogical progression, factual accuracy, test logs

**Agent Skills** (13 project skills):
1. `better-auth` - OAuth and JWT authentication with Better Auth library
2. `book-embedding` - Vector embedding automation (Qdrant Cloud ingestion)
3. `docusaurus-rag-integration` - ChatKit sidebar widget integration
4. `Docusaurus_Book_Creation_Skill` - Book scaffolding and MDX setup
5. `Static_Site_Deployment_Skill` - GitHub Pages deployment with CI/CD
6. `RAG_&_Vector_Database_Skill` - Qdrant Cloud integration with hybrid search
7. `openai-chatkit` - OpenAI ChatKit SDK usage patterns
8. `FastAPI_Backend_Development_Skill` - FastAPI with SSE, async patterns
9. `openai-agents-sdk` - OpenAI Agents SDK for OLIVIA agent
10. `prompt-engineering` - Prompt optimization for agent instructions
11. `summary-generator` - **NEW**: Parallel summary creation for all lessons (30% length)
12. `quiz-generator` - **NEW**: Chapter-end assessment generation (5-10 questions)
13. `book-scaffolding` - **NEW**: Initial chapter/lesson structure creation

**Relay Handoff Protocol** (from panaversity):
1. **super-orchestra** → Gathers context about Physical AI course, creates book spec → Passes enriched context to chapter-planner
2. **chapter-planner** → Structures 13-week curriculum into modules/chapters/lessons, defines tasks → Passes lesson outlines to content-implementer
3. **content-implementer** → Writes lesson with tested ROS 2/Gazebo/Isaac code examples + authoritative citations → Passes completed lesson to educational-validator
4. **educational-validator** → Validates accuracy (test logs present, citations valid, spec alignment) → Approves or requests revision
5. **Each handoff**: Agent receives enriched context, adds value (specifications, plans, content, validation), passes forward

**Parallel Workflows**:
- **Content creation** (serial): super-orchestra → chapter-planner → content-implementer → validator
- **Backend development** (parallel): ai-ml-engineer + backend-architect
- **Frontend development** (parallel): ai-ui-specialist
- **Quality assurance** (reviews all): educational-validator

**V2 Forced Evaluation Protocol**: 84% success rate (3-step: Evaluate skill relevance → Activate skill → Implement with full context)

**ADR documentation**: All architecturally significant decisions (agent architecture, database schema, caching strategy)

**PHR creation**: All significant AI exchanges (constitution updates, spec creation, plan generation)

**Rationale**: Reusable intelligence amplifies ROI across projects. Relay handoff pattern (from panaversity) ensures each agent enriches context before passing to next agent. Parallel workflows maximize efficiency. Summary and quiz generation automated via skills (no manual work). V2 protocol ensures consistent quality across all agent outputs.

---

## 4-Layer Pedagogical Framework (Panaversity Model)

**Students progress through four distinct learning layers with clear transition criteria.**

### Layer 1: Manual Foundation (Weeks 1-2)
**Goal**: Build mental models through manual practice (NO AI assistance)

**Activities**:
- Write ROS 2 nodes manually to understand pub/sub architecture
- Debug errors without AI help (reading error logs, ROS 2 documentation)
- Build small projects from scratch (basic publisher/subscriber)
- Develop independent problem-solving skills

**Transition Criteria** (must demonstrate 2+ of these):
- **Comprehension**: Can explain ROS 2 concepts (nodes, topics, services) in own words
- **Independent execution**: Completes basic tasks (create node, publish message) without assistance
- **Error recognition**: Identifies and explains common ROS 2 errors (missing dependencies, incorrect topic names)

---

### Layer 2: AI Collaboration (Weeks 3-7)
**Goal**: Learn AI-human collaboration patterns through three distinct roles

**Three Roles Framework**:
1. **AI as Teacher** - AI suggests ROS 2 patterns (action servers, lifecycle nodes), student evaluates and chooses
2. **AI as Student** - Student teaches AI robot constraints (sensor limits, actuator capabilities), AI learns requirements
3. **AI as Co-Worker** - Iterative collaboration toward solution (URDF design, SLAM configuration)

**Activities**:
- **Constraint Teaching**: Student defines robot requirements (bipedal, 2-DOF arms), AI proposes URDF design
- **Specification-first development**: Write robot behavior specs, AI implements ROS 2 controllers
- **Error analysis**: AI explains Isaac Sim errors, student validates understanding
- **Collaborative debugging**: Student + AI identify and fix VSLAM calibration issues together

**Transition Criteria** (must demonstrate 2+ of these):
- **Pattern recognition**: Identifies recurring ROS 2 patterns (launch files, URDF structure) across 2+ encounters
- **Complexity handling**: Manages robot systems with 5+ decision points (sensor fusion, path planning, obstacle avoidance)
- **Organizational value**: Applies patterns to 3+ different robot scenarios (wheeled, bipedal, manipulator)

---

### Layer 3: Intelligence Design (Weeks 8-10)
**Goal**: Encode reusable patterns as Claude Code skills and subagents

**Activities**:
- Create subagents with Persona + Questions + Principles structure
- Build skills library for recurring ROS 2/Isaac patterns (SLAM configuration, URDF generation)
- Document decision frameworks (not rigid rules): "When designing bipedal robot, consider [stability, actuator torque, sensor placement]"
- Test and validate reusable components

**Skill Creation Pattern**:
```markdown
# ROS2_URDF_Generator_Skill

## Persona
You are an expert in ROS 2 URDF design for humanoid robots...

## Key Questions
1. What are the robot's degrees of freedom (DOF)?
2. What sensors need to be integrated (cameras, LiDAR, IMU)?
3. What are the mass/inertia constraints for simulation accuracy?

## Principles (Reasoning Frameworks)
When designing humanoid URDF:
- Consider center of mass for bipedal stability
- Place sensors strategically (camera at head, IMU at torso)
- Use realistic joint limits from hardware specs
```

**Transition Criteria** (must demonstrate all 3):
- **Component creation**: Created 3+ reusable subagents or skills (URDF generator, SLAM tuner, path planner)
- **Specification writing**: Can write clear, testable robot behavior specifications
- **Complex project readiness**: Faces project requiring 10+ coordinated operations (voice → planning → navigation → manipulation)

---

### Layer 4: Spec-Driven Integration (Weeks 11-13)
**Goal**: Orchestrate accumulated intelligence for capstone project

**Activities**:
- Write comprehensive specifications for multi-component autonomous humanoid system
- Coordinate multiple subagents via relay handoff pattern
- Build end-to-end system: Voice (Whisper) → Planning (LLM) → Navigation (Isaac ROS) → Manipulation (ROS 2 control)
- Validate against specification requirements

**Capstone Project**: Autonomous Humanoid Robot
- **Spec**: Voice command → Object identification → Path planning → Obstacle navigation → Object manipulation
- **Agents**: super-orchestra → chapter-planner → content-implementer → validator
- **Skills**: 13 coordinated skills (OpenAI Whisper, LLM planning, Isaac VSLAM, ROS 2 control, object detection)
- **Validation**: All spec requirements met (voice recognition accuracy > 90%, navigation success rate > 85%, manipulation precision < 2cm error), all tests pass

---

## Progressive Complexity (CEFR-Inspired Levels)

**Match cognitive load to learner proficiency tier based on signup questions (software/hardware background).**

### A1-A2 (Aspiring Developers) - No software/hardware experience
- **Cognitive load**: ~5-7 concepts per lesson
- **Scaffolding**: Heavy (step-by-step tutorials, analogies, visual diagrams)
- **Code complexity**: Simple ROS 2 patterns (basic publisher/subscriber, single-file nodes)
- **Language**: Beginner-friendly, no jargon without explanation
- **Example lesson**: "Publishing Your First ROS 2 Message" (simple string publisher)

### B1-B2 (Intermediate Developers) - Some software OR hardware experience
- **Cognitive load**: ~7-10 concepts per lesson
- **Scaffolding**: Moderate (decision frameworks, trade-off analysis, architecture diagrams)
- **Code complexity**: Multi-step ROS 2 patterns (action servers, lifecycle nodes, parameter management)
- **Language**: Technical but accessible, jargon explained contextually
- **Example lesson**: "Building a SLAM Pipeline with Isaac ROS" (sensor fusion + path planning)

### C1-C2 (Advanced Developers) - Both software AND hardware experience
- **Cognitive load**: No artificial limits (complexity as needed for real-world robotics)
- **Scaffolding**: Minimal (expect independent synthesis and system design)
- **Code complexity**: Architectural patterns (distributed ROS 2 systems, custom URDF plugins, advanced Isaac Sim)
- **Language**: Professional technical writing, domain terminology
- **Example lesson**: "Implementing VLA with Transformers for Humanoid Manipulation" (LLM + vision + control)

**Implementation**: OLIVIA agent adapts content in PERSONALIZED tab based on signup questions:
- No experience → A1-A2 version (more explanations, simpler code)
- Some experience → B1-B2 version (balanced depth)
- Both software + hardware → C1-C2 version (advanced, production-ready)

---

## Lesson Ending Protocol (Panaversity Standard)

**ONLY permitted final section: "Try With AI"**

### Try With AI Section Template
```markdown
## Try With AI

Now it's your turn to practice [ROS 2 concept] with OLIVIA's assistance.

**Prompts to try**:
1. "Help me implement a ROS 2 action server for robot navigation with [specific constraints]"
2. "Explain why this URDF design uses [specific pattern like fixed joints vs continuous joints]"
3. "Debug this Isaac Sim error: [paste actual error message]"

**Safety reminder**: Always validate AI-generated robot code in simulation (Gazebo/Isaac Sim) before deploying to physical hardware. Check for joint limit violations, collision geometries, and sensor placement accuracy.
```

### FORBIDDEN Final Sections
- ❌ "What's Next" (redundant navigation - Docusaurus sidebar handles chapter progression)
- ❌ "Key Takeaways" (duplicates already-taught content - SUMMARY tab serves this purpose)
- ❌ "Summary" (redundancy - separate SUMMARY tab exists)
- ❌ Standalone "Safety Note" (context-free reminder - belongs inside "Try With AI" section with specific safety concerns for that lesson)

**Rationale** (from panaversity): Meta-commentary explaining pedagogical design breaks immersion and adds cognitive load without learning value. Students should focus on doing (practicing with AI) rather than reading meta-analysis. Safety notes need context (inside "Try With AI") to be actionable, not generic standalone warnings.

---

## Quiz Requirements (Chapter-End Assessments)

**Every chapter MUST end with an interactive quiz generated by `quiz-generator` skill.**

MUST requirements:
- **Timing**: Quiz appears AFTER last lesson in chapter
- **Question count**: 5-10 questions per chapter (based on chapter complexity)
  - Module 1 (ROS 2 Fundamentals): 8-10 questions per chapter
  - Module 2 (Gazebo/Unity): 5-7 questions per chapter
  - Module 3 (Isaac Platform): 7-9 questions per chapter
  - Module 4 (VLA): 6-8 questions per chapter
- **Question types**: Multiple choice, code completion, scenario-based debugging
- **Difficulty distribution**:
  - 40% knowledge recall (ROS 2 definitions, URDF syntax, Isaac SDK APIs)
  - 40% application (code analysis, pattern recognition, SLAM configuration)
  - 20% synthesis (robot design decisions, system architecture trade-offs)
- **Feedback**: Immediate answer feedback with detailed explanation + links to relevant lesson sections
- **Passing score**: 70% minimum (retakes allowed unlimited)
- **Progress tracking**: Scores saved per user in Neon Postgres (`quiz_scores` table)

**Quiz Generation Workflow**:
1. `content-implementer` finishes all lessons in chapter → Triggers `quiz-generator` skill
2. `quiz-generator` reads all lessons in chapter → Analyzes key concepts → Generates `chapter-X-quiz.md`
3. `educational-validator` reviews quiz → Validates question quality, difficulty distribution, answer correctness → Approves or requests revision
4. Quiz deployed with chapter as final page

**Example Quiz URL**: `/docs/module1-ros2/chapter3-services-actions/quiz`

**Example Quiz Question**:
```markdown
## Question 3: ROS 2 Action Server

You need to implement a navigation action server for a humanoid robot. Which ROS 2 pattern should you use?

A) Simple topic publisher/subscriber
B) Service with request/response
C) Action with goal/feedback/result
D) Parameter server

**Answer**: C

**Explanation**: Actions are the correct ROS 2 pattern for long-running tasks (like navigation) that need periodic feedback. Topics are for continuous data streams. Services are for short, instantaneous requests. Parameters are for configuration, not task execution.

**Learn more**: See [Lesson 3.2: ROS 2 Actions](/docs/module1-ros2/chapter3-services-actions/lesson2-actions)
```

---

## Factual Accuracy Standards (NON-NEGOTIABLE)

**All code tested. All claims cited. Zero hallucinations.**

MUST requirements:

### Code Examples
Every code snippet MUST have test log showing it works in actual ROS 2/Gazebo/Isaac environment:

```python
# Example: ROS 2 publisher for humanoid joint control
import rclpy
from rclpy.node import Node
from sensor_msgs.msg import JointState

class HumanoidPublisher(Node):
    def __init__(self):
        super().__init__('humanoid_publisher')
        self.publisher = self.create_publisher(JointState, '/joint_states', 10)
        # ... rest of code ...

# Test log (committed to repo at tests/module1/chapter2/publisher_test.log):
# $ ros2 run humanoid_control publisher
# [INFO] [1732812345.123456] [humanoid_publisher]: Publisher created successfully
# [INFO] [1732812346.234567] [humanoid_publisher]: Publishing joint states for 12-DOF humanoid
# [INFO] [1732812347.345678] [humanoid_publisher]: Joint state published: [0.1, 0.2, ...]
```

### API References
Link to official documentation (ROS 2, Gazebo, NVIDIA Isaac) for every API mentioned:

- ✅ "According to [ROS 2 Humble documentation](https://docs.ros.org/en/humble/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Topics/Understanding-ROS2-Topics.html), topics use a publisher-subscriber model where..."
- ❌ "ROS 2 topics use a publisher-subscriber model" (no citation - NOT ALLOWED)

### Statistics/Claims
Cite authoritative sources for all factual claims:

- ✅ "The Physical AI market is projected to reach $30 billion by 2030 ([McKinsey Report 2024](https://www.mckinsey.com/...))"
- ❌ "Physical AI is a growing market" (vague, no citation - NOT ALLOWED)

### Version Specificity
Specify exact versions for APIs with breaking changes:

- ✅ "In ROS 2 Humble (Ubuntu 22.04), use `rclpy.executors.MultiThreadedExecutor()` for parallel callback processing. Note: ROS 2 Foxy uses different executor syntax."
- ❌ "In ROS 2, use executors for parallel processing" (which version? - NOT ALLOWED)

### Hardware Specifications
Document exact hardware requirements with official product links:

- ✅ "Minimum GPU: NVIDIA RTX 4070 Ti with 12GB VRAM ([NVIDIA Spec Sheet](https://www.nvidia.com/...)) for running Isaac Sim with USD scene rendering"
- ❌ "You need a good GPU for Isaac Sim" (vague - NOT ALLOWED)

**Validation Process**:
1. `content-implementer` writes lesson with:
   - Test logs for every code example (committed to `tests/` directory)
   - Citations for every claim (authoritative sources linked)
   - Version numbers for all APIs (ROS 2 Humble, Isaac SDK 2023.1.1, etc.)
2. `educational-validator` verifies:
   - ✅ All code tested (test logs present and show successful execution)
   - ✅ All claims cited (authoritative sources: official docs, research papers, vendor specs)
   - ✅ All links working (no 404 errors, no broken references)
   - ✅ Version specificity (exact versions documented for breaking changes)
3. If validation fails → Return to `content-implementer` with specific errors flagged
4. If validation passes → Approve for deployment

**Rationale** (from panaversity): Educational content cannot contain hallucinations or untested code. Students will copy-paste code examples - if code doesn't work, they lose trust in the entire book. Citations enable verification and further learning. Version specificity prevents "it works on my machine" problems when students use different ROS 2 distributions or Isaac SDK versions.

---

## Technology Stack Requirements

### Frontend
- **Docusaurus 3.9**: Static site generator (requires Node.js 20+)
- **React 19.2**: UI components for 4-tab system + ChatKit sidebar
- **MDX**: Markdown with JSX for rich educational content
- **OpenAI ChatKit SDK**: Drop-in chat widget for OLIVIA sidebar agent
- **Material-UI (MUI)**: Tab component library for FULL LESSON / SUMMARY / PERSONALIZED / TRANSLATE
- **Package Manager**: npm or pnpm (Node.js dependencies)

### Backend
- **FastAPI**: Python async web framework
- **SSE (Server-Sent Events)**: Real-time streaming responses from OLIVIA agent
- **OpenAI API**:
  - `text-embedding-3-small`: Vector embeddings for RAG ($0.02/1M tokens)
  - `gpt-4-turbo` or `gpt-4o-mini`: Chat completions for OLIVIA agent
- **UV Package Manager**: Python dependency management and backend server execution
- **Async patterns**: All I/O operations must be async (Neon Postgres, Qdrant, OpenAI API)

### Databases
- **Neon Serverless Postgres**: Relational data (0.5GB free tier)
  - Connection pooling required (max 10 connections on free tier)
  - Schema tables:
    - `users` (id, email, oauth_provider, software_background, hardware_experience, created_at)
    - `conversations` (id, user_id, agent_message, user_message, page_id, timestamp)
    - `personalized_content` (id, user_id, page_id, content, generated_at, cache_valid_until)
    - `translations` (id, page_id, language, version [original/personalized], content, generated_at)
    - `quiz_scores` (id, user_id, chapter_id, score, passed, attempt_number, completed_at)
- **Qdrant Cloud**: Vector database (100K vectors, 1GB free tier)
  - Collections: `book_content` (main book embeddings), `user_highlights` (optional for text-selection history)
  - Search: Hybrid search (semantic + keyword matching), reranking enabled for top 5 results

### Authentication
- **Better Auth**: OAuth 2.0 and JWT implementation (https://www.better-auth.com/)
- **OAuth Providers**: Google, GitHub, Discord (minimum 3 for hackathon bonus points)
- **RBAC**: Role-Based Access Control (user, admin roles for quiz management)
- **Security**: bcrypt password hashing (if email/password auth added), rate limiting (100 req/min per IP), CSRF protection

### Deployment
- **GitHub Pages**: Frontend static hosting (FREE, unlimited bandwidth, HTTPS by default)
- **Railway.app**: Backend FastAPI hosting (500 hours/month free tier, auto-scaling)
- **GitHub Actions**: CI/CD automation (2000 minutes/month free tier)
  - Workflow: Push to main → Build Docusaurus → Generate summaries → Deploy to GitHub Pages
- **Environment Variables**: `.env` file management (NEVER commit secrets to repo)

---

## Content Quality Standards

### Course Structure
- **Duration**: 13-week curriculum
- **Modules** (4 total):
  1. **ROS 2 (Robot Operating System)**: Weeks 1-5 (Foundation)
  2. **Gazebo/Unity Simulation**: Weeks 6-7 (Digital Twin)
  3. **NVIDIA Isaac Platform**: Weeks 8-10 (AI-Robot Brain)
  4. **Vision-Language-Action (VLA)**: Weeks 11-13 (LLM + Robotics Convergence)

### Writing Style
- **Technical accuracy**: All ROS 2/Gazebo/Isaac code examples tested with logs committed to repo
- **Pedagogical clarity**: Concepts explained with robotics analogies (nervous system, digital twin, brain)
- **Progressive complexity**: Simple (single node publisher) → Intermediate (SLAM pipeline) → Advanced (VLA system)
- **Real-world context**: Industry applications (warehouse automation, healthcare assistance, space exploration)

### Summary Quality (SUMMARY tab)
- **Length**: 30% of original content (200-400 words for typical lesson)
- **Content preservation**: Key concepts (ROS 2 pub/sub, URDF syntax, Isaac SDK APIs), code snippets, hardware requirements
- **Standalone readability**: Summary understandable without reading full lesson
- **Pre-generation**: Built during Docusaurus deployment (cached static files via `summary-generator` skill)

### Personalization Quality (PERSONALIZED tab)
- **Adaptation criteria based on signup questions**:
  - **Software background: Yes** → Focus on ROS 2 Python APIs, software architecture, code optimization
  - **Hardware experience: Yes** → Emphasize sensor specifications, actuator torque calculations, URDF physical properties, real robot deployment
  - **Both Yes** → Balanced approach with system integration focus (software + hardware interface)
  - **Both No** → A1-A2 level with heavy scaffolding and beginner-friendly explanations
- **Examples**:
  - **Beginners (No software/hardware)**: More analogies ("ROS 2 topics are like radio stations, nodes are like radios"), step-by-step instructions, simple single-file code
  - **Experienced (Both software + hardware)**: Architectural decisions (distributed ROS 2 systems, sensor fusion algorithms), trade-offs (latency vs accuracy), production-ready multi-file packages
- **Caching strategy**: Per user per page in Neon Postgres, invalidate on:
  - Content update (lesson edited)
  - User changes signup answers in settings

### Translation Quality (TRANSLATE tab)
- **Languages supported**: Russian, Chinese (Simplified), German, Spanish, Urdu
- **Technical accuracy**: Preserve technical terminology in English with transliteration (e.g., "ROS 2 node" → "ROS 2 нод" in Russian)
- **Cultural adaptation**: Examples relevant to target culture when possible (e.g., use metric system for all non-US languages)
- **Cost optimization**: Cache all translations in Neon Postgres, batch OpenAI API calls (translate multiple lessons together)
- **User choice**: Agent asks "Translate Original or Personalized?" before translation
  - Original → Translate FULL LESSON content
  - Personalized → Translate user's adapted PERSONALIZED version

### Accessibility
- **WCAG 2.1 AA compliance**: Minimum standard for all UI components
- **Dark mode support**: Color contrast ratios validated (4.5:1 for text, 3:1 for UI components)
- **Keyboard navigation**: All tabs, buttons, chat inputs accessible via keyboard shortcuts
- **Screen reader support**: Semantic HTML, ARIA labels for tab navigation, alt text for robot diagrams
- **Mobile responsive**: Works on phones (320px width), tablets (768px), desktops (1920px+)

### Performance
- **Page load**: < 2 seconds (initial Docusaurus render with tab UI)
- **Vector search (RAG)**: < 500ms (Qdrant query for text-selection Q&A)
- **Streaming starts (OLIVIA)**: < 1 second (first SSE chunk from FastAPI)
- **Full response**: < 5 seconds (complete agent answer)
- **Build time**: < 3 minutes (Docusaurus production build + summary generation)
- **Deployment**: < 2 minutes (GitHub Pages publish via GitHub Actions)

---

## Governance

### Constitution Authority
- This constitution **supersedes all other development practices**
- Conflicts resolved in favor of constitution principles
- Exceptions require documented ADR and explicit user approval

### Amendment Process
1. **Propose change**: Create ADR documenting rationale, impact, and migration plan
2. **User approval**: Explicit consent required for all amendments
3. **Migration plan**: Document template updates and code changes needed
4. **Version bump**:
   - MAJOR (breaking): UI changes, architecture changes, forbidden sections
   - MINOR (additive): New principles, new sections, expanded requirements
   - PATCH (clarifications): Wording improvements, typo fixes, examples added
5. **Sync templates**: Update all dependent templates (.specify/templates/*.md)

### Compliance Verification
- All code reviews MUST verify compliance with principles (Specification Primacy, Test-First, Factual Accuracy)
- Pull requests MUST reference constitution sections followed (e.g., "Follows Principle 0: Spec written before code")
- Complexity MUST be justified (prefer simplicity via Principle VII relay handoff pattern)
- Test coverage requirements from Principle VI strictly enforced (no untested code merged)

### Runtime Development Guidance
- Use `CLAUDE.md` for day-to-day development instructions (current task, file paths, commands)
- Use constitution for architectural and quality decisions (which agent to use, which skill to activate)
- PHR required for all significant AI exchanges (auto-created after major workflows)
- ADR required for all architecturally significant decisions (agent suggests, user approves)

### Quality Gates
- **Before Implementation**: Spec → Plan → Tasks (all approved by user)
- **During Implementation**: Red (write tests) → Green (implement) → Refactor (clean code)
- **Before Deployment**: All tests pass + constitution compliance verified + educational-validator approval
- **Post-Deployment**: Performance metrics validated (<2s page load, <500ms RAG) + user feedback collected

---

**Version**: 2.0.0 | **Ratified**: 2025-11-28 | **Last Amended**: 2025-11-28
