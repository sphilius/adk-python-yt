# CLAUDE.md - Google ADK Python Development Guide

## Project Overview

**Google ADK (Agent Development Kit)** is an open-source, code-first Python framework for building, evaluating, and deploying sophisticated AI agents. It's maintained by Google LLC and provides a modular, flexible architecture that's model-agnostic and cloud-native.

**Repository:** `google/adk-python` (mirrored at `/home/user/adk-python-yt`)
**License:** Apache 2.0
**Current Version:** 0.5.0 (as of May 2025)
**Release Cadence:** Weekly releases to PyPI

---

## Purpose and Core Value Proposition

ADK was designed to address a critical gap in the AI development ecosystem: **making agent development feel like software development**. Key objectives:

1. **Code-First Development** - Define agent logic, tools, and orchestration directly in Python for ultimate flexibility, testability, and version control
2. **Model and Deployment Agnostic** - Works with Gemini, Claude, LiteLLM (multi-model), and supports deployment on Cloud Run, Vertex AI, or anywhere
3. **Enterprise-Ready** - Production-grade infrastructure including sessions, memory, artifacts, code execution, observability (OpenTelemetry)
4. **Sophisticated Multi-Agent Systems** - Support for simple agents to complex hierarchies with agent-to-agent communication and coordination
5. **Rich Tool Ecosystem** - 64+ pre-built tools integrating with Google APIs, OpenAPI specs, MCP, LangChain, CrewAI, and custom functions

---

## What's Been Done

### Core Architecture (Completed)
- ✅ **Agent Framework** - Base agent classes with support for LLM-powered agents, control flow agents (sequential, parallel, loop), and specialized agents (LangGraph, Remote, MCP)
- ✅ **Tool System** - Comprehensive tool architecture supporting function tools, API tools (OpenAPI/Google APIs), MCP tools, and specialized integrations
- ✅ **LLM Integration Layer** - Unified interface supporting Gemini (GoogleLlm), Claude (AnthropicLlm), and multi-model support (LiteLlm)
- ✅ **Execution Engine** - Async-first runner with function calling loops, error handling, and callback support
- ✅ **State Management** - Session, memory, and artifact services with multiple backends (in-memory, SQL database, Google Cloud)

### Feature Development (v0.1-v0.5)
- ✅ **Agent Types** - Single agents, multi-agent systems, agent transfer/delegation, specialized agents
- ✅ **Callback System** - Agent callbacks, model callbacks, tool callbacks (before/after) with chaining support (v0.5.0)
- ✅ **Async Support** - Async/await throughout, async callbacks, async evaluation functions (v0.5.0)
- ✅ **Code Execution** - Built-in safe code execution with multiple backends (local unsafe, Docker container, Vertex AI)
- ✅ **Web Development UI** - Full-featured web interface for testing, debugging, and showcasing agents with:
  - Live agent invocation
  - Function call visualization
  - Session management
  - WebSocket-based streaming
  - Audio/video support (experimental)
- ✅ **CLI Tools** - Complete CLI (`adk` command) with:
  - `adk create` - Interactive agent creation wizard
  - `adk web` - Development server with web UI
  - `adk run` - Direct agent execution
  - `adk deploy` - Cloud deployment (Cloud Run, Vertex AI)
  - `adk eval` - Agent evaluation framework
- ✅ **Evaluation Framework** - Built-in evaluation system with metrics and test sets
- ✅ **Authentication** - OAuth, API key, and credential management
- ✅ **Observability** - OpenTelemetry integration for distributed tracing
- ✅ **Agent-to-Agent Communication** - AgentTool and RemoteAgent for A2A protocol integration
- ✅ **Input Transcription** - Support for live/streaming audio transcription (v0.5.0)
- ✅ **MCPToolset** - Full Model Context Protocol integration with dynamic toolset support

### Infrastructure & DevOps
- ✅ **CI/CD Pipeline** - GitHub Actions with Python 3.9-3.13 testing, code formatting checks
- ✅ **Build System** - Flit-based build with PyPI distribution
- ✅ **Documentation** - Comprehensive docs at https://google.github.io/adk-docs/
- ✅ **Test Coverage** - 118 test files with pytest, async support, integration tests
- ✅ **Environment Management** - .env file support, secrets management

---

## What's Worked Well

