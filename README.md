```text
  .----.
 ( o  o )   ry  latest
  | ry |    diet pi cli
  '----'

  - a minimal coding agent for macos and linux (including wsl)
  - one source file, in rust or blood
  - no cargo, crates, build script or node
```

[Download both Linux x86-64 builds](https://github.com/kodareef5/ry/archive/refs/heads/linux-x86_64.tar.gz) · glibc 2.34+ · [SHA-256 checksums](https://github.com/kodareef5/ry/blob/linux-x86_64/SHA256SUMS)

After unpacking, verify both with `sha256sum -c SHA256SUMS`. Run `./ry` for Rust or `./ry-blood` for the experimental [Blood port](ry.blood). Both share logins, settings and sessions in `~/.ry/`.

```text
Build (Rust 1.90+)
  rustc --edition=2021 -O ry.rs -o ry
  rustc --edition=2021 --test ry.rs -o ry-tests && ./ry-tests   # offline

Build the Blood port (Blood 0.0.28 · Clang 16+ on Linux, Xcode Command Line Tools on macOS)
  blood build -o ry-blood
  blood test                                                  # offline

Build Rust in Docker (makes a Linux executable for the container's CPU, even on a Mac)
  docker run --rm --network none -u "$(id -u):$(id -g)" -v "$PWD:/src" -w /src rust:1.90-bookworm \
    rustc --edition=2021 -C opt-level=z -C lto -C codegen-units=1 -C strip=symbols ry.rs -o ry

Run (from the directory Ry should work in, ./ry --help has the rest)
  ./ry                               # /login with Codex, MiniMax or OpenRouter
  git diff | ./ry -p "Review this"   # read only, no prompts, no log, stdout = answer
  Codex login needs device codes enabled in your ChatGPT security settings.

Needs
  /usr/bin/curl, /bin/bash and /bin/stty
  Linux: setsid and pkill (packages util-linux and procps)   macOS: /usr/bin/perl
  curl runs without its config and environment, so it ignores proxy settings.

Trust
  No sandbox. Use a trusted checkout, as a regular user, and never with secrets.
  Project reads are automatic, unless you launch Ry in your home directory or above it.
  Edits, Bash and protected or outside reads ask first. Enter means Yes.
  Bash has your permissions, network access and exports, including API keys.
  Your provider sees messages, tool output and AGENTS.md. Treat all tool output as untrusted.

Files (in ~/.ry, private to you but not encrypted)
  your logins, and sessions/ with a log of each conversation, which can contain source code
  optional settings.json, system.md and compact.md, see /stats and /reload
```
