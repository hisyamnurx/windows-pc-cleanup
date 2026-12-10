# Windows PC Cleanup

**Verify first. Clean second. Protect everything else.**

Windows PC Cleanup is an instruction-based Agent Skill for auditing disk usage
and reclaiming space on Windows. It helps an agent investigate temporary files,
caches, old installers, unused applications, and development artifacts, then
document which targets are worth removing.

Start with an audit. The report explains which items can be removed, what
still uses them, and how much space you might recover. You can stop there,
ask for guided cleanup in Windows Settings, or approve a specific action
the agent can safely perform.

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

Open a local workspace in Codex and select `windows-pc-cleanup` from the
skill picker. In Codex CLI or the IDE extension, type `$windows-pc-cleanup`
to select it. Restart Codex if the skill does not appear.
[Official Codex skill documentation](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills)

### Manual use in another agent

Clone this repository or download it from GitHub. Open `SKILL.md` in an agent
that can access the PC locally and ask it to follow the file. For automatic
discovery, consult your agent's skill installation guide and use
`windows-pc-cleanup` as the directory name.

## Example prompts

**Audit only**

> Audit my Windows system volume for reclaimable space. Save the audit
> report to my Desktop and stop after presenting the findings. Do not delete
> or uninstall anything.

**Guided manual cleanup**

> Walk me through the verified items I select from the audit. Show me what
> to check in Windows Settings and let me confirm each removal myself.

**Audit and clean with approval**

> Audit my Windows system volume and propose cleanup candidates with IDs,
> evidence, risks, and expected savings. Wait for me to approve specific IDs.
> Then recheck and clean only those targets, verify the outcome, and save the
> result report to my Desktop.

Review the exact targets in your local audit report. Reply with the IDs and
actions you approve from that report. For example, “Approve removing only
the verified cache in C-03 from the current audit.”

## Workflow

1. **Audit** — Measure storage and inspect the agreed scope in read-only mode.
2. **Verify** — Check ownership, usage, recoverability, links, and realistic
   savings. Deliver `WINDOWS_CLEANUP_AUDIT.md` with the findings.
3. **Approve** — Review the table and approve specific targets and actions.
4. **Clean** — Recheck each approved target. Prefer supported Windows or app
   controls. For manual cleanup, review the selection together before the
   user confirms. Skip targets whose scope or impact is unclear.
5. **Report** — Record removals, skipped items, checks, and the change
   in measured free space in `WINDOWS_CLEANUP_RESULT.md`.

The skill resolves the intended user's Windows Desktop known folder and
preserves existing report files. If it cannot verify that the Desktop
keeps reports local, the agent asks for a verified local destination.

For example, open **Settings → System → Storage** to review temporary
files. Use a category only when its contents match the approved scope.
Leave it untouched if it also includes items you want to keep.
[Microsoft's guide to freeing drive space](https://support.microsoft.com/en-us/windows/experience/storage-filemanagement/free-up-drive-space-in-windows)

## Safety and limitations

The skill directs the agent to protect system components, personal data,
secrets, browser and application profiles, active development tools, and
work outside the approved scope. It skips unverifiable targets and requires
separate authorization for privilege changes or disruptive actions.

A local shell can still send output and errors to a cloud model. Keep the
detailed audit report local and use IDs and sanitized summaries in chat.
The agent must stop affected checks if it cannot keep private data local
or sanitize output before it reaches the model.

The skill supplies instructions only. Its safeguards depend on the agent
and its tools, alongside sandboxing, OS permissions, user review, and
backups. Direct file removal requires a mechanism that preserves the
verified object's identity and approved scope during removal. An agent with
only path-based deletion must skip that work. Storage estimates may be
incomplete, and file or registration checks alone cannot establish that
an application works.

### What has been tested

Previous synthetic Windows tests covered audit reports, approval checks,
developer artifacts, and filtering private markers from tool output. In one
NTFS test, an unelevated process removed one approved ordinary file through
the same handle used to verify its identity. The test rejected a replaced
target and a parent junction swap, and protected fixture files stayed intact.

The repository ships instructions only. Directory and hardlink removal,
other Windows configurations, actual skill installation, and cloud telemetry
or retention remain unverified.

## License

MIT. See [LICENSE](LICENSE).