### ✅ Architecture & Design
1. **Modular Design** - Clean separation of concerns (agents, tools, models, flows, sessions) makes it easy to extend
2. **Async-First** - Proper async/await throughout eliminates callback hell and improves performance
3. **Pydantic Validation** - Strong type safety and validation across the framework
4. **Callback Chain Pattern** - Elegant way to intercept and modify behavior at multiple points
5. **Tool Abstraction** - BaseTool interface allows seamless integration of any tool type (function, API, MCP, etc.)

### ✅ Developer Experience
1. **Web Development UI** - Drastically reduces local development time with live agent testing
2. **Code-First Approach** - Python-only configuration means everything is versionable, testable, IDEs provide autocomplete
3. **Rich CLI** - Well-designed command-line tools (`adk create`, `adk web`, `adk eval`) lower barrier to entry
4. **Clear Documentation** - Good guides and examples for common use cases
5. **Extensibility** - Framework is designed for customization at every level

### ✅ Production Readiness
1. **Multiple Backends** - Choice of session/memory/artifact storage (in-memory, SQL, Cloud)
2. **Code Execution Safety** - Multiple execution strategies from unsafe local to safe containerized
3. **Cloud Integration** - Native support for Vertex AI and Cloud Run
4. **Error Handling** - Comprehensive error capture and display in UI and logs
5. **OpenTelemetry** - Production observability out of the box

### ✅ Community & Ecosystem
1. **Weekly Releases** - Active development with regular updates to PyPI
2. **Multiple LLM Support** - Works with Gemini, Claude, and other models via LiteLLM
3. **Third-Party Integrations** - Deep integration with LangChain, CrewAI, MCP ecosystem
4. **Sample Repository** - https://github.com/google/adk-samples provides working examples

---

## Known Issues & Challenges

### 🟡 Active Issues in Codebase
1. **TODO Comments** - 30+ TODO/FIXME comments scattered throughout codebase indicating:
   - Incomplete features (e.g., `transfer_to_agent_tool.py`)
   - Temporary solutions awaiting proper implementation (e.g., MCPTool agent.py interface noted as "temp solution")
   - Known workarounds for edge cases
   - **Impact:** Low-to-medium; most are non-blocking feature enhancements

2. **OpenAPI Tool Parsing Issues** - Multiple fixes in recent releases for:
   - Parameter.required being None
   - JSON schema format issues with nested structures
   - Type conversions for Anthropic models
   - **Status:** Largely resolved in v0.5.0 but may have edge cases

3. **MCPToolset Integration** - Recently refactored to use latest Toolset interface:
   - Previous versions had compatibility issues
   - Now requires adaptation for agents using MCPToolset
   - **Impact:** Low if using current versions; medium for legacy code

### 🟡 Known Limitations
1. **Artifact Service Async Breaking Change** - v0.5.0 made artifact/memory services async-first
   - Requires code changes for existing agents
   - Some workarounds needed for sync contexts
   - **Mitigation:** `asyncio.run()` wrapper available

2. **Database Varchar Limits** - MySQL requires VARCHAR length specification
   - String fields have max sizes to avoid "key too long" errors
   - May affect very long session data or metadata
   - **Mitigation:** Documentation exists; defaults work for most cases

3. **Function Tool Mandatory Arguments** - FunctionTool validates all required args are provided
   - Can fail silently if LLM forgets arguments
   - Error messages improved but edge cases remain
   - **Mitigation:** Clear prompting and tool descriptions help

4. **Live/Streaming Audio Support** - Marked as experimental
   - May have stability issues in production
   - Feature is relatively new (v0.5.0)
   - **Status:** Active development

### 🔴 Design Debt
1. **Copybara Imports** - Many recent commits show "Copybara import of the project" indicating internal Google sync process
   - Some history/attribution may be obfuscated
   - Can make bisecting issues harder
   - **Impact:** Low for external contributors; internal-only concern

2. **Temp Interfaces** - MCP agent interface noted as "temp solution subject to change"
   - Indicates API instability in newer integrations
   - Should avoid building heavily on these APIs until stabilized

---

## What's Next To Do

### 🎯 High Priority (Next Sprint)
1. **Resolve Remaining TODOs** (~30 items)
   - Audit each TODO comment in src/
   - Convert to GitHub issues or implement
   - Priority: Critical and High severity only
   - Files to focus: `tools/`, `flows/`, `agents/`

2. **Stabilize MCPToolset Interface**
   - Finalize the "temp solution" for MCP agent interface
   - Write comprehensive integration tests
   - Update migration guide for users
   - Estimated: 2-3 PRs worth of work

