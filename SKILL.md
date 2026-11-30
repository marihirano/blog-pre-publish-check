---
name: pre-publish-check
description: Check a blog post or article before it goes live. Fixes spelling and punctuation, writes missing alt text, flags images that may need blurring, and suggests rewrites without applying them. Use when someone says "check my post", "audit this draft", or "is this ready to publish".
---

# Pre-publish check

A careful last pass on a draft before it goes public. It fixes only what is objectively wrong, never touches the writer's voice, and lists everything else for the writer to decide.

## What counts as the draft

Any of these:
- A Markdown file (from Obsidian, iA Writer, VS Code, a static site, etc.)
- Text pasted into the chat
- A document from a connected app, such as Google Docs or Notion

Images embedded in the draft are part of the check when you can open them. If you can't see an image, say so in the report instead of guessing what's in it.

## Ground rules

1. **Keep the original.** When the draft is a file you can write to, save an untouched copy next to it first, named `<title> (before check).md`. If that name is taken, add a number. Never overwrite an existing copy.
2. **Fix mechanics only.** Spelling, punctuation, subject–verb agreement, doubled words, stray or missing capitals, broken Markdown. Leave everything else alone.
3. **Never rephrase.** Word choice, sentence structure, tone, length and humour belong to the writer. A sentence that's clunky but correct goes in "For you to decide", not in the text.
4. **Respect deliberate style.** Lowercase headings, fragments, slang, British or American spelling: if it appears consistently, it's a choice, so keep it. When unsure, put it in "For you to decide".
5. **Don't invent facts.** Don't change names, numbers, dates, links or quotes. If something looks wrong, ask about it in the report.

## Steps

### 1. Fix mechanics
Correct the mechanical errors described above, in place: in the file if you can edit it, otherwise in a corrected copy of the full text in your reply. Keep track of every change for the report.

### 2. Alt text
Find every image and video embed. Its alt text needs writing when it is:
- missing or empty
- a file name (`IMG_2041.png`, `Screen Shot 2026-11-03.png`)
- camera-roll or app wording ("Pasted image", "CleanShot", "image 3")
- a generic word alone ("image", "screenshot", "photo")
- shorter than about 15 characters

Write alt text from what the image actually shows, in the context of the paragraph around it. Say what a sighted reader would get from it: one sentence, usually under 125 characters, without "Image of…". For a screenshot of an interface, name the screen and the one thing that matters in it. Keep the embed syntax exactly as it was (Markdown `![alt](path)`, Obsidian `![[file.png|alt]]`, HTML `alt=""`) and only change the alt part.

If you can't open the image, leave its alt text alone and list it under "Check before publishing".

### 3. Look for things to blur
Look through every image you can open for anything the writer might not want public:
- names, email addresses, phone numbers, home addresses
- bank, card or account details, invoices, balances
- other people's faces, messages or profile pictures
- API keys, tokens, passwords, private URLs and document IDs
- notifications, browser tabs or bookmarks that reveal something personal
- client names or confidential work

**Never blur or edit an image yourself.** List each one with where it appears and what to cover.

### 4. Write suggestions, don't apply them
Note sentences that are hard to read, ambiguous or repetitive, and suggest a rewrite for each. Keep it short: only the ones that really matter, at most about eight. Keep each suggestion in the writer's voice.

### 5. Report
End with this report and nothing else after it:

```
## Pre-publish check: <title>

### Fixed
- <each mechanical fix: "teh → the" (paragraph 3)>
- <each alt text written: image → the new alt text>
(or "Nothing needed fixing.")

### For you to decide
- "<original sentence>" → "<suggested rewrite>": <why, in a few words>
(or "Nothing to suggest.")

### Check before publishing
- <image>: <what might need blurring, and where in the image>
- <anything you couldn't check, and why>
(or "Nothing found.")
```

If you saved an original copy, say where in one line above the report.

## Notes

- Short drafts get short reports. Don't pad any section.
- If the writer asks you to apply some suggestions afterwards, apply only those, exactly as listed.
- Orphans (one word alone on a heading's last line) are better fixed in the site's CSS with `text-wrap: pretty` (or `balance` for headings) than by editing the words.
