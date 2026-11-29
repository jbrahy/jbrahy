# John Brahy

I build the infrastructure that lets AI agents do real work safely: coding agents that run against a model you control, tool access with approval gates and audit trails, and verified code an agent can reuse instead of regenerating.

25+ years shipping production systems. CTO at Ad Trust Marketing since 2012, where I wrote the data platforms (2 to 5 million inbound records a day) and the publishing stack (up to 1M visitors and 100K conversions a day). Long Beach, CA.

## What I'm building

**[GopherMind](https://github.com/PMSLLC/gophermind.com)**: a single-binary Go coding agent for any OpenAI-compatible model, local or hosted. File paths are contained to the repo, shell commands go through a deny-list, and mutating actions hit an approval gate. Plugins run in a WASM sandbox, and it both serves and consumes MCP.

```
brew install jbrahy/tap/gophermind
```

**[mcp-server-starter](https://github.com/jbrahy/mcp-server-starter)**: MCP server templates that start production-shaped, with OAuth Protected Resource Metadata, Origin allowlisting, secret redaction and a compliance matrix graded against the spec.

**Agent monitoring in production**: Claude and agent teams watching a live affiliate network over Everflow's MCP server, with read-only access by default and a separate human-approved write path. Everflow wrote it up as a [customer masterclass](https://www.everflow.io/masterclass/how-john-brahy-turns-claude-everflows-mcp-and-ai-agents-into-a-real-time-network-watchtower).

**A fully local stack**: Gemma 4, a nomic embedder and GopherMind running on one laptop under launchd, no cloud required.

## Also on GitHub

- [HuShield](https://github.com/Hushield/hushield): community spam call and text filter. Devices are identified by Apple App Attest, not accounts, so it stores no PII.
- [git-wrapper](https://github.com/PMSLLC/git-wrapper): a transparent `git` shim that blocks code-execution traps before git runs. Useful when agents clone untrusted repos.
- [JSONLView](https://github.com/PMSLLC/jsonl-view): a native macOS viewer for Claude Code session transcripts.
- [goCloak](https://github.com/PMSLLC/gocloak): encrypted, mutually authenticated connections to private services through a public endpoint that answers nothing it cannot authenticate.
- [aidetect](https://github.com/jbrahy/aidetect): checks whether audio, image or video files show evidence of generative AI. Go stdlib only.

## Stack

Go, PHP, Python, MySQL, Postgres, AWS and OCI, Linux and OpenBSD. Claude Code every day.

## Contact

[john@brahy.com](mailto:john@brahy.com)
