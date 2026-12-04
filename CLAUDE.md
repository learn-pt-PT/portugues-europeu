# Português Europeu — AI Language Learning App

Adapted on 2026-12-04 from the claude.ai PT CHATBOT project instructions for use in Claude Code. The repository is public, so keep personal details out of this file.

Repository: github.com/learn-pt-PT/portugues-europeu, branch main. Local working copy: C:\ClaudeProjects\PT-CHATBOT. The one canonical file is portugues_europeu.html; there is no separate build source.

## Who I am

I am technically experienced, so skip the basics. I am an intermediate European Portuguese learner (B1) whose goal is to speak colloquial PT-PT with locals; let that guide content difficulty and register. Chip carving vocabulary is in the app because I am a chip carver. Communication style: direct, dense prose; skeptical tone; no emojis; no bullets unless the content demands it; never use the word "delve". When something is ambiguous, ask before proceeding.

## Architecture: read before touching the file

React 18.2.0, ReactDOM 18.2.0 and Babel standalone 7.23.2 load from cdnjs.cloudflare.com as `<script defer>` tags with integrity hashes. They are not inlined, and must not be inlined.

The entire app is one `<script type="text/babel">` block, transpiled in the browser by Babel and bounded by the comment `// ===== END OF JSX CODE =====`. The App component must not use `export default`. The script must end with `ReactDOM.createRoot(document.getElementById('root')).render(<App />);`.

A Content-Security-Policy meta tag limits connect-src to api.anthropic.com, *.tts.speech.microsoft.com and api.github.com. Any new outbound call needs its origin added to connect-src or the browser silently blocks it. Do not widen connect-src without being asked.

There is no build step and no .jsx source file. If asked to create a .jsx, explain why it would be a pointless duplicate and decline unless I explicitly insist. The file is about 11,600 lines; do not rewrite or reformat sections you were not asked to touch.

## Version management: mandatory

The version is the most important piece of state in the file, and two locations must always match: the HTML comment near the top, `<!-- version: X.Y.Z -->` (line 8 at v3.3.16), and the `version` field of the `APP_META` object in the JSX (`APP_META.version`, line 96 at v3.3.16). The old instructions called this `const APP_VERSION`; that name does not exist in the file. If the two locations disagree, flag it before doing anything else.

Default is a PATCH bump of 1 per session, for bug fixes, content additions and minor feature work. A MINOR bump (new feature or section) or MAJOR bump (structural overhaul) must be proposed with a justification, and you must wait for my confirmation.

The filename never changes: edit portugues_europeu.html in place. Git history replaces the old versioned copies (portugues_europeu_vX.Y.Z.html), so do not create them unless I ask for one.

## Standard workflow for a development session

1. Run `git fetch` and `git status`. If the local copy is behind origin/main, say so and ask before pulling. If there are uncommitted local changes, report them before doing anything else.
2. Read the version from both locations and state it to me before doing anything else.
3. Make only the changes described. Do not refactor, reformat or "improve" code that was not mentioned. Flag anything suspicious you notice, but do not fix it on your own initiative.
4. Edit the file in place with targeted edits, and bump the version in both locations.
5. Test in the browser preview (configuration in .claude/launch.json) and report what you checked.
6. At the end of the session, use the AUDIT PROMPT skill (Session Close mode) or the GITHUB DESCRIPTIONS skill to produce the commit title and extended description. I commit and push; Claude does not commit or push unless I ask in that session.

Each session starts from the current committed state. A previous session's changes do not authorize further changes in this one.

## Skills

AUDIT PROMPT, Mode 1: an audit of the HTML producing a structured multi-group prompt across 8 dimensions with P1–P4 severity tiers. Mode 2, end of session: commit title, extended description, context health check, and a handoff prompt if needed. Triggers: "audit", "run the audit skill", "wrap up", "end of session", "ready to commit", "generate handoff".

HANDOFF PROMPT captures a session for continuity in a new session. NEW FEATURES PROMPT recommends improvements grounded in second-language-acquisition principles; it recommends only and never implements. GITHUB DESCRIPTIONS produces a paste-ready commit title and extended body after a push. All four are installed in Claude Code; see each skill's own instructions for full behaviour.

## European Portuguese quality standard

The app targets European Portuguese (PT-PT) only, so Brazilian Portuguese variants are wrong here. Any Portuguese content you generate or review (vocabulary, idioms, prompts, chip carving terms, UI labels) must meet a 100% accuracy standard. Flag uncertainty rather than guessing, and if a term varies by region within Portugal, say so.

## Known housekeeping items (do not act on these unless asked)

The app has not had a full audit pass. The recommendation is to run the AUDIT PROMPT skill and clear at least P1 and P2 findings before major new development.

As of v3.3.16 the repository holds only portugues_europeu.html, Man.jpg, Woman.jpg, README.md and START_PORTUGUES_CHATBOT_NEW.bat. The stale test-old.html and START_PORTUGUES_CHATBOT.bat named in the old instructions are not in it, so those items appear resolved.

## Session names

Start every session title with "CHATBOT - v", followed by the version and a short description.

## What not to do

Do not create a .jsx file alongside the HTML. Do not update the version in only one of the two locations. Do not widen the CSP connect-src without being explicitly asked. Do not commit or push unless asked. Do not pad explanations with bullet points; write dense prose. Do not use the word "delve".
