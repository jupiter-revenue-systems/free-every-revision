# How to add the skill

A skill is a folder with one file in it, `SKILL.md`. Once it's added, Claude follows those instructions any time you ask for it.

The skill folder is `skill/every-revision/`.

Menu names change from time to time. If a name below doesn't match what you see, look for the word **Skills** in settings.

## Claude.ai (the website or the desktop app)

1. Zip the `every-revision` folder, so you have `every-revision.zip` with `SKILL.md` inside the folder.
2. Open Claude and go to **Settings**.
3. Open **Capabilities** and find **Skills**. If skills need code execution turned on, turn it on there.
4. Choose **Upload skill** and pick `every-revision.zip`.
5. Make sure the skill is switched on.
6. Start a new chat and say: "Use the every-revision skill."

## Claude Cowork

1. Zip the `every-revision` folder the same way.
2. In the Claude desktop app, open **Settings**, then **Capabilities**, then **Skills**.
3. Upload `every-revision.zip` and switch it on.
4. Start a new Cowork task, give it the folder with your client's feedback, and say: "Use the every-revision skill on this folder."

## Claude Code

Skills live in a `skills` folder. Copy this one in.

For every project on your computer:

```
mkdir -p ~/.claude/skills
cp -R skill/every-revision ~/.claude/skills/
```

For one project only, run this from that project's folder:

```
mkdir -p .claude/skills
cp -R /path/to/this/download/skill/every-revision .claude/skills/
```

Then start Claude Code and type `/every-revision`, or just say "use the every-revision skill."

## ChatGPT or any other AI

Open `skill/every-revision/SKILL.md`. Copy everything below the block at the top. Paste it as your first message, then attach the feedback.

## Check it worked

Ask: "What does the every-revision skill do?" Claude should describe building one list with a row per request. If it doesn't know the skill, it isn't switched on yet.