3. **Edge Case Testing for OpenAPI Tool**
   - Create test suite for parameter edge cases
   - Test with real-world OpenAPI specs
   - Improve error messages
   - Estimated: 1 PR

4. **Documentation Updates**
   - Update samples for v0.5.0 breaking changes
   - Add async migration guide for artifact services
   - Create troubleshooting guide for common issues
   - Estimated: 3-4 docs

### 🎯 Medium Priority (This Quarter)
1. **Production Hardening**
   - Performance profiling and optimization (especially async overhead)
   - Memory leak testing for long-running agents
   - Connection pool management for database sessions
   - Estimated: 2-3 PRs

2. **Evaluation Framework Enhancements**
   - More evaluation metrics (F1, precision, recall for classifications)
   - Batch evaluation improvements
   - Cost tracking/optimization
   - Estimated: 2 PRs

3. **Live Audio/Video Stabilization**
   - Bug fixes and robustness improvements
   - Better error handling for streaming
   - Timeout and reconnection logic
   - Estimated: 2-3 PRs

4. **Agent Visualization Improvements**
   - Better graph rendering for complex agent hierarchies
   - Interactive debugging in web UI
   - Tool dependency visualization
   - Estimated: 2-3 PRs

### 🎯 Low Priority (Future Roadmap)
1. **Alternative LLM Providers**
   - Native support for more providers (Mistral, Together AI, etc.)
   - Plugin architecture for third-party LLMs
   - Estimated: 1 PR per provider

2. **Advanced Orchestration**
   - Dynamic agent creation at runtime
   - Agent marketplace/registry
   - Distributed multi-machine agent execution
   - Estimated: 1+ quarter of work

3. **Developer Tools**
   - VS Code extension for agent development
   - Agent profiler for debugging performance
   - Local Vertex AI emulation
   - Estimated: 1-2 PRs per tool

4. **Ecosystem Integrations**
   - Integration with more third-party tools
   - Marketplace plugins
   - Custom model providers
   - Estimated: Ongoing

---

## Architecture & Key Components

### Agent Execution Flow
```
User Code
  ↓
Runner.run(agent, input)
  ↓
InvocationContext (execution state)
  ↓
BaseAgent.invoke() → LlmAgent.invoke()
  ↓
LLM Flow (AutoFlow/SingleFlow)
  ↓
LLM Model API Call
  ↓
Function Calling Loop
  ├─ Tool Selection
  ├─ Before Tool Callbacks
  ├─ Tool Execution
  ├─ After Tool Callbacks
  └─ Response Processing
  ↓
State Services
  ├─ Sessions (save conversation)
  ├─ Memory (RAG/context)
  └─ Artifacts (file storage)
  ↓
Events & Telemetry
  ↓
Response to User
```

### Key Classes & Patterns
- **Agents**: `BaseAgent` → `LlmAgent` (primary), `LoopAgent`, `ParallelAgent`, `SequentialAgent`, `LangGraphAgent`, `RemoteAgent`
- **LLMs**: `BaseLlm` → `GoogleLlm`, `AnthropicLlm`, `LiteLlm`
- **Tools**: `BaseTool` → `FunctionTool`, `GoogleApiTool`, `MCPTool`, `OpenAPITool`, etc.
- **Flows**: `BaseLlmFlow` → `AutoFlow` (multi-agent), `SingleFlow`, `BasicFlow`
- **Services**: `BaseSessionService`, `BaseMemoryService`, `BaseArtifactService` (multiple implementations)

---

## Development Setup

### Quick Start
```bash
# Clone and setup
git clone https://github.com/google/adk-python.git
cd adk-python
python -m venv .venv && source .venv/bin/activate

# Install dev dependencies
pip install uv  # Fast package manager
uv sync --all-extras

# Run tests
uv run pytest ./tests/unittests

# Start dev server
uv run adk web samples_for_testing/hello_world

# Format code
uv run pyink --config pyproject.toml ./src
```

### Testing
- **Framework**: pytest with asyncio support
- **Test Files**: 118 files in `tests/unittests` and `tests/integration`
- **CI/CD**: Runs on Python 3.9, 3.10, 3.11 via GitHub Actions
- **Coverage**: Good coverage of core functionality; some integration tests require Google Cloud setup

### Key Configuration Files
- `pyproject.toml` - Project metadata, dependencies, build config
- `pylintrc` - Linting rules (Google style, line length 80)
- `.github/workflows/` - CI/CD automation
- `.env` - Environment variables (not committed)

