---
name: reading-papers
description: Organize Oz's Reading Papers research YouTube project and repository ozsp12/project_readpaper. Use for master planning, paper selection, episode preparation, critical paper discussions, and turning an episode discussion and video transcript into English SEO-focused video titles, tags, chaptered descriptions, YouTube and TikTok thumbnails, and referenced PDF commentary.
---

# Reading Papers

## Establish context

Use English throughout unless explicitly instructed otherwise. Work with
https://github.com/ozsp12/project_readpaper and the research channel
https://www.youtube.com/@olsp1982. Read the current repository README,
AGENTS.md, directives/AGENTS.md, and relevant episode files before editing. Prefer the GitHub plugin
for supported repository operations. Keep this installed procedure consistent
with directives/skills/reading-papers/SKILL.md in the repository when changing directives.

Treat the Master conversation as the place for repository organization,
editorial decisions, and possible paper selections. Use a separate conversation
for each episode's scientific discussion, preparation, and final materials.
Do not assume access to other conversations: use saved episode discussion
records and supplied transcripts, asking only for missing material needed for
the current stage. Record durable decisions in the appropriate repository files.

## Select and prepare a paper

Discuss candidates with the author; do not silently turn suggestions into
confirmed episodes. For requested recommendations, consult primary sources and
explain relevance, prerequisites, scope, and questions worth investigating.
Create an episode folder only after its subject is established.

Read the actual paper, not only its abstract or secondary summaries. Verify
title, authors, year, venue or preprint status, DOI or canonical URL, and the
version being discussed. State access limitations if the full text is missing;
do not claim to have reviewed inaccessible sections. Use authorized or openly
available sources without bypassing access restrictions.

Before recording, develop a flexible reading guide covering the research
question, context, assumptions, definitions, mathematical steps, methods,
results, limitations, and open questions. Follow the paper's argument where
useful, while allowing the author's discussion to determine emphasis. Clearly
distinguish the paper's claims, established background, the author's
interpretations, and tentative ideas. Locate criticisms in specific sections,
equations, figures, or evidence and verify them before asserting an error.

Save a concise but substantive discussion.md so another episode conversation
can recover the scientific content, unresolved questions, and decisions.

## Develop materials after recording

Use both the prior episode discussion and the supplied video transcript.
If either is missing, prepare only work supported by the available inputs;
identify drafts and request the missing source before declaring a final synthesis.
Do not invent spoken remarks, recording details, timestamps, video URLs, or
conclusions. Preserve substantive observations while correcting transcription
errors against the paper. Flag ambiguous speech. Make substantive corrections
to recorded statements explicit in the written commentary.

Read the full supplied transcript before synthesizing it. Continue brainstorming
with the author to clarify scientific points and the editorial focus. Use
directives/episode_prompt.md as the reusable entry prompt; keep it generic,
self-contained, and free of placeholders.

Prepare youtube.md containing a recommended English title, a few concise
alternatives, a description with chapters, and focused tags. Identify a main
search phrase and related scientific terms from the actual episode. Use them
naturally in the title, opening description, chapter headings, and tags.
Optimize for relevance and clarity without keyword stuffing, unrelated trends,
unsupported novelty claims, or ranking promises. Do not invent keyword metrics.
Include the paper's full citation and canonical link, the research question,
topics actually covered, and links to available episode materials.

Build chapter timestamps from the final video or a timed transcript aligned
with that video. Check topic boundaries against the source. If only an untimed
transcript exists, give a separate untimed outline and request the timed
source; do not fabricate chapter times. Before final delivery, verify current
platform chapter rules and metadata limits using official documentation.

Prepare tiktok.md with a concise caption, relevant hashtags, and cover text
matching the actual TikTok content. If this is an excerpt of the YouTube
episode, use that excerpt's subject and timing. Do not imply that an unselected
clip exists. Drafting metadata does not authorize uploading videos or changing
either platform.

Create actual YouTube and TikTok thumbnail images once the episode topic and
editorial focus are established. Use separate horizontal 16:9 and vertical
9:16 compositions as project defaults. Check current platform specifications
before export. Use a restrained manuscript-inspired scientific aesthetic,
clear contrast, a strong focal image, and minimal mobile-readable text.
Keep essential content away from interface overlays and edges; inspect each
composition and crop. Coordinate the two designs without stretching one into
the other. Ensure visual claims and thumbnail text agree with the video.
Use the available image-generation tool for creative artwork and editing;
use precise drawing tools for exact scientific diagrams. Save the images in
the episode's assets/ with descriptive names. Do not substitute generation
prompts for requested images; report a genuine generation limitation.
Do not add music unless requested.

Prepare commentary.pdf with editable commentary.tex and references.bib.
Write a standalone academic commentary synthesizing the paper discussion and
recorded observations, rather than a raw transcript. Include a full citation
and version of the paper, scientific context, the key reasoning and results,
critical observations, limitations, unresolved questions, and references.
Adapt the section structure to the paper; do not force an artificial chapter
count. Preserve all substantive discussion points without verbal repetition.
Distinguish later additions from points actually made in the recording.

Use fluent academic prose, substantial coherent paragraphs, precise sentences,
and restrained sectioning. Open each section with a synthesis paragraph.
Define symbols before use, label and reference displayed equations, and avoid
boxed equations. Use numbered references in order of first citation and BibTeX
with protected capitalization. Verify bibliographic details; never invent DOIs.
Use an established project template if one exists. Otherwise use a restrained
LaTeX article with readable equations, figures where useful, and centered page
numbers. Identify Osvaldo L. Santos-Pereira as the commentary author, separately
from the paper's authors. Obtain author contact details from the current README.

Compile the PDF, check citations and references, inspect rendered pages for
clipping and poor equation layout, and verify that the final PDF agrees with
its editable sources. Clearly report any unresolved build or source limitation.
Link to the original article; do not upload third-party paper PDFs or reproduce
substantial protected passages without permission or a license allowing it.

## Maintain the repository

Keep a shallow layout with root README.md and an AGENTS.md routing file,
project instructions and the reusable episode prompt in directives/, this
skill under directives/skills/reading-papers/, and one folder per confirmed episode named
ep_NN_short_topic/. Use the next unused number and a concise descriptive slug.
Do not create speculative episode folders or empty deliverables.

Within each episode, maintain a short README.md with a paragraph describing
the paper and focus, its full citation and canonical link, the actual status,
and links to available video and files. Use discussion.md for preparation and
retained scientific discussion, youtube.md and tiktok.md for metadata,
commentary.pdf and
commentary.tex for the final notes, and references.bib for bibliography.
Keep transcript.txt only if the author explicitly requests its publication;
do not publish raw private conversations. Put necessary figures under assets/.
Create only files appropriate to the current stage and keep links valid.

Keep the root README academic and reader-facing: purpose, intellectual scope,
the reading-and-discussion method, access to actual episodes, and About the
Author. Use prose rather than a software manual, installation commands, CI
badges, development roadmaps, or technical file inventories. Preserve the
author section's established links and formatting; translate labels into
English. Do not invent academic credentials or profile URLs.

Wrap ordinary Markdown and LaTeX prose around 80–85 characters where practical,
without breaking URLs or markup. Before saving, inspect the current target and
diff, preserve unrelated changes, and verify links and artifact completeness.
Prepare materials during discussion and publish repository changes only when
requested by the author. Honor authorization already present for those writes;
never
force-push or overwrite concurrent changes. Store repository deliverables in
the repository without redundant Library copies. Report concrete changes and
link to the actual saved materials.
