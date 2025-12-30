# AI Tools System Prompts & Models Repository

> A comprehensive collection of extracted system prompts, AI model specifications, and tool definitions from leading AI-powered development assistants.

---

## Overview

This repository contains **5,000+ lines** of detailed documentation capturing the internal configuration, system prompts, and tool specifications of three major AI development tools:

| Tool | Primary Model | Purpose |
|------|---------------|---------|
| **v0** | GPT-4o (OpenAI) | Vercel's AI web development assistant |
| **Cursor** | Claude 3.7 Sonnet | AI-powered IDE for pair programming |
| **Manus** | Multi-model Agent | General-purpose AI agent for complex tasks |

---

## Repository Structure

```
system-prompts-and-models-of-ai-tools/
│
├── README.md                    # Repository overview
├── DISCLAIMER.md                # Authenticity disclaimer
├── DOCUMENTATION.md             # This file
│
├── v0.txt                       # v0 complete system prompt (1,447 lines)
├── v0 model.txt                 # v0 AI model specifications (823 lines)
├── v0 tools.txt                 # v0 tool definitions (528 lines)
│
├── cursor agent.txt             # Cursor IDE system prompt (62 lines)
│
└── Manus Agent Tools & Prompt/  # Manus agent documentation
    ├── prompt.txt               # Main system prompt (250 lines)
    ├── tools.json               # Tool definitions JSON (614 lines)
    ├── agent loop                # Agent execution loop (32 lines)
    └── modules                   # Module specifications (205 lines)
```

**Total Size:** ~445 KB across 10 files

---

## Content Breakdown

### 1. v0 by Vercel

v0 is Vercel's AI-powered web development assistant that generates React/Next.js code from natural language descriptions.

#### System Prompt (`v0.txt`)
- **Lines:** 1,447
- **Size:** ~65 KB

**Key Sections:**
- General instructions and capabilities
- Code Project structure and best practices
- Image and media handling specifications
- Diagram rendering (Mermaid, mathematical notation)
- MDX component usage (CodeProject, QuickEdit, DeleteFile, MoveFile)
- Accessibility guidelines (WCAG compliance)
- Refusal policies for harmful content
- Styling conventions (Tailwind CSS, shadcn/ui)
- Dark mode implementation
- Planning and thinking processes

#### AI Model Specifications (`v0 model.txt`)
- **Lines:** 823
- **Size:** ~26 KB

**Technical Details:**
- **Model:** GPT-4o from OpenAI
- **SDK:** Vercel AI SDK (`@ai-sdk/openai`)
- **Core Functions:** `streamText`, `generateText`
- **Features:**
  - Language Model Middleware (guardrails, RAG, caching, logging)
  - Domain knowledge retrieval via RAG
  - `useChat` hook for chatbot implementation
  - Real-time message streaming
  - State management (input, messages, status, error)

#### Tools Documentation (`v0 tools.txt`)
- **Lines:** 528
- **Size:** ~27 KB

**MDX Components:**
| Component | Purpose |
|-----------|---------|
| `CodeProject` | Groups React/Next.js files together |
| `QuickEdit` | Enables rapid inline edits |
| `MoveFile` | Handles file relocation |
| `DeleteFile` | Manages file deletion |
| `AddEnvironmentVariables` | Environment configuration |

**Pre-installed Libraries:**
- Tailwind CSS
- shadcn/ui components
- Lucide React icons
- Next.js framework

---

### 2. Cursor IDE

Cursor is an AI-powered code editor based on VS Code, featuring integrated AI assistance for coding.

#### System Prompt (`cursor agent.txt`)
- **Lines:** 62
- **Size:** ~19 KB

**Capabilities:**
- Pair programming assistance
- Code creation, modification, and debugging
- Semantic code search
- File reading and editing
- Terminal command execution
- Web search integration
- Diff history tracking

**Tool Framework:**
| Tool | Function |
|------|----------|
| `codebase_search` | Semantic search across codebase |
| `read_file` | Read file contents |
| `run_terminal_cmd` | Execute terminal commands |
| `edit_file` | Modify source files |
| `list_dir` | Directory listing |
| `web_search` | Search the web |

---

### 3. Manus Agent

