# Product Strategy & Execution Multi-Agent System

## System Overview

This is a multi-agent system designed to generate professional product strategy presentations following a structured take-home project format. The system consists of 5 specialized agents that work sequentially to produce comprehensive product strategy deliverables.

## Agent Roles

1. **Orchestrator Agent** - Project initialization, workflow coordination, synthesis, and summary generation
2. **Discovery Agent** - Phase 1: Understanding the Business
3. **Strategy Agent** - Phase 2: Dealing with Data & Insights
4. **Execution Agent** - Phase 3: Strategy & Roadmap
5. **Measurement Agent** - Phase 4: Execution & Validation
6. **Summary Agent** - Phase 5: Analysis & Summary Generation

## Workflow (Flexible Automation)

### Step 0: Initialization
- **Agent**: Orchestrator
- **Action**: User provides product strategy prompt
- **Output**: Creates project folder inside the `examples/projects/` directory with an auto-generated name (e.g., `examples/projects/spotify-discovery-feature/`)

### Step 1: Understanding the Business
- **Agent**: Discovery Agent
- **Input**: User's product challenge prompt
- **Output**: `01-understanding-the-business.md`
- **Evaluation**: Self-evaluation for completeness
- **Handoff Options**:
  - **Manual**: Review output and confirm to proceed to Strategy Agent
  - **Autonomous**: Auto-proceed to next step without user intervention

### Step 2: Dealing with Data & Insights
- **Agent**: Strategy Agent
- **Input**: Discovery Agent's output
- **Output**: `02-data-and-insights.md`
- **Evaluation**: Self-evaluation for prioritization logic
- **Handoff Options**:
  - **Manual**: Review output and confirm to proceed to Execution Agent
  - **Autonomous**: Auto-proceed to next step without user intervention

### Step 3: Strategy & Roadmap
- **Agent**: Execution Agent
- **Input**: Strategy Agent's output
- **Output**: `03-strategy-and-roadmap.md`
- **Evaluation**: Self-evaluation for ROI justification
- **Handoff Options**:
  - **Manual**: Review output and confirm to proceed to Measurement Agent
  - **Autonomous**: Auto-proceed to next step without user intervention

### Step 4: Execution & Validation
- **Agent**: Measurement Agent
- **Input**: Execution Agent's output
- **Output**: `04-execution-and-validation.md`
- **Evaluation**: Self-evaluation for measurability and rigor
- **Handoff Options**:
  - **Manual**: Review output and confirm to proceed to Orchestrator for synthesis
  - **Autonomous**: Auto-proceed to next step without user intervention

### Step 5: Synthesis & Final Output
- **Agent**: Orchestrator
- **Input**: All agent outputs (Steps 1-4)
- **Output**: `05-final-synthesis.md` (Complete presentation-ready document)
- **Evaluation**: Final coherence and presentation quality review
- **Handoff Options**:
  - **Manual**: Review synthesis and confirm to proceed to Summary Analysis
  - **Autonomous**: Auto-proceed to final summary without user intervention

### Step 6: Analysis & Summary Generation
- **Agent**: Summary Agent (Orchestrator)
- **Input**: All previous outputs (Steps 1-5)
- **Output**: `06-executive-summary.md` (Concise findings per summarize-prompt.md template)
- **Content**:
  1. Company Mission & North Star Metric (25 words max)
  2. Ecosystem Breakdown (25 words max)
  3. User Segments MECE (25 words max)
  4. User Journey & Pain Points (25 words max)
  5. Prioritized Solutions (25 words max)
  6. Solutions, Execution Plan & Measurement (25 words max)
- **Evaluation**: Summary completeness and alignment with source materials

## Project Folder Structure

Each new product strategy prompt creates a dedicated project folder inside the git-ignored `projects/` directory:

```
pse-agent/
├── CLAUDE.md (this file)
├── README.md
├── .claude/
│   └── agents/
│       ├── pse-orchestrator-agent.md
│       ├── pse-discovery-agent.md
│       ├── pse-strategy-agent.md
│       ├── pse-execution-agent.md
│       └── pse-measurement-agent.md
├── examples/
│   ├── discovery-example.md
│   ├── strategy-example.md
│   ├── execution-example.md
│   ├── measurement-example.md
│   ├── final-synthesis-example.md
│   ├── summarize-prompt.md (summary template)
│   └── example-project-structure.md
└── projects/
    └── [project-name]/
        ├── 01-understanding-the-business.md
        ├── 02-data-and-insights.md
        ├── 03-strategy-and-roadmap.md
        ├── 04-execution-and-validation.md
        ├── 05-final-synthesis.md
        └── 06-executive-summary.md
```

