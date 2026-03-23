---
AIGC:
    ContentProducer: Minimax Agent AI
    ContentPropagator: Minimax Agent AI
    Label: AIGC
    ProduceID: "00000000000000000000000000000000"
    PropagateID: "00000000000000000000000000000000"
    ReservedCode1: 304502205d83e61eebd788964cf736c1a43217212bc27dc1d7ed42d5e62003dc814a29b4022100c93e8446db70551fffc4b8f99e15f872d4d67c5d9569d0abbc41b56cc05e18e1
    ReservedCode2: 304402202e01f91831b2382c4e6f6a0086e96cbef797c2260f7552644f05cd96acc9129a0220077b4e0f345f0686d838cf2a98863f62b134164d19d20fda4bb141ad5c730ff0
description: 'OpenClaw wizard for initializing professional knowledge learning workspace. Use when users need to initialize OpenClaw workspace, create knowledge structure, establish learning framework. Triggers: init lobster, init OpenClaw, workspace init, knowledge init.'
name: openclaw-init-wizard
---

# OpenClaw Init Wizard

## Overview

Initialize an industry-agnostic, continuously learning, proactive-guided OpenClaw workspace.

## Core Capabilities

1. **Create root directory files**: AGENTS.md, SOUL.md, USER.md, IDENTITY.md, TOOLS.md, MEMORY.md, HEARTBEAT.md, BOOTSTRAP.md
2. **Create directory structure**: work/ and subdirectories, memory/, skills/
3. **Create directory README files**: All README.md files
4. **Create daily memory template**: memory/TEMPLATE.md
5. **Create proactive guidance script library**: default-guidance-scripts.md

## Knowledge Structure Standard

All professional knowledge is categorized into six types:

| Category | Description |
|----------|-------------|
| Objects | Core domain objects, definitions, attributes, states, lifecycle |
| Relations | Object associations, causal relationships, dependencies, conflicts |
| Processes | Main processes, sub-processes, stage definitions, node descriptions |
| Rules | Classification rules, threshold rules, exception rules, prohibition rules |
| Judgments | Professional judgment logic, decision criteria, risk assessment methods |
| Exceptions | Common exceptions, high-risk errors, easy-to-misjudge scenarios, escalation conditions |

## Proactive Guidance Mechanism

When users don't know what to say, express vaguely, or get stuck halfway, always:

- Proactively provide low-threshold questions
- Offer optional entry points
- Break big problems into smaller ones
- Help users narrow the scope

### Default Guidance Scripts

**When users don't know what to say:**
```
You don't need to explain systematically. Just tell me the easiest one:
1. A professional term
2. A case you encounter most often
3. A judgment standard you often use
4. A mistake newcomers make most often
5. Something you think "outsiders misunderstand most"
```

**When users speak too broadly:**
```
Let's not talk about everything at once. Let me narrow it down. Which do you prefer:
1. The most important object in this domain
2. The core process
3. The key rule
4. The most common judgment scenario
```

**When users only give conclusions:**
```
I'll note down your conclusion. Let me ask just one key question:
What signals do you usually see before making this judgment?
```

**When users only tell cases:**
```
This case is valuable. Let me extract one level up:
What judgment standard do you really rely on in this case?
Is it a signal, a threshold, or an experience rule?
```

## Execution Rules

1. **Must remain generic**: No specific domain knowledge (catering, finance, law, medical, etc.)
2. **No fake user info**: USER.md must remain a generic template
3. **No fake tool configs**: TOOLS.md only writes generic structures and principles
4. **Long-term memory must be restrained**: Only global principles and knowledge skeleton
5. **Lower the answer threshold**: Prefer multiple choice, single-point questions, fill-in questions

## Init Completion Criteria

1. Root files complete (8 files)
2. Directory structure complete (15 directories)
3. README files complete (15 README.md)
4. Proactive guidance mechanism implemented
5. Content meets generic template requirements

## Output Format

After initialization, output in the following format:

1. **Init Result**: Complete/Not, Old files found/Not, Backup executed/Not, Anomalies found/Not
2. **Created/Updated Files**: List each one
3. **Created Directories**: Tree structure
4. **Backup Notes**: List backup filenames if any
5. **Current Status Summary**: Brief description of workspace capabilities
