# Repo rules

## Topic folders

- One folder per topic in the Notion Short Videos database.
- Folder name: the topic's Ref, both parts zero-padded to two digits, a hyphen, then a short kebab-case slug of the Topic.
- Create a folder only when asked for that topic.

## post.md

Frontmatter, exactly these fields:

```yaml
---
title: ""         # Topic
ref: ""           # Ref, unpadded, quoted
category: ""      # Category
description: ""   # Summary
pubDate:
youtube:
teaserYoutube:
draft: true
---
```

- Leave the body empty until the topic's Script is final.
- Once it is, write the body as a blog post. Use the Script as the foundation, not the finished text: expand and restructure it as the post needs.

## prompt.md

- The downloadable prompt that gets the reader the result shown in the video.

## code/

- Add it only when the topic has real code. Otherwise do not create it.

## README.md

- Every folder gets a row in the README index, under its Category heading, sorted by Ref.

## Rules

- Everything here is public. No secrets, tokens or internal IDs; use `${VAR}` placeholders.
- Never commit, push or open a PR without an explicit yes to a direct question.