## Usage Instructions

### Starting a New Product Strategy Project

**Command**: Provide a product strategy prompt to trigger the Orchestrator Agent

**Example Prompts**:
- "Create a product strategy for improving Netflix's user retention"
- "Develop a feature roadmap for Spotify's podcast discovery"
- "Design a growth strategy for DoorDash's restaurant partnerships"

**Process - Choose Your Workflow**:

**Option A: Manual Step-by-Step Review (Default)**
1. Orchestrator creates the `projects/[project-name]/` folder and initiates Discovery Agent
2. Review Discovery Agent's output (`01-understanding-the-business.md`)
3. Manually confirm to proceed to Strategy Agent
4. Review Strategy Agent's output (`02-data-and-insights.md`)
5. Manually confirm to proceed to Execution Agent
6. Review Execution Agent's output (`03-strategy-and-roadmap.md`)
7. Manually confirm to proceed to Measurement Agent
8. Review Measurement Agent's output (`04-execution-and-validation.md`)
9. Manually confirm for Orchestrator to synthesize final output
10. Review Orchestrator's synthesis (`05-final-synthesis.md`)
11. Manually confirm to generate executive summary
12. Receive concise findings in `06-executive-summary.md`

**Option B: Fully Autonomous (Run to Completion)**
1. Orchestrator creates the `projects/[project-name]/` folder and initiates Discovery Agent
2. System automatically proceeds through all steps (Discovery → Strategy → Execution → Measurement → Synthesis)
3. Receives complete presentation in `05-final-synthesis.md` and concise summary in `06-executive-summary.md`
   - No manual review or confirmation required between steps
   - User receives notification when complete

**Option C: Hybrid (Autonomous with Final Review)**
1. Orchestrator creates the `projects/[project-name]/` folder and initiates Discovery Agent
2. System automatically proceeds through all analysis steps
3. User reviews final synthesis (`05-final-synthesis.md`)
4. User confirms to generate executive summary
5. Receive concise findings in `06-executive-summary.md`

## Quality Standards

### Self-Evaluation Protocol
Each agent must self-evaluate before handoff using a confidence score (1-5, 5 being best) and explain the rating.

### Orchestrator Final Evaluation
The Orchestrator performs a superior/final review checking:
- **Mission Alignment**: Strategy connects to company mission
- **Data Foundation**: Solutions reference prioritized themes
- **Presentation Readiness**: Logical sequencing for slide conversion

## Example Reference

All agents should reference the example files in `/examples/` for one-shot learning to understand expected output format, depth, and structure.

## Agent Architecture

The system uses Claude Code's agent framework with 5 specialized agents located in `.claude/agents/`:

- **pse-orchestrator-agent** - Project initialization, workflow coordination, synthesis, and summary generation
- **pse-discovery-agent** - Business understanding and foundational context (Phase 1)
- **pse-strategy-agent** - Data synthesis and theme prioritization (Phase 2)
- **pse-execution-agent** - Solution generation and roadmap planning (Phase 3)
- **pse-measurement-agent** - KPI definition and experimentation design (Phase 4)

Each agent is automatically invoked by Claude Code based on the workflow state. Agents have access to necessary tools (Read, Write, WebSearch, Bash) to complete their phase deliverables autonomously.

See `examples/summarize-prompt.md` for executive summary template and format guidelines.

## Summary Generation Process

The new Step 6 analyzes all outputs and generates a concise 6-section executive summary:

1. **Company Mission & North Star Metric** - Summarize mission and primary metric (25 words)
2. **Ecosystem Breakdown** - Map stakeholders and their intentions (25 words)
3. **User Segments MECE** - Define segments with motivators (25 words)
4. **User Journey & Pain Points** - Journey path and top pain points (25 words)
5. **Prioritized Solutions** - Short-term and long-term solutions (25 words)
6. **Solutions, Execution Plan & Measurement** - Implementation roadmap and KPIs (25 words)

**Reference**: See `examples/summarize-prompt.md` for template, examples, and detailed guidelines.
