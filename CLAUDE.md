# Português Europeu — AI Language Learning App

Adapted on 2026-12-04 from the claude.ai PT CHATBOT project instructions for use in Claude Code. The repository is public, so keep personal details out of this file.

Repository: github.com/learn-pt-PT/portugues-europeu, branch main. Local working copy: C:\ClaudeProjects\PT-CHATBOT. The one canonical file is portugues_europeu.html; there is no separate build source.

## Who I am

I am technically experienced, so skip the basics. I am an intermediate European Portuguese learner (B1) whose goal is to speak colloquial PT-PT with locals; let that guide content difficulty and register. Chip carving vocabulary is in the app because I am a chip carver. Communication style: direct, dense prose; skeptical tone; no emojis; no bullets unless the content demands it; never use the word "delve". When something is ambiguous, ask before proceeding.

## Architecture: read before touching the file

React 18.2.0 and ReactDOM 18.2.0 load from cdnjs.cloudflare.com as `<script defer>` tags with integrity hashes. Babel standalone 7.23.2 also comes from cdnjs with its integrity hash, but is loaded on demand by the app loader (below), not as a tag in `<head>`. None of the three is inlined, and none must be inlined.

The entire app is one JSX block, `<script type="text/plain" id="pe-app-src">`, bounded by the comments `// ===== BEGINNING OF JSX CODE =====` and `// ===== END OF JSX CODE =====`. The App component must not use `export default`. The block must end with `ReactDOM.createRoot(document.getElementById('root')).render(React.createElement(App));`.

Since v3.3.17 the block is not `type="text/babel"`, so Babel no longer runs it automatically. A small plain-JS script at the end of `<body>`, bounded by `// ===== APP LOADER =====` and `// ===== END OF APP LOADER =====`, reads the block, hashes it (FNV-1a plus length), and looks for compiled code under that hash in IndexedDB (database `pe_compiled`). On a hit it runs the cached code without downloading Babel; on a miss it loads Babel, compiles with the "react" preset only, runs the result and caches it. Edit the JSX block exactly as before: any change alters the hash and forces one fresh compile on the next load. Do not switch the block back to `text/babel` or add the "env" preset: down-levelling to old JavaScript was about 85% of the former 15-second start-up, and every supported browser runs the modern code natively. Measured at v3.3.17: under 5 s on a first load, 0.13 s from cache.

A Content-Security-Policy meta tag limits connect-src to api.anthropic.com, *.tts.speech.microsoft.com and api.github.com. Any new outbound call needs its origin added to connect-src or the browser silently blocks it. Do not widen connect-src without being asked. script-src allows 'self', cdnjs and 'unsafe-inline' (the loader runs the compiled code as an inline script); 'unsafe-eval' was removed in v3.3.17 and is not needed, so do not add it back.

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

## GitHub releases

Create a release only when I ask for one. When you do, always fill in both the title and the full release notes without asking me first; never publish a release with an empty or title-only body. Tag the version's own commit (annotated tag vX.Y.Z), use the commit title as the release title, and build the notes from that version's commit message or GitHub descriptions with the sections Changed this session, Not changed, Deferred and Known risks. Put bullet markers on list entries so GitHub renders them as separate lines, and leave out the Co-Authored-By line. A release for an older version gets the label "None" so the newest version keeps "Latest".

## Skills

AUDIT PROMPT, Mode 1: an audit of the HTML producing a structured multi-group prompt across 8 dimensions with P1–P4 severity tiers. Mode 2, end of session: commit title, extended description, context health check, and a handoff prompt if needed. Triggers: "audit", "run the audit skill", "wrap up", "end of session", "ready to commit", "generate handoff".

HANDOFF PROMPT captures a session for continuity in a new session. NEW FEATURES PROMPT recommends improvements grounded in second-language-acquisition principles; it recommends only and never implements. GITHUB DESCRIPTIONS produces a paste-ready commit title and extended body after a push. All four are installed in Claude Code; see each skill's own instructions for full behaviour.

## European Portuguese quality standard

The app targets European Portuguese (PT-PT) only, so Brazilian Portuguese variants are wrong here. Any Portuguese content you generate or review (vocabulary, idioms, prompts, chip carving terms, UI labels) must meet a 100% accuracy standard. Flag uncertainty rather than guessing, and if a term varies by region within Portugal, say so.

A PT-PT accuracy review covers every dataset that holds Portuguese, not a subset: PHRASES, IDIOMS, SLANG, FALSE_FRIENDS, COGNATES, OPPOSITES, WORD_ORDER_ITEMS, CULTURE_NOTES, GRAMMAR_SECTIONS, GRAMMAR_TOPICS, GRAMMAR_FOCUS_TOPICS, TENSE_USAGE, SPOKEN_SHORTCUTS, CONJ_LEVEL_GROUPS, CHIP_CARVING_VOCAB, IRREGULAR_VERBS, SEMI_IRREGULAR_ER_IR_VERBS, REGULAR_AR_VERBS, REGULAR_ER_IR_VERBS, MINIMAL_PAIRS, CONTRAST_TO_IPA, PRONUNCIATION_GUIDE, IPA_GUIDE, NUMBERS, NUM_WORDS with yearToPT, GENDERED_NOUNS, MEDIA_SECTIONS, SH_VOCAB, SH_VOCAB_EN, ONOMATOPOEIA, ONOMA_CATEGORIES, RP_SECTION_MAP and HELP_SECTIONS, plus the Portuguese guidance inside the AI prompts (buildSystemPrompt, including the colloquial register block, and buildConjugationPrompt). SH_QUOTES is excluded: it is deliberately Brazilian source text used only as internal AI context. Before each review, re-run grep `^const [A-Z_]+ =` and add any new dataset that holds Portuguese to this list.

## Known housekeeping items (do not act on these unless asked)

The app has not had a full audit pass. The recommendation is to run the AUDIT PROMPT skill and clear at least P1 and P2 findings before major new development.

As of v3.3.16 the repository holds only portugues_europeu.html, Man.jpg, Woman.jpg, README.md and START_PORTUGUES_CHATBOT_NEW.bat. The stale test-old.html and START_PORTUGUES_CHATBOT.bat named in the old instructions are not in it, so those items appear resolved.

## Session names

Start every session title with "CHATBOT - v", followed by the version and a short description.

## What not to do

Do not create a .jsx file alongside the HTML. Do not update the version in only one of the two locations. Do not widen the CSP connect-src without being explicitly asked. Do not commit or push unless asked. Do not pad explanations with bullet points; write dense prose. Do not use the word "delve".
