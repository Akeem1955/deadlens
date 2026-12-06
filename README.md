# DeadLens

DeadLens is a fresh SPECS Base Template project for **Learn AR with SPECS, Round 2**. The team will choose the Lens concept in the Devpost planning interview. The submission deadline is **Monday, December 7, 2026 at 11:00 p.m. Lagos time** (5:00 p.m. EST). [Devpost event and schedule](https://learn-specs.devpost.com/details/dates)

## Connect on this PC

1. Open `deadlens.esproj` in Lens Studio and keep it open. Snap recommends Lens Studio **5.25 or later** for a new CLAD setup. [Snap’s Codex setup guide](https://docs.lensstudio.com/build-with-ai/clad/set-up/codex)
2. In Lens Studio, open **AI Assistant → AI Model Context Protocol (MCP) → Configure Server**. Confirm the server is running, or click **Start Server**. Lens Studio generates `.codex/config.toml` for this project and computer. [Lens Studio MCP setup](https://docs.lensstudio.com/build-with-ai/clad/set-up/mcp-server)
3. Choose **File → Show Project in Terminal**, run `codex`, and approve project-folder trust if prompted and you trust this copy. At the Codex prompt, type `/mcp` and look for `lens-studio`. Ask Codex to call `ListAllPanels` to verify the connection. [Snap’s Codex setup guide](https://docs.lensstudio.com/build-with-ai/clad/set-up/codex)
4. If the server is missing, confirm the project is saved and open and the terminal is in the folder containing `deadlens.esproj`. Start a fresh Codex session after the server is running. [Snap’s MCP troubleshooting guide](https://docs.lensstudio.com/build-with-ai/clad/troubleshooting/troubleshoot-lens-studio-mcp)

Each teammate uses Lens Studio on their own computer to generate the connection files. Share the Lens project files and keep generated MCP configs and tokens out of Git. [Lens Studio MCP setup](https://docs.lensstudio.com/build-with-ai/clad/set-up/mcp-server)

When setting up CLAD on a new computer, run these in the terminal, then start Codex again. [Snap’s CLAD setup guide](https://docs.lensstudio.com/build-with-ai/clad/set-up/codex)

```sh
codex plugin marketplace add https://github.com/lens-studio-devs/ls-extensions.git
codex plugin add ls-clad@ls-extensions
```

## Plan, build, and submit

1. **Plan.** Ask Codex to run `plan-lens` and interview the team. If the skill is missing, run `npx skills add challengepost/learn-specs --all -y` in this folder. The skill writes `devpost/design-brief.md`. Choose a concept where world placement, the wearer's view, or hands-free interaction makes a clear difference. [Devpost skill pack](https://github.com/challengepost/learn-specs) · [Challenge overview](https://learn-specs.devpost.com/)
2. **Build.** Install the `ls-clad` plugin using Snap’s Codex guide if it’s missing. Then start a fresh session in this folder and ask the SPECS Experience Builder to implement `devpost/design-brief.md` through Lens Studio MCP. Build and test one complete interaction in Lens Studio Preview first. Physical SPECS glasses are optional. [Snap’s CLAD setup guide](https://docs.lensstudio.com/build-with-ai/clad/set-up/codex) · [Devpost resources](https://learn-specs.devpost.com/resources)
3. **Submit.** Register for Round 2, provide a short description, a GitHub, GitLab, or Bitbucket repository with the Lens project and planning documents, and a public YouTube demo under three minutes that shows the Lens running in Preview. Private repositories must be on GitHub or GitLab and shared with both reviewers named in the rules. Use new project work from this round and disclose any pre-existing work as required. [Official Devpost rules](https://learn-specs.devpost.com/rules)

Judging gives equal weight to design, technical implementation, originality, and presentation. The demo should make clear who uses the Lens, what it helps them do, and show the full interaction working in Preview. [Official Devpost rules](https://learn-specs.devpost.com/rules)
