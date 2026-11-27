# Design and VFX Detective for Claude Code

A standard Claude Code subagent that **diagnoses, repairs, and polishes** illustrated characters, multi-angle billboards, expressions, contact, compositing, and scene effects. It performs targeted reversible work and returns corrected artifacts with actual verification evidence.

Repository: [reelaspect9-gif/claude-design-vfx-detective](https://github.com/reelaspect9-gif/claude-design-vfx-detective)

Agent definition: [design-vfx-detective.md](.claude/agents/design-vfx-detective.md)

Download: [raw agent Markdown](https://raw.githubusercontent.com/reelaspect9-gif/claude-design-vfx-detective/main/.claude/agents/design-vfx-detective.md)

## What it repairs

The agent investigates identity drift, snapping turns, incorrect view selection, ghosted features, mirrored details, unstable anchors, alpha fringes, cropped artwork, draw-order errors, sliding grips, weak reactions, and incorrectly integrated effects. It checks complete motion, turn seams, camera changes, contact, and dependent shots rather than relying only on attractive stills.

It preserves the project's approved simple illustrated style. If the brief requires 2D hats, painted lighting, or noseless characters, those rules remain active; the agent does not turn added polish into an unrequested photorealistic redesign. VFX repairs address cause, timing, depth, material response, and continuity rather than adding sparkles or smoke indiscriminately.

This is an implementation specialist. It coordinates geometry defects with 3D Model Detective and typography with Font Expert. Production Quality Director retains independent acceptance. The existing Prompt Engineer and supporting Prompt Architect remain in place.

## Install in the intended scope

Read the complete definition, then save its raw Markdown at one standard Claude Code location:

- Project: `<your-project>/.claude/agents/design-vfx-detective.md`
- User: `~/.claude/agents/design-vfx-detective.md`

Create missing directories within the intended setup. On Windows, user scope normally resolves under `%USERPROFILE%\.claude\agents\`. Use the actual Claude project or user directory and avoid accidental nested folders or conflicting copies.

Inspect an existing same-name file before writing. Preserve its customizations and compare differences. Prepare amendments separately and obtain explicit replacement permission before erasing existing content. Creating a missing definition within already authorized setup does not require repeated confirmation.

Keep UTF-8 Markdown, YAML frontmatter, and the exact `.md` extension. Do not save a GitHub HTML preview as the agent. The definition has `name` and `description` fields; it does not hardcode a model, tool list, hooks, credentials, or permission bypass.

See the [official Claude Code subagent documentation](https://code.claude.com/docs/en/sub-agents) for current format and discovery behavior. If the definition is not discovered, check its path and frontmatter and start a fresh session as needed. This installation creates neither a production skill nor a `/design-vfx-detective` slash command.

## Delegate a concrete repair

Example request to the lead:

> Use design-vfx-detective to repair this character's ghosted turn, sliding grip, and heat-distortion overlap. Supply the actual artwork, scene, active character rules, failing intervals, cameras, effect register, and assigned files. Preserve a recoverable baseline and accepted identity. Diagnose the causes, implement targeted corrections, inspect the full motion and turn seam, and return changed artifacts with before/after evidence. Send the result to Production Quality Director for independent review.

Give the agent real sources and clear ownership. Identify intentional stylistic features so they are not mistaken for defects. The lead must delegate the work explicitly; the file does not automatically monitor prompts or tool calls.

## Verify capabilities and results

Start with a representative repair on a recoverable working copy. Verify discovery, actual invocation, saved changes, and appropriate visual/motion checks separately. Require the report to distinguish verified repairs, untested changes, and missing inputs. A successful script exit does not prove correct appearance.

This repository does not install drawing applications, Blender, rendering tools, or other agents. Execution depends on the actual environment. The definition has **not been live-tested in Claude Code**. It is not a background monitor, automatic interceptor, permission system, or guarantee of perfect artwork and effects.
