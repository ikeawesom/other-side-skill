# other-side-skill

An AI skill that argues the other person's side of a disagreement before it judges yours.

## Example

An illustration, not a recorded session.

```text
You: /other-side my friend cancelled on me again. I'm about to send "wow. again. don't bother inviting me next time."

AI: Their side - maybe something came up that they didn't want to explain over text...
One thing you got wrong - "don't bother inviting me" is a threat, not a request.
One thing you got right - getting ready and then being cancelled on costs you something.
Still unknown - did they tell you why?
```

## What it does

- Gives the other person's side as fairly as it can, marking guesses with "maybe".
- Names one thing you got wrong and one thing you got right. If nothing is clearly wrong, it says "nothing major".
- Asks the one question only the other person can answer.
- Doesn't write or send a message unless you ask.

## Install

### Option 1: ask your AI

Paste this into your AI tool:

```text
Install the other-side skill for me.

1. Download https://raw.githubusercontent.com/ikeawesom/other-side-skill/main/skills/other-side/SKILL.md exactly as it is, and show me what it says.
2. Pick the skills folder for the tool you are: Claude Code uses ~/.claude/skills/. Codex, Cursor, Antigravity and Gemini CLI use ~/.agents/skills/. If you are something else, stop and ask me.
3. If that folder already has a skill called other-side, stop and tell me. Don't overwrite it.
4. Wait for my OK, then save it as other-side/SKILL.md inside that folder.
5. Check that it worked, and tell me how to run it and if I need to restart.
```

### Option 2: by hand

| Tool | Skills folder |
|---|---|
| Claude Code | `~/.claude/skills/` |
| Codex, Cursor, Antigravity CLI, Gemini CLI | `~/.agents/skills/` |

macOS or Linux:

```bash
# Claude Code. For Codex, Cursor, Antigravity CLI or Gemini CLI use: skills="$HOME/.agents/skills"
skills="$HOME/.claude/skills"
git clone https://github.com/ikeawesom/other-side-skill.git
mkdir -p "$skills"
if [ -e "$skills/other-side" ]; then echo "other-side already exists - nothing copied"; else cp -R other-side-skill/skills/other-side "$skills/other-side"; fi
```

Windows PowerShell:

```powershell
# Claude Code. For Codex, Cursor, Antigravity CLI or Gemini CLI use: $skills = "$HOME\.agents\skills"
$skills = "$HOME\.claude\skills"
git clone https://github.com/ikeawesom/other-side-skill.git
New-Item -ItemType Directory -Force $skills | Out-Null
if (Test-Path "$skills\other-side") { "other-side already exists - nothing copied" } else { Copy-Item -Recurse other-side-skill\skills\other-side "$skills\other-side" }
```

Then start a new session. If the skill does not show up, restart the tool.

### Option 3: any chatbot

Open [SKILL.md](skills/other-side/SKILL.md), copy everything below the second `---` line, and paste it into ChatGPT, Gemini, Claude.ai or another AI chatbot. Then type `/other-side` and your request in the same message. It only needs what you type, so it works in a chat window.

## Use

Run it, then say what happened and what you plan to say.

| Tool | How to run it |
|---|---|
| Claude Code | `/other-side` |
| Codex | `$other-side`, or pick it from `/skills` |
| Cursor | type `/`, then pick `other-side` |
| Antigravity CLI | `/other-side` |
| Gemini CLI | ask for the other-side skill by name |

## Update

Paste this into your AI tool:

```text
Download https://raw.githubusercontent.com/ikeawesom/other-side-skill/main/skills/other-side/SKILL.md and show me how it differs from my installed other-side skill (Claude Code: ~/.claude/skills/other-side/SKILL.md. Codex, Cursor, Antigravity and Gemini CLI: ~/.agents/skills/other-side/SKILL.md). Wait for my OK before you replace it.
```

Or by hand: run `git pull` in your `other-side-skill` folder, move your old `other-side` folder out of your skills folder to somewhere safe as a backup, then run the copy command again.

## Uninstall

Delete the folder `other-side` from your skills folder (`~/.claude/skills/other-side` or `~/.agents/skills/other-side`).

## Works with

| Tool | Status |
|---|---|
| Claude Code | Tested - first reply only, see CHANGELOG |
| Codex | Should work - follows its published skills format, not tested yet |
| Cursor | Should work - follows its published skills format, not tested yet |
| Antigravity CLI | Should work - follows its published skills format, not tested yet |
| Gemini CLI | Should work - follows its published skills format, not tested yet |
| ChatGPT, Gemini chat, Claude.ai and other chatbots (pasted text) | Should work - follows its published skills format, not tested yet |

## Limits

- You've only told it your half. Their side is a guess, not what they think.
- It can still find something to fault when you're right. Read it as another view, not a verdict.
- If someone is threatening or hurting you, get help from a person you trust or your local emergency number.

## Licence

Free to use for your own projects, including paid client work, but not to resell or share again - see [LICENSE](LICENSE).

## Made by

Made by Ike Lim - ikelim.dev
