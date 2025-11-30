# Product Strategy & Execution Multi-Agent System

A sophisticated multi-agent AI system that generates professional product strategy presentations following a structured product management framework.

## Overview

This system automates the creation of comprehensive product strategy deliverables using 5 specialized AI agents that work sequentially through the four critical phases of product strategy development: Business Understanding, Data & Insights, Strategy & Roadmap, and Execution & Validation.

### What Problem Does This Solve?

Product managers and strategists often spend days or weeks preparing comprehensive product strategy presentations for:
- Product leadership reviews
- Strategic planning sessions
- Feature prioritization exercises
- Stakeholder alignment meetings

This system accelerates that process while maintaining professional quality standards, providing a structured framework that ensures no critical strategic element is overlooked.

## Key Features

- **5 Specialized AI Agents**: Each agent focuses on a specific phase of product strategy
- **Semi-Automated Workflow**: Manual review gates ensure quality at each phase
- **Self-Evaluation Protocol**: Each agent validates its own output before handoff
- **Presentation-Ready Output**: Final synthesis optimized for slide deck conversion
- **Example-Driven**: One-shot learning from reference examples ensures consistent quality
- **Project Organization**: Auto-generated project folders for each strategy engagement (stored under the git-ignored `projects/` directory)

## System Architecture

### The Five Agents

1. **Orchestrator Agent**
   - Initializes projects with auto-generated folder names
   - Coordinates workflow between specialized agents
   - Synthesizes final presentation-ready output
   - Performs superior quality evaluation

2. **Discovery Agent** (Phase 1)
   - Analyzes business context and competitive landscape
   - Defines mission, vision, and strategic goals
   - Identifies target customer segments
   - Produces: `01-understanding-the-business.md`

3. **Strategy Agent** (Phase 2)
   - Synthesizes user research and market data
   - Prioritizes strategic themes using frameworks (RICE, ICE, etc.)
   - Identifies opportunity spaces
   - Produces: `02-data-and-insights.md`

4. **Execution Agent** (Phase 3)
   - Generates solution proposals for top priorities
   - Creates phased roadmap with dependencies
   - Provides ROI justification for recommendations
   - Produces: `03-strategy-and-roadmap.md`

5. **Measurement Agent** (Phase 4)
   - Defines success metrics and KPIs
   - Designs experimentation frameworks
   - Creates measurement dashboards
   - Produces: `04-execution-and-validation.md`

## Installation

### Prerequisites

- **Claude Code** (v0.2.0 or higher)
- Git (for version control)
- Markdown viewer/editor (optional, for reviewing outputs)

### Setup

1. Clone this repository:
```bash
git clone <repository-url>
cd pse-agent
```

2. The agents are pre-configured in `.claude/agents/` and will be automatically loaded by Claude Code:
   - `pse-orchestrator-agent.md`
   - `pse-discovery-agent.md`
   - `pse-strategy-agent.md`
   - `pse-execution-agent.md`
   - `pse-measurement-agent.md`

3. Review example outputs in the `examples/` folder to understand expected deliverable quality

4. Start Claude Code in this directory:
```bash
claude-code
```

## Usage

### Starting a New Product Strategy Project

Simply provide a product strategy prompt to Claude Code. The system will automatically activate the Orchestrator Agent.

#### Example Prompts:

```
"Create a product strategy for improving Netflix's user retention"

"Develop a feature roadmap for Spotify's podcast discovery"

"Design a growth strategy for DoorDash's restaurant partnerships"

"Build a strategy for Airbnb to increase host engagement"

"Create a product plan for LinkedIn's content creator tools"
```

### Workflow

The system follows a semi-automated workflow with manual review gates:

```
User Prompt
    ↓
Step 0: Orchestrator creates project folder
    ↓
Step 1: Discovery Agent → 01-understanding-the-business.md
    ↓ (manual review & approval)
Step 2: Strategy Agent → 02-data-and-insights.md
    ↓ (manual review & approval)
Step 3: Execution Agent → 03-strategy-and-roadmap.md
    ↓ (manual review & approval)
Step 4: Measurement Agent → 04-execution-and-validation.md
    ↓ (manual review & approval)
Step 5: Orchestrator Synthesis → 05-final-synthesis.md
```

### Review & Approval Process

After each agent completes its work:

1. **Agent Self-Evaluation**: The agent provides a confidence score (1-5) and explains its rating
2. **User Review**: Review the generated markdown file
3. **Manual Trigger**: Explicitly approve to proceed to the next agent
4. **Iteration** (optional): Request revisions before moving forward

### Output Structure

Each project creates a dedicated folder under the auto-generated `projects/` directory:

