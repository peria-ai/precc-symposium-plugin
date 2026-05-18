# PRECC plugin source for cargo-symposium

This directory is a self-contained Symposium plugin source. It exposes
PRECC as the `precc-token-saver` plugin, discoverable by any Rust
project that uses `cargo agents`.

## Layout

```
symposium-plugin/
├── README.md                    (this file)
└── precc-token-saver/
    ├── SYMPOSIUM.toml           (plugin manifest — required)
    └── SKILL.md                 (skill content — installed into agent skills dir)
```

## Validating

```bash
cargo install symposium --git https://github.com/symposium-dev/symposium
cargo agents plugin validate ./symposium-plugin
```

Expected:

```
✅ ./symposium-plugin/precc-token-saver/SYMPOSIUM.toml (plugin)
    ✅ ./symposium-plugin/precc-token-saver/SKILL.md (skill)
2/2 valid
```

## Testing locally

Add this directory as a custom plugin source in your `~/.symposium/config.toml`:

```toml
[[plugin-source]]
name = "precc-local-dev"
path = "/path/to/precc_cc_priv/symposium-plugin"
auto-update = false
```

Then in any Rust project:

```bash
cargo agents init --add-agent claude    # if you haven't initialized
cargo agents plugin sync                 # pull plugin definitions
cargo agents sync                        # install skill into project's .claude/skills/
ls .claude/skills/precc-token-saver/     # SKILL.md should be present
```

The agent will then "see" PRECC as a discoverable skill on its next
session start.

## Publishing

Two options for shipping to users — see `docs/symposium-plugin-spec.md`
in the parent repo for the GWT spec and decision log.

1. **PR to `symposium-dev/recommendations`** — central plugin source;
   maximum reach. Standard GitHub PR; CI runs `cargo agents plugin validate`.
2. **Host at `peria-ai/precc-symposium-plugin`** as its own git repo;
   users add a `[[plugin-source]] git = "..."` entry. Slower adoption
   but full editorial control.

Decision pending; see `docs/symposium-plugin-spec.md` Open Question #1.

## How it composes with PRECC's existing install path

This plugin is purely an *announcer*. The actual install work is still
done by `https://peria.ai/install.sh` (which downloads the latest
release tarball, places binaries under `~/.local/bin/`, and runs
`precc init` to wire up the hook). The skill's SKILL.md instructs the
agent to invoke that bootstrap.

Users who don't have `cargo-symposium` are unaffected — they continue
to install via the existing curl path. The Symposium plugin is a
*supplementary discovery surface*, not a replacement.
