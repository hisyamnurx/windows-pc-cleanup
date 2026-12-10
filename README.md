# Windows PC Cleanup

**Verify first. Clean second. Protect everything else.**

Windows PC Cleanup is an instruction-based Agent Skill for auditing disk
usage and guiding supervised maintenance on Windows. Start with an audit
report to see what occupies space, what you should keep, and what you could
remove.

## Requirements

- Windows 10 or Windows 11.
- An agent with local filesystem and shell access to the Windows PC.
- OpenAI Codex is the primary target. The skill follows the open Agent Skills
  format. Antigravity, Claude Code, Gemini CLI, and OpenCode are intended
  portability targets whose behavior has not been verified.
  [Agent Skills specification](https://agentskills.io/specification)

## Install in Codex

Choose one installation scope. Both command examples require Git.

### For one project

Open PowerShell in the project folder you use with Codex and run these commands.

```powershell
New-Item -ItemType Directory -Path '.agents\skills' -Force | Out-Null
git clone https://github.com/hisyamnurx/windows-pc-cleanup.git .agents/skills/windows-pc-cleanup
```

If you plan to share the skill through the project's Git repository, use
GitHub's **Code → Download ZIP** for the installation. Copy `SKILL.md`,
`README.md`, and `LICENSE` into a fresh `.agents/skills/windows-pc-cleanup`
folder with no nested `.git`. Stage the three files in the project repository.

### For all your local workspaces

Open PowerShell and install the skill once for your Windows user account.

```powershell
$skillRoot = Join-Path $HOME '.agents\skills'
New-Item -ItemType Directory -Path $skillRoot -Force | Out-Null
git clone https://github.com/hisyamnurx/windows-pc-cleanup.git (Join-Path $skillRoot 'windows-pc-cleanup')
```

Open the local workspace and select `windows-pc-cleanup` where your client
offers skill selection. In Codex CLI or the IDE extension, type
`$windows-pc-cleanup` to invoke it. Restart Codex if the skill does not appear.
[Official Codex skill documentation](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills)

### Manual use in another agent

Clone this repository or download it from GitHub. Open `SKILL.md` in an agent
that can access the PC locally and ask it to follow the file. For automatic
discovery, consult your agent's skill installation guide and use
`windows-pc-cleanup` as the directory name.

## Choose how to use it

- **Audit only.** The agent checks the most relevant storage first, reports
  coverage and findings, and stops. Try “Audit my Windows system volume,
  save the report to my Desktop, and stop.”
- **Agent-assisted cleanup.** Review the current report and approve specific
  candidate IDs and actions. The agent can act only if it has a validated
  way to preserve the target's identity and scope during removal. Try
  “Approve removing only the verified cache in C-03 from the current audit.”
- **User-assisted cleanup.** Ask for help with a specific verified candidate.
  Approve the exact action, review the selection in the official Windows,
  application, or package manager interface, and perform the action yourself.
  The agent then uses read-only checks to verify the result. Try “Show me
  the exact option for C-03 and wait for my approval before I use it.”

## Workflow

1. **Audit** — Measure storage and inspect the agreed scope in read-only mode.
2. **Verify** — Check ownership, usage, recoverability, links, and realistic
   savings. Deliver `WINDOWS_CLEANUP_AUDIT.md` with the findings.
3. **Approve** — Review the table and approve specific targets and actions.
4. **Clean** — Recheck approved targets and use a validated direct mechanism
   or guide the user through a verified official control. Retain targets
   when neither path is safe.
5. **Report** — Record removals, skipped items, checks, and the change
   in measured free space in `WINDOWS_CLEANUP_RESULT.md`.

The skill resolves the intended user's Windows Desktop known folder and
preserves existing report files. If it cannot verify that the Desktop
keeps reports local, the agent asks for a verified local destination.

Windows Storage settings can show temporary files. Use a category only when
its full contents match the approved action. If it includes other files or
its effects are unclear, stop at the preview.
[Microsoft's guide to freeing drive space](https://support.microsoft.com/en-us/windows/experience/storage-filemanagement/free-up-drive-space-in-windows)

## Safety and limitations

The skill directs the agent to protect system components, personal data,
secrets, browser and application profiles, active development tools, and
work outside the approved scope. It skips unverifiable targets and requires
separate authorization for privilege changes or disruptive actions.

A local shell can send commands, output, and errors to a cloud model. Keep
detailed reports local and use IDs and summaries filtered at the source in
chat. The agent stops affected checks if it cannot keep private data within
that boundary. Filtering observed output establishes only what appeared in
that test. Cloud processing, telemetry, and retention remain unverified.

The skill supplies instructions only. Agents limited to path-based deletion
skip direct file removal. Treat estimated savings and changes in measured
free space as separate figures. The result report distinguishes guidance
given, actions you report, and outcomes the agent verifies.

### What has been tested

Previous synthetic Windows tests covered audit reports, approval checks,
developer artifacts, and filtering private markers from tool output. In one
NTFS test, an unelevated process removed one approved ordinary file through
the same handle used to verify its identity. The test rejected a replaced
target and a parent junction swap, and protected fixture files stayed intact.

The user-assisted workflow was reviewed with synthetic scenarios. Manual
Windows and application screens, actual skill installation, and other
Windows or agent setups remain unverified. The NTFS trial left directories
and hardlinks intact. The test host blocked symbolic link creation.

## License

MIT. See [LICENSE](LICENSE).