```
projects/
└── [project-name]/
    ├── 01-understanding-the-business.md   # Discovery Agent output
    ├── 02-data-and-insights.md            # Strategy Agent output
    ├── 03-strategy-and-roadmap.md         # Execution Agent output
    ├── 04-execution-and-validation.md     # Measurement Agent output
    └── 05-final-synthesis.md              # Final presentation-ready doc
```

The `projects/` directory is managed entirely by the multi-agent workflow and is git-ignored so your repository stays clean.

## Quality Standards

### Self-Evaluation Protocol

Each agent evaluates its output using:
- **Confidence Score**: 1-5 scale (5 = highest confidence)
- **Rationale**: Explanation of strengths and potential gaps
- **Readiness Check**: Confirmation that output meets phase requirements

### Orchestrator Final Evaluation

The Orchestrator performs a comprehensive review checking:
- **Mission Alignment**: Strategy connects to stated company mission
- **Data Foundation**: Proposed solutions reference prioritized themes
- **Presentation Readiness**: Logical flow for conversion to slide deck
- **Coherence**: Consistency across all five documents

## Examples

The `examples/` folder contains reference deliverables:

- `discovery-example.md` - Sample business understanding analysis
- `strategy-example.md` - Sample data synthesis and prioritization
- `execution-example.md` - Sample roadmap and solutions
- `measurement-example.md` - Sample KPIs and experiment designs
- `final-synthesis-example.md` - Sample complete presentation
- `example-project-structure.md` - Full project walkthrough

These examples serve as one-shot learning references for the agents to understand expected format, depth, and structure.

## Use Cases

### Strategic Planning Sessions
Rapidly prototype product strategies for team alignment and stakeholder buy-in.

### Feature Prioritization
Systematically evaluate and prioritize feature opportunities using data-driven frameworks.

### Competitive Analysis
Structure competitive landscape analysis within broader product strategy context.

### Quarterly Planning
Create presentation-ready strategic plans for quarterly business reviews.

## Project Structure

```
pse-agent/
├── README.md                          # This file
├── CLAUDE.md                          # System instructions for Claude Code
├── .claude/                           # Claude Code configuration
│   └── agents/                        # Multi-agent system definitions
│       ├── pse-orchestrator-agent.md  # Orchestrator agent
│       ├── pse-discovery-agent.md     # Discovery agent (Phase 1)
│       ├── pse-strategy-agent.md      # Strategy agent (Phase 2)
│       ├── pse-execution-agent.md     # Execution agent (Phase 3)
│       └── pse-measurement-agent.md   # Measurement agent (Phase 4)
├── examples/                          # Reference examples
│   ├── discovery-example.md
│   ├── strategy-example.md
│   ├── execution-example.md
│   ├── measurement-example.md
│   ├── final-synthesis-example.md
│   ├── summarize-prompt.md
│   └── projects/                      # Complete example projects
│       └── guild-data-ai-ep-satisfaction/
└── projects/                          # Auto-created, git-ignored outputs
    └── [project-name]/                # Contains the 01-06 deliverables
```

## Technical Details

### Agent Coordination
- **Auto-Invocation**: Claude Code automatically invokes the right agent based on workflow state
- **Handoff Protocol**: Explicit manual confirmation required between agents (configurable)
- **Context Passing**: Each agent reads previous outputs to maintain continuity
- **State Management**: Project folder serves as shared state across agents
- **Tool Access**: Agents have access to Read, Write, WebSearch, WebFetch, and Bash tools

### Output Format
- **Markdown**: All deliverables in GitHub-flavored markdown
- **Presentation-Ready**: Structured for easy conversion to slide decks
- **Version Control**: Each deliverable is a standalone file for easy tracking

## Best Practices

1. **Provide Context**: Include relevant product/company details in your initial prompt
2. **Review Each Phase**: Take time to review and validate each deliverable before proceeding
3. **Iterate When Needed**: Request revisions to any phase before moving forward
4. **Reference Examples**: Check example files to understand expected output quality
5. **Save Final Synthesis**: The `05-final-synthesis.md` is your presentation-ready deliverable

## Limitations

- System generates strategy based on general product knowledge and prompt context
- Does not have access to proprietary company data or metrics
- Requires human judgment for final validation and adaptation
- Best used as a strategic framework accelerator, not a replacement for human strategy

## Future Enhancements

- Parallel agent execution where dependencies allow
- Integration with slide deck generation tools
- Custom framework templates (beyond RICE/ICE)
- Competitive intelligence data integration
- Team collaboration features

## Contributing

Contributions welcome! Areas for improvement:
- Additional example projects
- Enhanced agent prompts
- New evaluation criteria
- Integration with product management tools

## License

[Specify your license here]

## Support

For questions, issues, or feedback:
- Open an issue in this repository
- Review `claude.md` for detailed system instructions
- Check `examples/` folder for reference implementations

---

Built with Claude Code - Anthropic's AI-powered product strategy system
