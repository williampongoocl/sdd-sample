# Health & Wellness Tracker — App Generation Workflow

## Overview

This project uses a **3-phase prompt-driven workflow** to generate a production-ready app from a meeting transcript. The workflow transforms raw stakeholder conversation into fully-specified user stories, detailed implementation plans, and executable code — all using GitHub Copilot Chat and custom prompts.

### What Gets Built

A **Health & Wellness Tracker** app featuring:
- Daily habit tracking (water intake, sleep, steps, meditation)
- Customizable daily targets (e.g., 8 glasses of water)
- Optional push notifications and reminders
- Timezone support
- Permission-based features (step tracking, sleep detection)

---

## The 3-Phase Workflow

```
📄 Transcript
    ↓
    ↓ Phase 1: Extract Stories
    ↓
📋 User Stories (INVEST-compliant)
    ↓
    ↓ Phase 2: Plan Implementation
    ↓
🏗️ Implementation Plans (architecture, components, tasks)
    ↓
    ↓ Phase 3: Execute Implementation
    ↓
✅ Working App (code, tests, ready to deploy)
```

---

## Step-by-Step Instructions

### Phase 1: Generate User Stories from Transcript

**Goal:** Extract INVEST-compliant, vertically-sliced user stories from the meeting transcript.

#### Steps:

1. Open **GitHub Copilot Chat** in VS Code (Ctrl+Shift+I on Windows)

2. In the chat input, type:
   ```
   /generate-stories-from-transcript
   ```

3. Press Enter. Copilot will:
   - Read the transcript from `transcript.txt`
   - Identify distinct user-visible capabilities
   - Generate one story per capability
   - Write each story as a separate markdown file under `docs/stories/`

4. **Review the output:**
   - Check the generated `.md` files in `docs/stories/`
   - Each story follows the format:
     ```
     # Story ID: [Feature]
     
     As a [role], I want [functionality], so that [benefit].
     
     ## Acceptance Criteria
     - [ ] Criterion 1
     - [ ] Criterion 2
     
     ## Technical Notes
     - [Any relevant implementation details]
     ```

5. **Validation checklist:**
   - ✅ Each story is **Independent** (no dependencies)
   - ✅ Each story is **Negotiable** (details can be refined)
   - ✅ Each story is **Valuable** (clear user benefit)
   - ✅ Each story is **Estimable** (team can size it)
   - ✅ Each story is **Small** (fits in one sprint)
   - ✅ Each story is **Testable** (concrete acceptance criteria)

**Output files location:** `docs/stories/*.md`

---

### Phase 2: Generate Implementation Plans

**Goal:** Create detailed, step-by-step implementation guides for each user story.

#### Steps:

1. Open **GitHub Copilot Chat** again (Ctrl+Shift+I)

2. For each story you want to plan, type:
   ```
   /generate-implementation-plan
   ```

3. Copilot will prompt you to select or paste a story. Choose one from the generated stories.

4. Copilot will generate a comprehensive plan including:
   - **User Story** (reference)
   - **Design** — visual layout and component architecture
   - **Data Flow** — how data moves through the app
   - **Component Breakdown** — list of React/Next.js components needed
   - **State Management** — Redux, Zustand, or Context API approach
   - **Test Scenarios** — unit, integration, and E2E test cases
   - **Implementation Tasks** — detailed step-by-step breakdown
   - **Risk & Dependency Analysis** — blockers and prerequisites

5. **Review the output:**
   - Plans are saved to `docs/implementation-plans/[ID]-[FEATURE].md`
   - Each plan is a standalone, self-contained guide

6. **Validation checklist:**
   - ✅ Plan is aligned with story acceptance criteria
   - ✅ Component list is complete
   - ✅ Test scenarios are realistic and comprehensive
   - ✅ No critical risks are left unaddressed

**Output files location:** `docs/implementation-plans/*.md`

---

### Phase 3: Execute Implementation

**Goal:** Build the app according to the implementation plan.

#### Steps:

1. Open **GitHub Copilot Chat** (Ctrl+Shift+I)

2. For the story/plan you want to implement, type:
   ```
   /execute-implementation-plan
   ```

3. Copilot will ask you to provide:
   - The specific task or sub-task to implement
   - Any clarifications needed (acceptance criteria, scope, dependencies)

4. Copilot will:
   - Create or modify files (React components, hooks, services, tests)
   - Update the project structure
   - Validate implementation against acceptance criteria
   - Track task status (Not Started → In Progress → Completed)

5. **Review the generated code:**
   - Check that components follow the plan
   - Verify tests are included
   - Validate against acceptance criteria

6. **Repeat for each task** in the plan until the feature is complete

**Output files location:** `src/components/`, `src/hooks/`, `src/services/`, `tests/`

---

## File Structure

After completing all 3 phases, your project will have:

