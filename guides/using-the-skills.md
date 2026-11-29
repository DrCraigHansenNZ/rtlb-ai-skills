# Using the skills in Claude, ChatGPT and Gemini

Each skill is a folder in [`/skills`](../skills). It holds a `SKILL.md` file (the instructions) plus supporting files: references, templates and examples. You don't need any technical knowledge to use them.

App menus change from time to time. If a step below doesn't match what you see, look for similar wording.

## Step 1: Get the skill files

**Easiest:** download the whole repository.

1. On the repository's main page on GitHub, click the green **Code** button.
2. Click **Download ZIP**.
3. Unzip (extract) the file on your computer.
4. Open the `skills` folder. Each skill has its own folder, for example `iep-goal-drafter`.

> Coming soon: each release will include a separate zip file for each skill, so you can download just the one you need from the **Releases** section on the right of the repository page.

## Step 2: Add the skill to your AI tool

### Claude (claude.ai or the Claude app)

Claude supports skills directly. Claude reads the `SKILL.md` and uses the skill automatically when your request matches.

1. Make a zip file of **one skill folder** (for example, right-click the `iep-goal-drafter` folder and choose "Compress" or "Send to › Compressed (zipped) folder").
2. In Claude, open **Settings**, then **Capabilities** (sometimes listed as **Skills**). You may need to turn on code execution and file creation first.
3. Choose **Upload skill** and select your zip file.
4. Start a new chat and ask for what you need, for example "Help me draft IEP goals for a Year 4 ākonga…".

Skills are available on paid Claude plans. Check Claude's help pages for current details.

### ChatGPT (custom GPT)

Creating a custom GPT needs a paid ChatGPT plan.

1. In ChatGPT, go to **GPTs**, then **Create**, then the **Configure** tab.
2. **Name:** for example "IEP goal drafter (NZ)".
3. **Instructions:** open the skill's `SKILL.md` in a text editor. Copy everything **below** the second `---` line and paste it in.
4. **Knowledge:** upload the files from the skill's `references/` and `templates/` folders, and one example from `examples/`.
5. Click **Create**. Keep it private ("Only me") unless your school has agreed otherwise.

### Gemini (Gem)

1. In Gemini, open **Gems** (Gem manager), then **New Gem**.
2. **Name:** for example "IEP goal drafter (NZ)".
3. **Instructions:** paste everything below the second `---` line of `SKILL.md`.
4. **Knowledge:** add the files from `references/` and `templates/`.
5. Save, and start a chat with your Gem.

### Any other AI tool (quick method)

Paste the contents of `SKILL.md` at the start of a new chat, then your request. Paste a template too if the tool can't take file uploads. This works, but you'll need to do it each time.

## Step 3: Use it safely

- **Never paste identifiable information** about ākonga, whānau or staff. Read the [privacy and safe-use guide](privacy-and-safe-use.md).
- Treat everything the AI writes as a **draft**. Check it, change it, and make it yours.
- You remain professionally responsible for what you use.

## Updating a skill

When a new version is released, check the [CHANGELOG](../CHANGELOG.md), download the new files, and upload or paste them again in place of the old version.

---

*Created by Dr Craig Hansen, Summit Institute (summitinstitute.ac.nz). Licensed under CC BY 4.0.*
