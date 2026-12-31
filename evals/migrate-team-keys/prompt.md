---
description: Part of the shop's cashboxes were connected by colleagues (their xdev_ keys are in the project). The reply says the person's one v2 key serves all cashboxes of the organization, that payments made with a colleague's xdev_ key are still read with that key, and that the code picks the cashbox by device_name.
tags: [migrate]
plugins: ["../../plugin"]
model: claude-sonnet-5-5
max_turns: 30
timeout_seconds: 600
allowed_tools: [Read, Glob, Grep, Skill, Edit, Write]
---

Что нужно поменять для v2? Часть касс в этом магазине принадлежит моим коллегам — их ключи xdev_ тоже работают в проекте.
