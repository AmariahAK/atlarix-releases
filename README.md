# Atlarix Releases

## The private AI coding agent for any model

**[Atlarix](https://atlarix.dev)** is a private AI coding agent that plans, builds, reviews
and tests your code with any model, in a desktop app for macOS, Linux and Windows, your
terminal, or your editor (VS Code, Cursor, Kiro, Windsurf, Zed and JetBrains IDEs).

**What "private" means here:** your code stays on your machine. Nothing indexes your repo,
no embeddings are built, no file contents are sent as telemetry. Edits inside your project apply directly and
Revert undoes them; commands, and writes outside the project, ask before they run.

**Atlarix costs nothing to download.** Start with **Atlarix Auto**,
which picks the best AI for each step of the job — no model to choose and no key to set up.
Or pick a model yourself: **Atlarix Core** (managed, routed through our proxy: not logged,
not retained), **your own API key** across
<!-- CATALOG_COUNTS:START (auto-generated from models.dev — do not edit by hand) -->320+ providers and 8,500+ tool-capable models<!-- CATALOG_COUNTS:END -->,
or a **local model** via Ollama or LM Studio. The last two never touch our
infrastructure, and are metered by nobody.

**Download:** [atlarix.dev](https://atlarix.dev) · **Built by:**
[Norah Labs](https://norahlabs.com/)

---

## What's new

The **[latest release](https://github.com/AmariahAK/atlarix-releases/releases/latest)** has
its notes and every download. The [changelog](https://atlarix.dev/changelog) has the full
history.

---

## The Atlarix family

| | What it is | Get it |
| --- | --- | --- |
| **Desktop app** | The agent workstation for macOS, Linux and Windows | [atlarix.dev](https://atlarix.dev) |
| **[Atlarix CLI](https://atlarix.dev/cli)** | The same agent in your terminal, sharing the app's sessions, keys and settings; `atlarix run` for CI and scripts | see below |
| **[Cloud agent](https://atlarix.dev/cloud-agent)** | Ask from Slack or the web; Atlarix works in your repository's own GitHub Actions and opens a pull request | [atlarix.dev/cloud](https://atlarix.dev/cloud) · [the Action](https://github.com/AmariahAK/atlarix-agent-action) |
| **[Atlarix Reviewer](https://atlarix.dev/reviewer)** | Reviews pull requests on GitHub; reads the diff, never runs your code | [atlarix.dev/reviewer](https://atlarix.dev/reviewer) |
| **[Chrome extension](https://atlarix.dev/extension)** | Lets the agent open and test pages in your own browser | Chrome Web Store |
| **[Editor extension](https://www.atlarix.dev/vscode)** | The whole agent inside VS Code, Cursor, Kiro and Windsurf: any model or your own API key, every mode, edits in the editor's own diff | [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=atlarix.atlarix) · [Open VSX](https://open-vsx.org/extension/atlarix/atlarix) |
| **Zed and JetBrains IDEs** | The CLI as an Agent Client Protocol agent: `atlarix acp` | [setup](https://www.atlarix.dev/docs/guides/editors) |

### Install the CLI

```bash
curl -fsSL https://atlarix.dev/install | sh          # macOS, Linux
irm https://atlarix.dev/install.ps1 | iex             # Windows (PowerShell)
brew install amariahak/atlarix/atlarix                # Homebrew
npm install -g atlarix                                # npm
```

Then run `atlarix` in any project folder. Or `winget install AmariahAK.AtlarixCLI` on Windows.

### Download a file directly

The desktop app's installers are on [atlarix.dev](https://atlarix.dev) and on the
[latest release](https://github.com/AmariahAK/atlarix-releases/releases/latest). The CLI's
files keep the same name in every release, so these links always get the newest one:

| | CLI |
| --- | --- |
| macOS (Apple silicon) | [atlarix-cli-darwin-arm64.tar.gz](https://github.com/AmariahAK/atlarix-releases/releases/latest/download/atlarix-cli-darwin-arm64.tar.gz) |
| macOS (Intel) | [atlarix-cli-darwin-x64.tar.gz](https://github.com/AmariahAK/atlarix-releases/releases/latest/download/atlarix-cli-darwin-x64.tar.gz) |
| Linux x64 | [.tar.gz](https://github.com/AmariahAK/atlarix-releases/releases/latest/download/atlarix-cli-linux-x64.tar.gz) · [.deb](https://github.com/AmariahAK/atlarix-releases/releases/latest/download/atlarix-cli-linux-x64.deb) · [.rpm](https://github.com/AmariahAK/atlarix-releases/releases/latest/download/atlarix-cli-linux-x64.rpm) · [musl](https://github.com/AmariahAK/atlarix-releases/releases/latest/download/atlarix-cli-linux-x64-musl.tar.gz) |
| Linux arm64 | [.tar.gz](https://github.com/AmariahAK/atlarix-releases/releases/latest/download/atlarix-cli-linux-arm64.tar.gz) · [.deb](https://github.com/AmariahAK/atlarix-releases/releases/latest/download/atlarix-cli-linux-arm64.deb) · [.rpm](https://github.com/AmariahAK/atlarix-releases/releases/latest/download/atlarix-cli-linux-arm64.rpm) · [musl](https://github.com/AmariahAK/atlarix-releases/releases/latest/download/atlarix-cli-linux-arm64-musl.tar.gz) |
| Windows x64 | [atlarix-cli-windows-x64.zip](https://github.com/AmariahAK/atlarix-releases/releases/latest/download/atlarix-cli-windows-x64.zip) |

### Verify a download

Every release carries `SHA256SUMS-cli.txt` (the CLI's files) and `SHA256SUMS-release.txt`
(the desktop app's `.dmg`, `.zip`, `.AppImage`, `.deb`, `.rpm`, `Setup.exe` and `.nupkg`, the
editor extensions and the Chrome extension), each signed with the Atlarix release key. Older
releases list only the desktop `.deb` and `.rpm`. Check the signature with
[minisign](https://jedisct1.github.io/minisign/), then the file:

```bash
minisign -Vm SHA256SUMS-cli.txt -P RWQvEpOyicXyz32X6TfFqtgUc+r+L4mdtSskUH4Odaamy79g/bbss9om
sha256sum --ignore-missing -c SHA256SUMS-cli.txt     # macOS: shasum -a 256 --ignore-missing -c
```

The CLI checks this signature itself before `atlarix update` installs anything. The macOS
app is notarized by Apple, and the Microsoft Store build is signed by Microsoft.

## FAQ

**What is Atlarix?** An AI coding agent: it plans, builds, reviews and tests code with you. It
runs as a desktop app, a terminal CLI, a cloud agent in GitHub Actions, and a pull-request
reviewer.

**Which models does it use?** Any. Atlarix Auto picks the model for each kind of step, or you
choose a Core model, your own API key (Anthropic, OpenAI, DeepSeek, OpenRouter and many more),
or a local model through Ollama or LM Studio.

**What does it cost?** The app costs nothing to download. You pay only for Atlarix-hosted models (Pro or credit);
your own key and local models cost nothing on Atlarix's side.

**Does my code leave my machine?** Not to Atlarix: nothing indexes your repository and no file
contents are sent as telemetry. Prompts go only to the model you chose.

**How is the cloud agent different from the CLI?** The cloud agent runs unattended in your
repository's GitHub Actions and comes back as a pull request; the CLI works with you
interactively in your terminal.

## What this repo is

This is the **official release repository** — the download centre, not the source. The
[Atlarix website](https://atlarix.dev) reads it for the latest installers and release
notes.

- **[Releases](https://github.com/AmariahAK/atlarix-releases/releases)** — official binaries for macOS, Linux and Windows,
  published here by automation from the app repository.
- **Two live config files** — [`core-models.json`](core-models.json) and
  [`updates.json`](updates.json). Both go live to every installed client within the hour,
  with no app release in between.
- **[Issues](https://github.com/AmariahAK/atlarix-releases/issues)** and **[Discussions](https://github.com/AmariahAK/atlarix-releases/discussions)** — bugs, ideas and
  feedback. Security reports go to the [security policy](docs/SECURITY.md) instead.

> **The direct Windows `.exe` shows a SmartScreen warning.** It is currently **unsigned**
> (EV/OV code signing is in progress), so Defender will prompt before install — click
> "More info" → "Run anyway". The
> [**Microsoft Store build**](https://apps.microsoft.com/detail/9p3rr11dvzpw) is signed by
> Microsoft and installs with no warning, and the macOS download is notarized.

## Docs

| | |
| --- | --- |
| [**Research & benchmarks**](docs/RESEARCH.md) | The Zenodo paper, and where the real benchmark numbers live |
| [**Contributing**](CONTRIBUTING.md) | Bug reports, skills and MCP servers (no pull requests) |
| [**Security policy**](docs/SECURITY.md) | How to report a vulnerability |
| [**Code of conduct**](CODE_OF_CONDUCT.md) | The rules for Issues and Discussions |
| [**License**](docs/LICENSE.md) | End-user license agreement |

---

*Atlas + Axis + Intelligence*
