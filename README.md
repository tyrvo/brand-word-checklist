# A word list for your captions

A recipe for checking video captions against a list of your brand and product words, so wrong spellings get caught before you post.

This is not an app. There is no code in this repository. It is the idea, the logic, a list of safety rules, and a prompt you paste into your AI assistant so it helps you build your own version for your own setup.

This is a checklist, not a cure. It helps you catch errors. It does not stop them from happening.

## The problem

Automatic captions guess words. Brand names, product names and made-up words get misspelled. The caption tool I used has no custom vocabulary, so a wrong word stays wrong until a human reads it. Even a speech-to-text tool made the same kind of mistake in my notes. Only someone who knows the subject catches it.

## How the tool works

1. **Write the word list.** One plain text file: every brand and product word spelled exactly right, one per line. Add the common wrong spellings you have already seen, if you like.
2. **Pull the captions as plain text.** If your editor stores captions as ordinary text elements, a script or an assistant can read them out. If it cannot, export or copy them.
3. **Compare.** For each caption, look for near matches of your words that are not exact matches. A word that looks almost like "Brandname" but is not "Brandname" gets flagged.
4. **Show the flags.** A short list: video, caption, what was found, what the list says.
5. **Fix after approval.** A person looks at every flag and approves the fix. Only then are captions changed.

## Rules it must never break

- Flag first, change later. Never rewrite a caption without a person approving it.
- The word list is the only source of truth. Do not let the AI "improve" other words.
- Keep a copy of the original captions before any change, because a change may not be easy to undo.
- Stop and ask on anything unexpected.
- Keep tokens and keys out of the word list and out of chats.

## What you need

- Your word list. You write it. Nobody else knows your words.
- A way to get your captions out as plain text, from the editor you use. Read that editor's current rules and options for connecting other tools.
- An AI assistant to help you build it.

## The prompt

Paste this into your AI assistant. It should ask you questions first. Answer honestly, including "I don't know".

````text
You are helping me build a small personal checklist tool for my video captions. It compares my captions with a word list of correct brand and product words and flags the ones that look wrong. It does not change anything until I approve.

Work in this order and do not skip ahead.

STEP 1 - Questions first. Ask me, a few at a time, in plain language: which tool I make captions in; whether I can export or copy captions as plain text; how many brand and product words I have; how many videos at a time; how comfortable I am with a terminal and code, from 1 to 5. Summarise my answers and ask me to confirm.

STEP 2 - Word list. Help me create a plain text word list, one correct word per line. Ask me about commonly misspelled variants I have already seen. Do not invent words.

STEP 3 - Plan. Propose a short plan in plain English: get captions as text, compare against the list, show flags, wait for my approval, apply fixes. Ask me to approve it. Explain any term you use.

STEP 4 - Build in small pieces and wait for me between pieces: (a) read captions, (b) compare with near-match detection, (c) print a flag list, (d) apply approved fixes. Rules from the start:
- Flag first. Never change a caption without my approval for that specific flag.
- Only my word list defines what is correct. Never change other words.
- Save the original captions before any change.
- Print a short summary: captions read, flags found, fixes applied.
- Never put keys or tokens in the word list, logs, or this chat.

STEP 5 - Test with made-up words and captions. Include a correct word, a near miss, a word that is a real word in another sense, and a caption with no brand word. Show me the results, including any false flags.

STEP 6 - First real use on one video. I review every flag.

Throughout: explain in plain language, say plainly that this is a checklist and not a guarantee, and do not add features I did not ask for.
````

## What a human must still check

- Every flag. Some will be false alarms.
- The captions the list does not cover: wrong words that are not on your list are not caught.
- The final video, watched with captions on, before you post.
- That your original captions are saved.

## Limits and honesty

- It only finds words that look close to words on your list.
- It does not make a caption tool understand your vocabulary. It gives you a second pair of eyes.
- Editor and caption tools change how they connect to other tools. Check their current rules.
- I am not affiliated with any caption or editing tool. You are responsible for what you publish.

## Questions

DM @tyrvo.tools on Instagram.

Licence: CC BY 4.0 (see LICENSE).