---

## Current Status (Branch: claude/add-project-documentation-01ToH3ktBk8MxXoNPhFfN5d5)

**Purpose**: Project documentation and knowledge base improvements

**Current Work**: Creating comprehensive documentation for developers working with ADK

**Latest Commits** (as of May 8, 2025):
- `8c78945` - Update MCP agent to use latest toolset interface
- `7dffb59` - Adapt MCP toolset to latest Toolset interface
- `4d7298e` - Add toolset base class and allow llm agent to accept toolset as tools
- `8963300` - Add unit tests for CLI functionality

**Status**: Active development with weekly releases

---

## How To Contribute

### Code Changes
1. Fork the repository or create a feature branch (`claude/` prefix for Claude Code sessions)
2. Install dev dependencies: `uv sync --all-extras`
3. Make changes following Google style guide (80 char lines)
4. Write tests for new functionality
5. Run tests: `uv run pytest ./tests/unittests`
6. Format code: `uv run pyink --config pyproject.toml ./src`
7. Submit PR with clear description of changes

### Key Files for Contributors
- `CONTRIBUTING.md` - Detailed contribution guidelines
- `contributing/` - Additional contribution documentation
- Note: CLA (Contributor License Agreement) required

### Code Style
- **Language**: Python 3.9+ (3.13 compatible)
- **Formatter**: pyink (Google style, 80 char lines)
- **Type Hints**: Full type hints required
- **Async**: Prefer async/await over callbacks
- **Validation**: Use Pydantic for input validation

---

## Resources

- **Official Docs**: https://google.github.io/adk-docs/
- **GitHub Repo**: https://github.com/google/adk-python
- **Sample Projects**: https://github.com/google/adk-samples
- **Reddit Community**: r/agentdevelopmentkit
- **PyPI**: `pip install google-adk`
- **Issue Tracking**: GitHub Issues
- **Contributing**: See CONTRIBUTING.md and contributing/ directory

---

## Development Notes

### Common Development Tasks

#### Adding a New Tool
1. Extend `BaseTool` class
2. Implement `execute()` and `get_schema()` methods
3. Add type hints and docstrings
4. Create unit tests in `tests/unittests/tools/`
5. Add integration test if using external service
6. Document in tool's docstring with examples

#### Adding LLM Support
1. Extend `BaseLlm` class
2. Implement required methods (invoke, stream, etc.)
3. Handle model-specific response formats
4. Add model to registry in `models/registry.py`
5. Create unit tests with mocking
6. Test with actual model if possible

#### Creating an Agent
1. Extend `BaseAgent` or use `LlmAgent` directly
2. Define tools via `tools=[]` parameter
3. Set instruction/description
4. Configure callbacks if needed
5. Use `Runner` to execute
6. Optionally persist with SessionService

### Debugging Tips
- Enable telemetry: Set OpenTelemetry environment variables
- Use `.env` file for sensitive configuration
- Web UI (`adk web`) shows full execution trace
- Check `InvocationContext` for execution state
- Use `print()` or proper logging in tools
- Run single test: `uv run pytest tests/unittests/test_file.py::test_name`

### Performance Considerations
- Async execution provides non-blocking I/O
- Tool calls can be parallelized where safe
- Session/memory services should use appropriate backend (in-memory for dev, SQL for production)
- Code execution has overhead; use container executor in production
- Artifact storage affects agent memory/context size

---

## Glossary

- **Agent** - Autonomous entity that can perceive environment, decide actions, and execute tools
- **Tool** - Capability/skill an agent can invoke (function, API, search, code execution)
- **Flow** - Execution strategy (AutoFlow for multi-agent, SingleFlow for single agent)
- **Callback** - Hook executed before/after model or tool execution
- **Session** - Persisted conversation history and state
- **Memory** - Context/knowledge base for agents (RAG-backed)
- **Artifact** - Files/data artifacts stored for agents
- **Toolset** - Group of related tools (e.g., MCPToolset)
- **Runner** - Orchestration engine that executes agents
- **InvocationContext** - State container for a single agent execution
- **LLM** - Large Language Model (Gemini, Claude, etc.)
- **MCP** - Model Context Protocol for tool integration
- **A2A** - Agent-to-Agent communication protocol

---

**Last Updated**: November 16, 2025
**Version**: 0.5.0+ (development)
**Status**: Active development with weekly releases
