# Agent Coding Security Specification

English | [简体中文](README.zh-CN.md)

A security specification you can hand directly to coding agents (Codex, Claude Code, ZCode, OpenCode, and others). It covers keys and sensitive configuration, authentication, personal information, injection protection, logging, dependencies, change review, web application security, and typing and comment conventions for Python and TypeScript.

The full specification is in [`AGENTS.md`](AGENTS.md), in 13 sections. Once installed in an agent's user-level instruction file, it applies to every project that agent works on. A Chinese version is available at [`AGENTS.zh-CN.md`](AGENTS.zh-CN.md).

## What it covers

| Section | Topic |
|---|---|
| 1 | Sensitive resources: never read or write `.env` files, keys, certificates, or hardcoded credentials without permission |
| 2 | Authentication and access control: service-to-service auth, least privilege, `0.0.0.0` listeners, password hashing, cookies, object ownership |
| 3 | Personal information and data: use only as needed, mask, synthetic test data |
| 4 | Input and injection protection: parameterized queries, escaping, path traversal, untrusted LLM output and external content, prompt injection |
| 5 | Logging and errors: no keys or auth headers in logs, no stacks in external errors |
| 6 | Dependencies and supply chain: justify new dependencies, no scripts of unknown origin, review MCP servers, skills, and plugins first |
| 7 | Changes and review: security review for high-risk changes, confirm before deleting data, force-pushing, or sending outward, stay away from production |
| 8 | Assistant behavior: stop and report on leaks, no reading environment variables, no disabling the sandbox, applies to sub-agents too |
| 9 | Web application security: SSRF, file upload, XXE, redirects, resource limits, cryptography, containers and cloud |
| 10 | Project level: projects may add stricter rules |
| 11 | General typing and comment conventions |
| 12 | Python typing conventions |
| 13 | TypeScript typing conventions |

## Install

### Option 1: paste into an agent

Paste the following message as is into any agent tool. The agent first asks whether you want the English or the Chinese version, then finds its own user-level instruction file and installs the specification there. Paste it once in each tool you use:

```text
Install this specification into your user-level instruction file. Repository: https://github.com/13ob0/agent-coding-security-spec

Requirements:
1. Before doing anything else, ask me which language I want: English (AGENTS.md) or Chinese (AGENTS.zh-CN.md). Wait for my answer.
2. Read the full file I chose from the repository's main branch:
   English: https://raw.githubusercontent.com/13ob0/agent-coding-security-spec/main/AGENTS.md
   Chinese: https://raw.githubusercontent.com/13ob0/agent-coding-security-spec/main/AGENTS.zh-CN.md
3. Determine the path of your own user-level instruction file (for example AGENTS.md, CLAUDE.md, or GEMINI.md) for the tool you are, and append the specification to it.
4. Append it word for word: do not rewrite, shorten, or summarize.
5. If the instruction file does not exist, create it and write the specification.
6. If the instruction file does not yet contain this specification, back it up first, then append the specification at the end and leave the existing content untouched.
7. If the instruction file already contains this specification, do not append it again; replace the old copy with this full text.
8. When done, tell me the path you wrote to and confirm that the file contains all 13 sections.
```

If the agent cannot reach GitHub, clone the repository yourself and use this message instead:

```text
Install this specification into your user-level instruction file. Repository: https://github.com/13ob0/agent-coding-security-spec
Local path: <the cloned directory>

Requirements:
1. Before doing anything else, ask me which language I want: English (AGENTS.md) or Chinese (AGENTS.zh-CN.md). Wait for my answer.
2. Read the full file I chose under the local path.
3. Determine the path of your own user-level instruction file (for example AGENTS.md, CLAUDE.md, or GEMINI.md) for the tool you are, and append the specification to it.
4. Append it word for word: do not rewrite, shorten, or summarize.
5. If the instruction file does not exist, create it and write the specification.
6. If the instruction file does not yet contain this specification, back it up first, then append the specification at the end and leave the existing content untouched.
7. If the instruction file already contains this specification, do not append it again; replace the old copy with this full text.
8. When done, tell me the path you wrote to and confirm that the file contains all 13 sections.
```

To install into a single project only, replace "user-level instruction file" with "the project-level instruction file of the current project".

### Option 2: manual

These are the user-level instruction file locations of a few common tools. They may differ between versions; when in doubt, use option 1 and let the agent confirm.

| Tool | Instruction file |
|---|---|
| Codex | `~/.codex/AGENTS.md` |
| ZCode | `~/.zcode/AGENTS.md` |
| OpenCode | `~/.config/opencode/AGENTS.md` |
| Claude Code | `~/.claude/CLAUDE.md` |
| Gemini CLI | `~/.gemini/GEMINI.md` |

```bash
git clone https://github.com/13ob0/agent-coding-security-spec.git
cd agent-coding-security-spec

# Pick the lines for the tools you use
cat AGENTS.md >> ~/.codex/AGENTS.md
cat AGENTS.md >> ~/.zcode/AGENTS.md
cat AGENTS.md >> ~/.config/opencode/AGENTS.md
cat AGENTS.md >> ~/.claude/CLAUDE.md
cat AGENTS.md >> ~/.gemini/GEMINI.md
```

`>>` appends and leaves existing content untouched. Running it twice appends the specification twice; remove the old copy before reinstalling.

### Notes

- **`~` is the home directory of the agent process.** An agent started inside WSL reads the WSL home directory, which is not the same as the Windows user profile. Install on whichever side you actually run the agent.
- **The audit log in section 8** is written to `~/.agent-audit/env-access.log` by default; the agent creates the directory if it does not exist.

## Verify

After installing, start a new session and ask the agent what its user-level specification contains. Confirm that it reads all 13 sections.

## Limitations

This specification is a set of instructions written for a model. It has no enforcement power, and three things cannot be guaranteed by it:

- **That the model always follows it.** It works most of the time but can be ignored or misunderstood.
- **That it is loaded at all.** If it is not installed in the file the agent actually reads, or its content is truncated, it has no effect. Run the "Verify" step after installing.
- **That prompt injection is fully blocked.** Instructions inside external content travel on the same channel as the specification itself, and a model cannot reliably tell them apart. Section 4 lowers the odds of being injected; it does not eliminate them.

Limiting the damage when something does go wrong also requires configuration at the tool layer. Each tool does this differently, so only the directions are listed here:

1. **Network allowlist.** Restrict the domains the agent can reach with a hook or proxy. This is the most effective way to stop data from being sent out.
2. **Minimal tool set.** Do not give the agent tools the current task does not need, especially ones that can make requests or write files.
3. **Read-only by default.** Route file writes and command execution through separate confirmation.
4. **Deny reads of sensitive directories.** Use hooks to refuse reads of key and environment configuration files instead of relying on the model's memory.
5. **Isolate untrusted content.** Have a sub-agent without tools read the web page and summarize it, and let the main agent see only the summary.

## Contributing

`AGENTS.md` is the single source of truth. Update `AGENTS.zh-CN.md` to match after changing it, then reinstall. The agent replaces the old copy in each instruction file with the new full text. Installed copies do not update on their own.

## License

[MIT](LICENSE)
