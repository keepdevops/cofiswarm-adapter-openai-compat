# cofiswarm-adapter-openai-compat

Cofiswarm component: `adapter-openai-compat`.

- Layout: [REPO-STANDARD-LAYOUT](https://github.com/keepdevops/cofiswarm-docs/blob/main/REPO-STANDARD-LAYOUT.md)
- Migration: [MIGRATION-SPRINTS](https://github.com/keepdevops/cofiswarm-docs/blob/main/MIGRATION-SPRINTS.md)

## Paths (XDG)

| Path | Purpose |
|------|---------|
| `$XDG_CONFIG_HOME/cofiswarm/adapter-openai-compat/adapter-openai-compat.yaml` | config |

Unset, the XDG vars default to `~/.config`, `~/.local/share` and `~/.local/state`.
The deployed stack points them at `~/cofiswarm/home` (`cofiswarm-deploy/scripts/stack-up.sh`);
tests point them at `test/standalone/` (`test/scripts/env.sh`).

## Test

```bash
./test/scripts/assert-layout.sh adapter-openai-compat
```
