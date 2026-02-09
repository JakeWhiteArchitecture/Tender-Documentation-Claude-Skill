# Installation Guide

## Requirements

- A **Claude Pro, Max, Team, or Enterprise** subscription (Skills require a paid plan)
- **Code execution** enabled in your Claude settings (Skills depend on this)

## Quick Install (Claude.ai)

### 1. Download the skill

On the GitHub page, click the green **Code** button, then **Download ZIP**. Save it somewhere you can find it.

### 2. Check the ZIP structure

Unzip the download and check the folder structure looks like this:

```
tender-documentation/
├── SKILL.md
└── references/
    ├── baseline-resi-single.md
    ├── baseline-resi-multi.md
    ├── baseline-commercial.md
    ├── junction-matrix.md
    └── roof-detail-matrix.md
```

GitHub sometimes adds `-main` to the folder name (e.g. `tender-documentation-main`). If so, rename it to just `tender-documentation`, then re-zip the folder.

**Important:** The ZIP must contain the folder — not the files loose at root level.

### 3. Upload to Claude

1. Go to [claude.ai/settings/capabilities](https://claude.ai/settings/capabilities)
2. Scroll to the **Skills** section
3. Click **Upload Skill** and select your ZIP file
4. The skill should appear in your skills list as "tender-documentation"

### 4. Enable the skill

Toggle the skill **on** in Settings → Capabilities. It should now be active in all your conversations.

### 5. Test it

Start a new conversation and type:

> I need to put together a tender documentation list for a project.

Claude should recognise the trigger and begin the classification workflow — asking whether the project is commercial or residential, how many storeys, and so on.

## Troubleshooting

**Skill doesn't trigger:** Check that the skill is toggled on in Settings → Capabilities, and that Code Execution is also enabled. Try a fresh conversation — skills sometimes don't activate mid-conversation.

**Claude produces a React component or HTML instead of a spreadsheet:** The skill explicitly instructs Claude to output .xlsx files. If this happens, remind Claude: "Output as an Excel spreadsheet, not an interactive component."

**Reference files not loading:** Make sure the `references/` folder is inside the skill directory in your ZIP, not alongside it. The folder structure matters.

**ZIP structure wrong:** The most common install issue. Your ZIP should contain one folder at root level, and that folder should contain `SKILL.md` and `references/`. Not files loose at the top level, and not a folder-within-a-folder.
