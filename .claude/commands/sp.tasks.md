---
description: Generate an actionable, dependency-ordered tasks.md for the feature based on available design artifacts.
---

# Generate Tasks Command

## Usage

```bash
/sp.tasks <feature-branch>
```

## Description

Generate an actionable, dependency-ordered `tasks.md` file for implementing a feature based on available design artifacts (spec.md, plan.md, contracts/, research.md, quickstart.md, data-model.md).

## Process

1. **Load Design Documents**: Read all available design artifacts from the feature's specs directory
2. **Extract Architecture**: Parse technical stack, user stories, and implementation decisions
3. **Generate Tasks**: Create dependency-ordered task list organized by user story and phase
4. **Validate Completeness**: Ensure all requirements from spec.md are covered
5. **Output Tasks**: Write comprehensive tasks.md following Task Generation Rules

## Task Generation Rules

### Organization Structure

**By User Story** (Independent Implementation):
- **[US1]** Anonymous Reader Accessing Textbook Content (P1 - MVP)
- **[US2]** Student Using OLIVIA AI Assistant (P1 - MVP)
- **[US3]** Authenticated Student Accessing Personalized Content (P2 - Bonus)
- **[US4]** International Student Translating Content (P2 - Bonus)
- **[US5]** Student Completing Chapter Quizzes (P2 - Bonus)
- **[US6]** Student Following 4-Layer Pedagogical Progression (P3 - Bonus)

**By Phase** (Sequential Dependencies):
- **[Phase 1]** Foundation Setup (Infrastructure - Blocking)
- **[Phase 2]** Core Content & MVP Features (US1-2 - Critical Path)
- **[Phase 3]** Advanced Features (US3-5 - Parallel after MVP)
- **[Phase 4]** Integration & Deployment (Cross-features - Final)

### Task Format

```markdown
- [ ] **[ID]** [Task Title]
  - **Acceptance Criteria**: Clear, testable requirements
  - **Implementation**: Specific actions and file paths
  - **Dependencies**: Task IDs that must complete first
  - **Agent**: Responsible agent from Constitution coordination
  - **Testing**: Validation approach
```

### Dependency Rules

1. **Sequential Dependencies**: Use exact task IDs for required order
2. **Parallel Opportunities**: Mark tasks that can run simultaneously with `[P]`
3. **Critical Path**: Mark blocking tasks that prevent other phases
4. **Independent Testing**: Each user story should be testable independently

### Constitutional Compliance

- **Specification Primacy**: Tasks reference spec.md requirements before implementation
- **Unified Agent Architecture**: ONE OLIVIA agent with 3 tools (rag_search, personalize_page, translate_page)
- **Relay Handoff Pattern**: super-orchestra → chapter-planner → content-implementer → validator
- **Test-First Development**: TDD embedded in task acceptance criteria
- **Educational Excellence**: All content requires test logs, citations, "Try With AI" endings only

### Output Requirements

- **Total Tasks**: 20-30 maximum (manageable for hackathon)
- **File Paths**: Exact file paths for all implementation work
- **Agent Assignment**: Each task assigned to specific Constitution agent
- **Performance Targets**: Include performance requirements (< 2s OLIVIA, < 100ms tab switching)
- **Hackathon Scoring**: Map tasks to 300/300 point system (100 base + 200 bonus)

## Implementation

When `/sp.tasks` is executed:

1. Read `specs/<feature-branch>/spec.md` for user stories and requirements
2. Read `specs/<feature-branch>/plan.md` for technical decisions and architecture
3. Check for optional artifacts:
   - `contracts/` directory for API specifications
   - `research.md` for technology research findings
   - `data-model.md` for database schemas
   - `quickstart.md` for developer setup instructions
4. Generate task list following all rules above
5. Write `specs/<feature-branch>/tasks.md` with dependency-ordered implementation plan
6. Output summary of task count, dependencies, and implementation strategy

## Examples

### Input
```bash
/sp.tasks 001-physical-ai-book
```

### Output Structure
```markdown
# Tasks: Physical AI & Humanoid Robotics Textbook

## Phase 1: Foundation (8 tasks)
- [ ] **T001** Project Structure & Repository Setup
  - **Acceptance**: Repository with frontend/, backend/, docs/, proper .gitignore
  - **Dependencies**: None
  - **Agent**: super-orchestra

## Phase 2: Core Content & MVP (10 tasks)
- [ ] **T009** [US1] Create Docusaurus configuration for 13-week curriculum
  - **Acceptance**: Complete navigation, auto-generated sidebar, SEO optimization
  - **Dependencies**: T001-T008
  - **Agent**: ai-ui-specialist

## Dependencies & Execution Order

**Critical Path**: T001 → T002 → T003 → T004 → T005 → T006 → T007 → T008 → T009 → T010
**Parallel Opportunities**: [T002,T003,T004], [T006,T007,T008]
**MVP Completion**: Tasks T001-T018 (User Stories 1-2)
**Full Implementation**: All tasks T001-T024 (User Stories 1-6)
```

## Validation

Generated tasks.md will be validated for:
- Complete coverage of spec.md requirements
- Proper dependency ordering
- Agent assignment consistency with Constitution
- Manageable task count (20-30 tasks)
- Hackathon scoring alignment (300/300 points)
- Independent testability of user stories