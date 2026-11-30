# Pre-publish check

A Claude skill for a careful last pass on a blog post before it goes live.

It fixes what's objectively wrong, never rewrites your voice, and hands you a short report:

- **Fixed:** spelling, punctuation and grammar mechanics, plus alt text written for images that had none (or had useless alt text like `IMG_2041.png`)
- **For you to decide:** clunky sentences with a suggested rewrite. Nothing here is applied unless you say so.
- **Check before publishing:** screenshots that may show names, emails, account details, keys or anything else you might want to blur

It works with any draft: a Markdown file (Obsidian, iA Writer, a static site), text pasted into the chat, or a Google Doc or Notion page if you've connected those apps. When it edits a file, it saves your original next to it first.

## Why I built it

I write a weekly post about my design projects in Obsidian, and kept shipping posts with typos, missing alt text and, once, a screenshot showing my bank's name. This is the check I run on every post now, rebuilt so it works for anyone, whatever they write in.

The one rule I care about most: **it never rephrases.** Fixing a comma is objective; rewriting a sentence isn't. So rewrites are always a suggestion you choose to accept.

## Install

**Claude app (claude.ai or desktop):** download this folder as a .zip and upload it in the Skills section of the app's settings.

**Claude Code:** copy the `pre-publish-check` folder into `~/.claude/skills/`.

## Use

Say something like:

- "Check my post before I publish it" (attach the file or paste the text)
- "Run a pre-publish check on drafts/my-post.md"
- "Is this ready to publish?"

See [examples/](examples/) for a sample draft and the report it produced.

## Tip

Orphans (one lonely word on a heading's last line) are better fixed in your site's CSS than by editing the words: `text-wrap: pretty` for paragraphs, `text-wrap: balance` for headings.

## Licence

MIT. See [LICENSE](LICENSE). Made by [Mari Hirano](https://www.marihirano.com).
