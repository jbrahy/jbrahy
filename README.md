# Hi, I'm John Brahy

Software engineer in Long Beach, CA. Go and PHP are my strongest languages, with Python and JavaScript in daily use. I write production code, not just architecture docs.

## API & integrations

I write every client and customer integration myself — protocol work that spans SOAP, JSON/REST, and even AS400, because the platform has to talk to whatever system the other side runs. Years of making incompatible systems talk to each other.

## What I build

- **Production AI agents against live systems** — Claude and local-model agent teams running against Everflow's MCP server in production: read-only by default, a separate human-approved write path, full audit trail.
- **[TeamGopher](https://github.com/jbrahy/TeamGopher)** — a sandboxed AI engineering stack I built from scratch. **GopherMind** is a single static Go binary coding agent that treats safety as a first-class feature: an egress guard that catches exfiltration attempts in flight, automatic secret redaction on every session export, and a built-in security scanner, all pointed at whatever OpenAI-compatible model you choose, local or cloud, with zero vendor lock-in. Alongside it, **Burrow** is a contract-first function catalog: submit a language-neutral contract and it generates, sandboxes, and adversarially tests implementations across Go, Rust, Python, and Perl before anything is trusted and reused, so agents pull proven code instead of regenerating it blind every time.
- **[BraiNIXOS](https://github.com/jbrahy/BraiNIXOS)** — a security-first, capability-based microkernel written end to end in Rust (`no_std`) for serving LLM inference securely to remote clients on Apple Silicon: KPTI, W^X memory protection, synchronous IPC, and a signed, reproducible boot chain. Research-grade, built from the ground up.
- **[gocloak](https://github.com/jbrahy/gocloak)** — an encrypted tunnel from a local application to a remote endpoint on the hostile internet: userspace WireGuard plus a gVisor netstack, no root, no TUN device required. Dial a service name, get back a `net.Conn`.
- **[nexguard](https://github.com/jbrahy/nexguard)** — a hash-based antivirus CLI for macOS, Linux, and Windows: on-demand scans with quarantine, delete, ignore, or report actions, a real-time directory watcher, and a SHA-256 threat list kept in sync with MalwareBazaar.
- **[desktop-mfa](https://github.com/jbrahy/desktop-mfa)** — TOTP two-factor codes on the macOS desktop, so you stop reaching for your phone. Native Rust app with a Dock icon, a global hotkey, and a type-to-filter picker; secrets never leave the login keychain.
- **[Hushield](https://github.com/jbrahy/hushield)** — a community-driven, privacy-first spam call and text filter for iOS. No accounts, no PII: identity is an Apple App Attest key and nothing else. Go + MySQL backend, native Swift client.
- **Messaging bot platforms** — bots across SMS, Telegram, and Signal serving millions of consumers.

## More projects

- **[aidetect](https://github.com/jbrahy/aidetect)** — a Go module and CLI that checks whether an audio, image, or video file shows evidence of AI generation, strongest evidence first: C2PA/Content Credentials manifests, generator metadata across a dozen tag formats (ID3, XMP, EXIF, PNG text chunks, RIFF, and more), optional remote classifiers (Hive, Sightengine), and spectral heuristics for AI-decoded audio. Ships with a companion tool that strips the false-positive metadata it finds.
- **[brainx-flipper-one](https://github.com/jbrahy/brainx-flipper-one)** — Flipper Zero firmware bridging BLE in to USB HID out, built to type commands into a machine that has no paste, no history, and nothing readable back. Part of the BraiNIXOS bring-up toolchain.
- **[meta-agent-teams](https://github.com/jbrahy/meta-agent-teams)** — an open framework for building self-improving AI agent teams: a meta-agent architecture with independent auditing, git-backed evolution, and structured feedback loops.
- **[rfmon](https://github.com/jbrahy/rfmon)** — a HackRF One spectrum monitor: 1 MHz–6 GHz sweeps, per-band RRD statistics, and MRTG-style graphs.
- **[jsonl-view](https://github.com/jbrahy/jsonl-view)** — a native macOS viewer and Quick Look preview for `.jsonl` files and Claude Code session transcripts.
- **[asciiqr](https://github.com/jbrahy/asciiqr)** — renders text as a scannable QR code right in your terminal.
- **[ebay-catalog](https://github.com/jbrahy/ebay-catalog)** — a Python static-site generator that turns an eBay seller's live inventory into a clean, mobile-first, multi-tenant catalog site.
- **[AWS-ASG-Health-Monitor](https://github.com/jbrahy/AWS-ASG-Health-Monitor)** — an xbar plugin that surfaces AWS Auto Scaling Group health right in the macOS menu bar.
- **[homebrew-tap](https://github.com/jbrahy/homebrew-tap)** — the Homebrew tap I publish GopherMind and my other Go command-line tools through.

## Contact

[john@brahy.com](mailto:john@brahy.com) · Long Beach, CA
