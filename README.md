<p align="center">
  <img src="assets/cerebras-logo.png" alt="Cerebras" width="400">
</p>

<h1 align="center">Cerebras Code CLI</h1>

<p align="center"><strong>The blazing-fast AI coding agent for the terminal — powered by Cerebras inference.</strong></p>

<p align="center">
  <em>Fork of <a href="https://github.com/sst/opencode">OpenCode</a>, adapted for Cerebras's lightning-fast inference.</em>
</p>

<p align="center">
  <img src="assets/screenshot.png" alt="Cerebras Code CLI Screenshot" width="700">
</p>

---

## Installation

### Global Installation (Recommended)

Install globally to use the `ccc` command anywhere:

```bash
# Clone the repository
git clone https://github.com/kevint-cerebras/cerebras-code-cli.git
cd cerebras-code-cli

# Install dependencies
bun install

# Link globally
bun link
```

**Add to PATH** (if not already):

```bash
# For zsh (macOS default)
echo 'export PATH="$HOME/.bun/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc

# For bash
echo 'export PATH="$HOME/.bun/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

Now you can use `ccc` from anywhere:

```bash
ccc
```

### Development Mode

For local development without global installation:

```bash
git clone https://github.com/kevint-cerebras/cerebras-code-cli.git
cd cerebras-code-cli
bun install
bun dev
```

---

## Features

- ⚡ **Instant responses** — Cerebras inference in milliseconds
- 🖥️ **Terminal-native** — Full TUI with session management
- 🔧 **Coding agent** — File editing, bash commands, code analysis
- 📊 **Cache monitoring** — Real-time hit rate with sparklines and alerts
- 🔌 **LSP & MCP** — Language server and Model Context Protocol support

---

## Agents

Switch with `Tab`:

- **build** — Full access for development (default)
- **plan** — Read-only for analysis

---

<p align="center"><strong>Built with ⚡ by Cerebras</strong></p>
