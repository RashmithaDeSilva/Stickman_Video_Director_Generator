# Stickman Video Director Generator

A single-file HTML tool that creates a **master prompt** for your own video category. Give that prompt to Claude to build a **reusable Claude Skill** that directs 2D stickman videos, from story ideas to a full production package.

## ✨ Features

- One `.html` file with HTML, CSS and JavaScript. No install or server, and the page works offline.
- Form fields for your channel, genre, story, engagement and export settings
- Original horror / survival thriller defaults, ready to edit
- Live preview (after the first generation), copy, and `.txt` / `.md` download
- Runs in your browser. The page uploads nothing.

## 🚀 How to Use

1. Download `stickman-video-director.html` from this repository (or use **Code → Download ZIP** and extract it).
2. Double-click the file to open it in your browser.
3. Fill in the fields you want. Fields with default values can stay as they are.
4. Click **Generate Master Prompt**.
5. Copy or download the prompt.

## 📝 Inputs

| Section | What you can set |
|---|---|
| My Inputs | Channel link, video links, frames, notes on the look |
| Channel Identity | Video format, genre, subgenres |
| Story Settings | Words per second, ending styles |
| Engagement Plan | Start, middle and end prompts, pinned comment |
| Production & Export | Sound design, text-to-speech, sound list, export size |

Blank links and frames stay as `[PASTE ...]` / `[ATTACH ...]` placeholders. Blank notes become `None`.

## 🧠 Create Your Reusable Skill

1. Start a new chat in [Claude](https://claude.ai) and paste your master prompt.
2. **Attach your frames** (8–12 per video, from the start, middle and end). The tool adds only their file names to the prompt, not the images. Links alone may not let Claude see the animation style.
3. Review the **Style Bible** and ask for any corrections. Ask Claude to update the skill files to match.
4. Ask Claude: *"Package the skill as a ZIP, with a folder named after the skill and SKILL.md inside."*
5. In Claude, go to **Customize → Skills → + → Create skill → Upload a skill**, then upload the ZIP.
6. Turn the skill on. In a new chat, type: *"Use my stickman-video-director skill."*

Skills need **code execution** enabled. Menus and availability can change, so see [Use Skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

## 🎬 What the Skill Does

The prompt asks Claude to build this workflow:

**Idea count → Story ideas → Pick or regenerate → Duration → Ending style → Production package**

The package includes the script, hooks, calls to action, character and environment sheets, scene prompts, sound design, voice direction, thumbnail, publishing text and an assembly checklist.

## 💡 Tips

- **Other categories:** change the genre and subgenres, then check the ending styles and engagement text. Some horror wording, such as "scariest moment" in the fixed rules, does not change automatically, so edit it in the generated prompt.
- **Multiple skills:** every prompt uses the name `stickman-video-director`. For another category, replace **all** occurrences with a unique name, such as `stickman-scifi-director`.
- **Saved entries:** your browser may remember typed values. Selected images are not saved. Use **Reset all** to clear the form.
- **Review the results:** check word counts, timing and originality, and follow YouTube's policies before publishing.