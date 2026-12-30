# .github

Public face and shared defaults of the [Orym](https://github.com/orym-tech) organization on GitHub.

| Path | Purpose |
|---|---|
| `profile/README.md` | Page shown on the [organization's home](https://github.com/orym-tech). |
| `profile/assets/` | Images used by that page. |

This repository is public, unlike the others: it must not contain anything internal.

## Working on it

With [mise](https://mise.jdx.dev) installed:

```sh
mise trust && mise install
mise run check   # everything CI requires
```

Changes reach `main` through a pull request, and the organization's home shows them once merged.
