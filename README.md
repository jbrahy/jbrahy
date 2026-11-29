# Hi, I'm John Brahy

Software engineer in Long Beach, CA. Go and PHP are my strongest languages, with Python and JavaScript in daily use. I write production code, not just architecture docs.

## API & integrations

I write every client and customer integration myself — protocol work that spans SOAP, JSON/REST, and even AS400, because the platform has to talk to whatever system the other side runs. Years of making incompatible systems talk to each other.

## What I build

- **Production AI agents against live systems** — Claude and local-model agent teams running against Everflow's MCP server in production: read-only by default, a separate human-approved write path, full audit trail.
- **[TeamGopher](https://github.com/jbrahy/TeamGopher)** — a sandboxed AI engineering stack I built from scratch. **GopherMind** is a single static Go binary coding agent that treats safety as a first-class feature: an egress guard that catches exfiltration attempts in flight, automatic secret redaction on every session export, and a built-in security scanner, all pointed at whatever OpenAI-compatible model you choose, local or cloud, with zero vendor lock-in. Alongside it, **Burrow** is a contract-first function catalog: submit a language-neutral contract and it generates, sandboxes, and adversarially tests implementations across Go, Rust, Python, and Perl before anything is trusted and reused, so agents pull proven code instead of regenerating it blind every time.
- **[BraiNIXOS](https://github.com/jbrahy/BraiNIXOS)** — a security-first, capability-based microkernel written end to end in Rust (no_std), built to serve LLM inference securely to remote clients.
- **Messaging bot platforms** — bots across SMS, Telegram, and Signal serving millions of consumers.

## Track record

At Ad Trust Marketing, I'm the sole technical lead on data platforms that process 2-5M inbound records a day and push 4-10x that back out, and a publishing stack that's served up to 1M visitors and 100K conversions a day at peak. I wrote all of it.

B.S. Computer Information Systems, DeVry Institute of Technology.

## Contact

[john@brahy.com](mailto:john@brahy.com) · Long Beach, CA
