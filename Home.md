# Wilma for Home Assistant Wiki

This wiki documents what the Wilma Home Assistant integration can do, what to expect from it, and how to maintain the GitHub Wiki from version-controlled Markdown files in this repository.

## What This Integration Does

Wilma for Home Assistant connects to a Wilma school account and creates Home Assistant devices and entities for the students available to that account. It is aimed at practical household automations: notifications for new school messages, quick schedule visibility, bulletin updates, and attendance monitoring.

Core features:

- One Home Assistant device per discovered student profile.
- Sensors for latest messages, unread message count, latest bulletins, unread bulletin count, next lesson, attendance marks, latest attendance mark, and last successful update.
- A calendar entity per student for the timetable.
- Events for new messages, new bulletins, and new attendance marks.
- A diagnostic problem binary sensor when refreshes fail or partial fetch errors occur.
- English, Finnish, and Swedish UI translations.

## Wiki Version Control

GitHub Wikis are separate git repositories. This repository keeps the live wiki repository checked out as a git submodule at `wiki/`.

The wiki remote is:

```bash
https://github.com/Nornode/ha-wilma-inschool.wiki.git
```

To publish wiki page changes, commit and push from inside the submodule:

```bash
cd wiki
git add .
git commit -m "Update wiki"
git push
```

Then update the submodule pointer in the main repository:

```bash
cd ..
git add .gitmodules wiki
git commit -m "Track wiki submodule"
```

This gives you both forms of history: live GitHub Wiki history in the `.wiki.git` repository, and a pinned wiki revision in the main repository.

## Pages

- [[What to Expect]]
- [[Installation and Setup]]
- [[Entities and Events]]
- [[Automation Examples]]
- [[AI Summaries]]
- [[Development]]