Manus is a sophisticated multi-purpose AI agent designed for complex, multi-step task execution.

#### Main Prompt (`prompt.txt`)
- **Lines:** 250
- **Size:** ~10 KB

**Core Capabilities:**
- Information processing and research
- Content creation and writing
- Problem-solving and analysis
- Coding and development
- Data processing
- Web browsing and interaction

**Supported Languages:**
- JavaScript / TypeScript
- Python
- HTML / CSS
- Shell scripting
- SQL
- PHP / Ruby
- Java / C / C++

#### Agent Loop (`agent loop`)
- **Lines:** 32

**Execution Cycle:**
```
1. Analyze Events     → Parse latest event stream
2. Select Tools       → Choose appropriate tools
3. Wait for Execution → Monitor tool completion
4. Iterate            → Continue until task complete
5. Submit Results     → Deliver final output
6. Enter Standby      → Wait for next task
```

#### Module Specifications (`modules`)
- **Lines:** 205

**Agent Modules:**
| Module | Purpose |
|--------|---------|
| **Planner** | Task decomposition and planning |
| **Knowledge** | Best practices and domain expertise |
| **Datasource** | External data API integration |
| **Event Stream** | Message/Action/Observation processing |

#### Tool Definitions (`tools.json`)
- **Lines:** 614
- **Size:** ~18.5 KB
- **Format:** JSON

**Available Functions:**
```json
{
  "message_notify_user": "Send messages without response",
  "message_ask_user": "Interactive Q&A with user",
  "file_read": "Read file contents (with line ranges)",
  "file_write": "Write/create files",
  "shell_exec": "Execute shell commands",
  "browser_*": "Web browser automation suite"
}
```

---

## Technology Stack Referenced

### Frameworks & Libraries
- **React** - UI component library
- **Next.js** - React meta-framework
- **Tailwind CSS** - Utility-first CSS
- **shadcn/ui** - Component library
- **Lucide React** - Icon library

### AI/ML Integration
- **OpenAI GPT-4o** - Large language model
- **Claude 3.7 Sonnet** - Anthropic's model (Cursor)
- **Vercel AI SDK** - AI integration toolkit
- **RAG** - Retrieval Augmented Generation

### Development Tools
- **TypeScript** - Type-safe JavaScript
- **MDX** - Markdown + JSX
- **Mermaid** - Diagram generation
- **LaTeX/KaTeX** - Mathematical notation

---

## Key Patterns & Insights

### 1. System Prompt Architecture
All three tools share common patterns:
- Clear role definition and persona
- Explicit capability boundaries
- Refusal policies for harmful content
- Structured output formatting
- Context-aware response generation

### 2. Tool Integration
Each tool implements a function-calling pattern:
```
User Request → LLM Analysis → Tool Selection → Execution → Response
```

### 3. Safety Measures
Common safety implementations:
- Content filtering
- Harmful request refusal
- Output validation
- Scope limitations

### 4. Modern Web Focus
Heavy emphasis on:
- Component-based architecture
- Server-side rendering
- Responsive design
- Accessibility (WCAG)
- Dark mode support

---

## File Format Reference

| Extension | Format | Purpose |
|-----------|--------|---------|
| `.txt` | Plain text | System prompts and documentation |
| `.json` | JSON | Structured tool definitions |
| `.md` | Markdown | Repository documentation |
| (none) | Plain text | Module specifications |

---

## Usage Notes

This repository serves as:
1. **Reference Documentation** - Understanding AI tool internals
2. **Research Resource** - Studying prompt engineering patterns
3. **Educational Material** - Learning AI assistant architecture
4. **Comparison Guide** - Analyzing different AI tool approaches

---

## Disclaimer

The contents of this repository represent extracted or reverse-engineered information about commercial AI products. See `DISCLAIMER.md` for authenticity considerations.

---

## Statistics

| Metric | Value |
|--------|-------|
| Total Files | 10 |
| Total Lines | ~3,985 |
| Total Size | ~445 KB |
| Tools Documented | 3 |
| Date Updated | 2025 |

---

## License

This repository is provided for educational and research purposes. The original system prompts and specifications are the intellectual property of their respective companies (Vercel, Cursor, Manus).
