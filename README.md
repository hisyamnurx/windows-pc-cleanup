# Windows PC Cleanup

**Verify first. Clean second. Protect everything else.**

Windows PC Cleanup is an instruction-based Agent Skill for auditing disk usage
and reclaiming space on Windows. It helps an agent investigate temporary files,
caches, old installers, unused applications, and development artifacts, then
document which targets are worth removing.

Each recommendation includes evidence, risks, and expected savings.
The agent waits for approval of specific targets and rechecks them before
acting. This matters on developer PCs, where a cache, build folder, or old
runtime may still serve an active project.

## Requirements

- Windows 10 or Windows 11.
- An agent with local filesystem and shell access to the Windows PC.
- OpenAI Codex is the primary target. The skill follows the open Agent Skills
  format. Antigravity, Claude Code, Gemini CLI, and OpenCode are intended
  portability targets whose behavior has not been verified.
  [Agent Skills specification](https://agentskills.io/specification)

## Install in Codex

With Git installed, open PowerShell in the project folder you use with Codex.
Run these commands to install the skill for that project.

```powershell
New-Item -ItemType Directory -Path '.agents\skills' -Force | Out-Null
git clone https://github.com/hisyamnurx/windows-pc-cleanup.git .agents/skills/windows-pc-cleanup
```

Open Codex in that project and select `windows-pc-cleanup` from the skill
picker. In Codex CLI or the IDE extension, type `$windows-pc-cleanup` to
select it. Restart Codex if the skill does not appear.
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

**Audit and clean with approval**

> Audit my Windows system volume and propose cleanup candidates with IDs,
> evidence, risks, and expected savings. Wait for me to approve specific IDs.
> Then recheck and clean only those targets, verify the outcome, and save the
> result report to my Desktop.

After reviewing the table, reply with the IDs and actions you intend to
approve. For example, “Approve removing only the verified cache in C-03.”

## Workflow

1. **Audit** — Measure storage and inspect the agreed scope in read-only mode.
2. **Verify** — Check ownership, usage, recoverability, links, and realistic
   savings. Deliver `WINDOWS_CLEANUP_AUDIT.md` with the findings.
3. **Approve** — Review the table and approve specific targets and actions.
4. **Clean** — Recheck the approved targets and skip changed or unsafe items.
5. **Report** — Record removals, skipped items, checks, and the actual
   free-space change in `WINDOWS_CLEANUP_RESULT.md`.

The skill resolves the intended user's Windows Desktop known folder and
preserves existing report files. If that Desktop is unavailable or would
sync the report externally, the agent asks for a local destination.

## Safety and limitations

The skill directs the agent to protect system components, personal data,
secrets, browser and application profiles, active development tools, and
work outside the approved scope. It skips unverifiable targets and requires
separate authorization for privilege changes or disruptive actions.

The skill supplies instructions only. Its prompt-based safeguards do not
replace sandboxing, OS permissions, user review, or backups. Actual behavior
depends on the agent and its local access. Storage estimates may be incomplete,
and background activity can affect measured free space. File and registration
checks alone cannot demonstrate that an application works.

## License

MIT. See [LICENSE](LICENSE).