```
sdd-sample/
├── README.md                          # You are here
├── transcript.txt                     # Original meeting transcript
├── .github/
│   ├── instructions/                  # Copilot rules & conventions
│   │   ├── agents.instructions.md
│   │   ├── copilot-interactions.instructions.md
│   │   ├── docs.instructions.md
│   │   ├── hooks.instructions.md
│   │   ├── instructions.instructions.md
│   │   ├── prompts.instructions.md
│   │   └── skills.instructions.md
│   └── prompts/                       # Workflow prompts
│       ├── generate-stories-from-transcript.prompt.md
│       ├── generate-implementation-plan.prompt.md
│       └── execute-implementation-plan.prompt.md
├── docs/
│   ├── stories/                       # Generated user stories (Phase 1 output)
│   │   ├── WATER-TRACKING.md
│   │   ├── REMINDERS.md
│   │   ├── DASHBOARD.md
│   │   └── ...
│   ├── implementation-plans/          # Generated implementation plans (Phase 2 output)
│   │   ├── WATER-TRACKING-impl.md
│   │   ├── REMINDERS-impl.md
│   │   ├── DASHBOARD-impl.md
│   │   └── ...
│   ├── setup/                         # Setup and onboarding guides
│   ├── architecture/                  # System design docs
│   └── reference/                     # API references and data models
├── src/                               # Generated application code (Phase 3 output)
│   ├── components/                    # React components
│   ├── hooks/                         # Custom React hooks
│   ├── services/                      # API & business logic
│   └── tests/                         # Unit, integration, E2E tests
└── package.json                       # Project dependencies
```

---

## Key Concepts

### INVEST Criteria

Every user story must satisfy **all six** criteria:

| Criterion | Definition | Example ✅ | Counter-Example ❌ |
|-----------|-----------|-----------|------------------|
| **Independent** | Can be delivered without other stories | "Track daily water intake" | "Build Timer backend" (depends on frontend) |
| **Negotiable** | Details can be refined during implementation | Acceptance criteria outline the essentials | "Must use Redux" (locks implementation detail) |
| **Valuable** | Delivers clear user or business benefit | "User sees daily goal progress" | "Add database table" (no user value) |
| **Estimable** | Team can size it without deep research | "Add water intake counter" | "Build entire app" (too vague to estimate) |
| **Small** | Fits in one iteration (1–3 days of work) | "Implement login screen" | "Build entire health ecosystem" (too large) |
| **Testable** | Acceptance criteria are concrete | "User can log 8 glasses of water" | "Make the app better" (not verifiable) |

### Vertical Slicing

Stories must deliver **end-to-end user value**, not technical layers.

✅ **Vertical (Good):** "As a user, I want to log water intake for today, so that I can track my hydration."
- Spans: UI → Backend → Database → User sees result
- User value: Immediate tracking capability

❌ **Horizontal (Bad):** "As a developer, I want to design the database schema for habits, so that we have a foundation."
- Spans: Only backend/database layer
- No user value: User can't do anything with this

### Prompt Files

The `.prompt.md` files in `.github/prompts/` are **executable workflows**:

- **generate-stories-from-transcript.prompt.md** — Defines how to extract stories from a transcript
- **generate-implementation-plan.prompt.md** — Defines how to create a detailed implementation guide
- **execute-implementation-plan.prompt.md** — Defines how to write the actual code

You invoke these prompts using `/` commands in Copilot Chat.

### Instruction Files

The `.instructions.md` files in `.github/instructions/` define:

- **Coding standards** — how to write code in this project
- **Copilot interaction rules** — how Copilot should behave
- **Project conventions** — naming, file structure, testing approach

These are applied automatically; you don't need to invoke them.

---

## Quick Start Checklist

- [ ] **Phase 1:** Open Copilot Chat, run `/generate-stories-from-transcript`
- [ ] **Phase 1:** Review generated stories in `docs/stories/`
- [ ] **Phase 1:** Validate stories against INVEST criteria
- [ ] **Phase 2:** Open Copilot Chat, run `/generate-implementation-plan` for each story
- [ ] **Phase 2:** Review generated plans in `docs/implementation-plans/`
- [ ] **Phase 2:** Validate plans are complete and aligned with stories
- [ ] **Phase 3:** Open Copilot Chat, run `/execute-implementation-plan` for each task
- [ ] **Phase 3:** Review generated code, verify it matches the plan
- [ ] **Phase 3:** Run tests and validate against acceptance criteria
- [ ] ✅ **Done:** App is complete and ready to deploy!

---

## Troubleshooting

### Problem: Copilot doesn't recognize the prompt

**Solution:** Make sure you're typing `/` (forward slash) before the prompt name. Copilot Chat searches `.github/prompts/` automatically.

### Problem: Generated stories don't feel right

**Solution:** Go back to the prompt file (`.github/prompts/generate-stories-from-transcript.prompt.md`), review the INVEST criteria and vertical-slicing guidance, and re-run the prompt with clarifications about what features matter most.

### Problem: Implementation plan is too vague

**Solution:** Ask Copilot for more detail on a specific section (components, state management, test scenarios). The prompt supports follow-up questions.

### Problem: Code doesn't match the plan

**Solution:** Provide the implementation prompt with the specific acceptance criteria and task breakdown. The executor prompt will validate implementation against the plan.

---

## Further Reading

For detailed guidance on the customisation system:

- [Agent Roster & Dispatch Rules](.github/instructions/agents.instructions.md) — how the 5-agent system works
- [Copilot Interaction Rules](.github/instructions/copilot-interactions.instructions.md) — approval-first workflow
- [Prompt Files Best Practices](.github/instructions/prompts.instructions.md) — how prompts are structured
- [Instruction Files Best Practices](.github/instructions/instructions.instructions.md) — persistent coding standards
- [Docs Folder Best Practices](.github/instructions/docs.instructions.md) — knowledge base organization

---

## Support

Questions? Consult the instruction files in `.github/instructions/` — they contain the complete ruleset for this workflow.

