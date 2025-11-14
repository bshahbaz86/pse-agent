# Product Strategy & Execution Multi-Agent System

## System Overview

This is a multi-agent system designed to generate professional product strategy presentations following a structured take-home project format. The system consists of 5 specialized agents that work sequentially to produce comprehensive product strategy deliverables.

## Agent Roles

1. **Orchestrator Agent** - Project initialization, workflow coordination, and final synthesis
2. **Discovery Agent** - Phase 1: Understanding the Business
3. **Strategy Agent** - Phase 2: Dealing with Data & Insights
4. **Execution Agent** - Phase 3: Strategy & Roadmap
5. **Measurement Agent** - Phase 4: Execution & Validation

## Workflow (Semi-Automated)

### Step 0: Initialization
- **Agent**: Orchestrator
- **Action**: User provides product strategy prompt
- **Output**: Creates project folder inside the `projects/` directory with an auto-generated name (e.g., `projects/spotify-discovery-feature/`)

### Step 1: Understanding the Business
- **Agent**: Discovery Agent
- **Input**: User's product challenge prompt
- **Output**: `01-understanding-the-business.md`
- **Evaluation**: Self-evaluation for completeness
- **Handoff**: Manual trigger to proceed to Strategy Agent

### Step 2: Dealing with Data & Insights
- **Agent**: Strategy Agent
- **Input**: Discovery Agent's output
- **Output**: `02-data-and-insights.md`
- **Evaluation**: Self-evaluation for prioritization logic
- **Handoff**: Manual trigger to proceed to Execution Agent

### Step 3: Strategy & Roadmap
- **Agent**: Execution Agent
- **Input**: Strategy Agent's output
- **Output**: `03-strategy-and-roadmap.md`
- **Evaluation**: Self-evaluation for ROI justification
- **Handoff**: Manual trigger to proceed to Measurement Agent

### Step 4: Execution & Validation
- **Agent**: Measurement Agent
- **Input**: Execution Agent's output
- **Output**: `04-execution-and-validation.md`
- **Evaluation**: Self-evaluation for measurability and rigor
- **Handoff**: Manual trigger to proceed to Orchestrator for synthesis

### Step 5: Synthesis & Final Output
- **Agent**: Orchestrator
- **Input**: All agent outputs (Steps 1-4)
- **Output**: `05-final-synthesis.md` (Complete presentation-ready document)
- **Evaluation**: Final coherence and presentation quality review

## Project Folder Structure

Each new product strategy prompt creates a dedicated project folder inside the git-ignored `projects/` directory:

```
pse-agent/
├── claude.md (this file)
├── orchestrator-agent.md
├── discovery-agent.md
├── strategy-agent.md
├── execution-agent.md
├── measurement-agent.md
├── examples/
│   ├── discovery-example.md
│   ├── strategy-example.md
│   ├── execution-example.md
│   ├── measurement-example.md
│   ├── final-synthesis-example.md
│   └── example-project-structure.md
└── projects/
    └── [project-name]/
        ├── 01-understanding-the-business.md
        ├── 02-data-and-insights.md
        ├── 03-strategy-and-roadmap.md
        ├── 04-execution-and-validation.md
        └── 05-final-synthesis.md
```

## Usage Instructions

### Starting a New Product Strategy Project

**Command**: Provide a product strategy prompt to trigger the Orchestrator Agent

**Example Prompts**:
- "Create a product strategy for improving Netflix's user retention"
- "Develop a feature roadmap for Spotify's podcast discovery"
- "Design a growth strategy for DoorDash's restaurant partnerships"

**Process**:
1. Orchestrator creates the `projects/[project-name]/` folder and initiates Discovery Agent
2. Review Discovery Agent's output (`01-understanding-the-business.md`)
3. Manually confirm to proceed to Strategy Agent
4. Review Strategy Agent's output (`02-data-and-insights.md`)
5. Manually confirm to proceed to Execution Agent
6. Review Execution Agent's output (`03-strategy-and-roadmap.md`)
7. Manually confirm to proceed to Measurement Agent
8. Review Measurement Agent's output (`04-execution-and-validation.md`)
9. Manually confirm for Orchestrator to synthesize final output
10. Receive complete presentation in `05-final-synthesis.md`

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

## Agent Instructions

Detailed instructions for each agent are located in their respective `.md` files:
- See `orchestrator-agent.md` for initialization and synthesis logic
- See `discovery-agent.md` for business understanding deliverables
- See `strategy-agent.md` for data synthesis and prioritization
- See `execution-agent.md` for solution generation and roadmapping
- See `measurement-agent.md` for KPI definition and experimentation design
