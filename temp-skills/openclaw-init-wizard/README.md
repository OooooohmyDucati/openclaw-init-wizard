---
AIGC:
    ContentProducer: Minimax Agent AI
    ContentPropagator: Minimax Agent AI
    Label: AIGC
    ProduceID: "00000000000000000000000000000000"
    PropagateID: "00000000000000000000000000000000"
    ReservedCode1: 304502205433cace1c60da69750aa7b398e4aa901220f03030e67b7ba33e67d780def83b022100b25265abd8ab58838d08460123501a3d54ed0cda639c118993261065e8d63088
    ReservedCode2: 3045022100cbe82110aa1f4475e518f2065a83c930c0b1710f7da59a70a4dc0720ecac7ca602202010274a5b5de665e056e635190e4a8fcafe8b591211f0f70011a1bb6698d6ae
---

# OpenClaw Init Wizard

An Agent Skill for initializing professional knowledge learning workspace with proactive guidance capabilities.

## Overview

This skill helps AI agents initialize an industry-agnostic, continuously learning, and proactive-guided OpenClaw workspace. It's designed to help users systematically build professional knowledge structures through guided conversations.

## What is OpenClaw?

OpenClaw is a professional knowledge learning framework that transforms scattered experiences into structured, reusable, explainable, and teachable knowledge systems. The "lobster" agent actively guides users to express their expertise through low-threshold questions and continuous knowledge feeding.

## Features

- **Workspace Initialization**: Creates complete directory structure with 8 root files and 15 subdirectories
- **Knowledge Structure**: Implements 6-category knowledge framework (Objects, Relations, Processes, Rules, Judgments, Exceptions)
- **Proactive Guidance**: Active引导机制 helps users express knowledge when stuck
- **Daily Memory**: Built-in daily log templates for continuous learning
- **Generic Template**: Industry-agnostic, ready for any professional domain

## Knowledge Structure

All professional knowledge is categorized into:

| Category | Description |
|----------|-------------|
| Objects | Core domain objects, definitions, attributes, states |
| Relations | Object associations, causal relationships, dependencies |
| Processes | Main processes, sub-processes, stage definitions |
| Rules | Classification rules, threshold rules, exception rules |
| Judgments | Decision criteria, risk assessment methods |
| Exceptions | Common errors, high-risk boundaries, escalation conditions |

## Installation

### Using skills CLI

```bash
npx skills add openclaw-init-wizard
```

### Manual Installation

Copy the `SKILL.md` file to your agent's skills directory.

## Usage

When users need to initialize an OpenClaw workspace, trigger with:

- "Initialize OpenClaw workspace"
- "Init lobster"
- "Initialize knowledge structure"
- "Set up learning framework"

## Generated Workspace Structure

```
├── AGENTS.md          # Agent working rules
├── SOUL.md            # Agent personality & values
├── USER.md            # User profile template
├── IDENTITY.md        # Agent identity
├── TOOLS.md           # Tools configuration
├── MEMORY.md          # Long-term memory
├── HEARTBEAT.md      # Active reminder system
├── BOOTSTRAP.md       # Initialization sequence
├── work/              # Professional knowledge
│   ├── 00-domain-overview/
│   ├── 01-objects-and-terms/
│   ├── 02-relations-and-boundaries/
│   ├── 03-processes-and-stages/
│   ├── 04-rules-and-standards/
│   ├── 05-judgment-criteria/
│   ├── 06-case-library/
│   ├── 07-exceptions-and-misjudgments/
│   ├── 08-expression-and-teaching/
│   ├── 09-iteration-records/
│   ├── reports/
│   └── tmp/
├── memory/            # Daily logs
└── skills/            # Installed skills
```

## Proactive Guidance Scripts

The skill includes built-in guidance scripts for when users:

- Don't know what to say
- Speak too broadly
- Only give conclusions
- Only tell cases
- Get stuck mid-conversation

## For Users

This skill is designed for professionals who want to:

- Systematically organize domain knowledge
- Build reusable knowledge bases
- Improve decision-making through structured thinking
- Pass on expertise effectively

## License

MIT License

## Contributing

Contributions welcome! Please submit issues or pull requests.
