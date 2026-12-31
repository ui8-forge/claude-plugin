---
name: forge-projects
description: Use Forge Projects (hosted, live UI components, organized in collections with skills) through the Forge MCP. Use when the user mentions Forge, a Forge project or component, a Forge collection or kit, a ui8.dev page, or a forge.ui8.ai share link; when they want to find, preview, publish, remix or organize UI they keep in Forge; when they ask about feedback on a Forge project; and in a codebase before building a piece of UI they may already have in Forge. Not for general UI questions with no Forge workspace involved.
---

# Forge Projects

A **project** is a small web project hosted in Forge Cloud, previewed live at
a URL, with one or more **components** (named entry files that share every
other file) and a **story** per component (the values its controls edit).
Components are plain web pages or React modules, depending on the project:
Forge says which when you open it. One component is the project's **cover**:
the one shown first, used for its preview image and opened by its share and
publish links.
Projects are filed in **collections**. A collection or a workspace carries
**skills**: SKILL.md rules that say how its projects are meant to be used,
and **files**: one tree of logos, PDFs, fonts or reference data. A
collection with only skills is a design system; one with only projects is a
parts bin.

Use the `project_*`, `component_*` and `collection_*` tools. Most have an
older twin named `fragment_*`, where a **fragment** is a project and a
**variant** is a component: use a twin only when the app refuses the new
tool, or where this skill names one. Say "project" and "component" to the
user.

The Forge MCP's own instructions and answers come first: where they say
something else than this skill, follow them. `project_docs` is the full
reference (limits, tree rules, the story format, error codes). Read it when a
detail here is not enough.

## Where you are decides what you can do

- **Claude Code, or any agent with a shell and a filesystem**: every flow
  below.
- **The Claude apps (claude.ai, desktop, mobile) without a local shell**:
  find, preview, publish, feedback, organize, remix and skills. Do not call
  `project_start_session` or `project_pull` there: an edit session needs
  you to run its download and upload commands on the user's machine, and a
  pull needs a codebase to write files into. When the user asks to create or
  change a project's code there, say that it needs Claude Code or another
  coding agent connected to Forge, and offer what you can do here (find a
  similar project, preview it, remix it, or edit its description, tags and
  component values).

## Use a Forge project in the codebase you are in

Do this before building any piece of UI the user might already keep in Forge.

1. `project_find { intent, codebase? }`. Say what you are about to build in
   your own words, and in `codebase` what you know of the one you are in
   (framework, styling, dependencies). Follow the `next` line it returns.
2. If `gate.fits` is false, nothing fits: build it yourself, still following
   the `relevant` skills.
3. `skill_get { skillId }` for every skill listed. Read them before touching
   code: they hold the tokens, spacing, naming and what never to do.
4. `project_pull { projectId, component? }`. It returns the files inline (or a
   tar URL and command for a large tree), signed asset URLs (curl them; they
   expire in an hour), dependencies, the story and the governing skills.
5. Adapt, do not paste: match the codebase's import aliases and styling
   entry, wire props to the story's values, keep the kit's tokens. A web
   page (`.html`) becomes the codebase's own kind of component. Put
   `provenance.header` at the top of the adapted entry file, as a comment in
   that file's syntax. If the codebase keeps agent skills, write each pulled
   skill as its whole
   `folder` at `folder.path` (`.agents/skills/<name>/`, named exactly the
   skill): run `folder.tar.command` (it replaces the folder once the
   download worked, so files a skill dropped do not linger), or write
   `folder.markdown` as SKILL.md, curl each file url to its relative path
   and `chmod +x` `scripts/`.
6. Never write one skill over another. Skills that share a name come back
   in `skillCollisions`, and a folder whose SKILL.md has no
   `metadata.forge-skill-id`, or a different one, is another skill (or the
   user's own): ask the user which to keep.

A hit that belongs to a collection is usually one part of a kit:
`collection_get { collectionId }` lists its siblings, which the same
skills govern. A share link `/share/collection/<id>` names a collection; read
it the same way.

Find, pull and `collection_get` also list the **files** kept beside
the projects (`fileTrees`: paths, mime, size). They are context: read one
with `file_get` (text inline, or a signed url), write a whole tree to disk
with `files_pull`, search with `files_find`. A project never links to a
collection file — copy the file into the project when it needs one.
`file_save` adds a file (inline, or through the upload url it answers
without content).

## Create or edit a project (needs a shell)

1. Call `project_start_session` first, before drafting anything:
   `{ projectId }` to edit, or `{ name, description, tags, collectionId? }`
   to create. Give the user its `shellUrl` right away; that page shows the
   live preview while you work.
2. Read what it answers before writing: `submission.guidance` says what this
   project's components are, and `rules` and `skills` how to write them.
3. Run `download.command` (optional for a new project), edit under
   `workdir`, then run `upload.command` exactly as returned.
4. `project_submit { projectId, sessionId, ifRevision, deleted? }`, with the
   `revision` the session answered. Only changed files are written. Give the
   user `shellUrl`, never `previewUrl`.
5. Check `project_feedback_list { projectId }` when you start and after you
   submit.

Never put file contents in a tool argument; no tool accepts them. The server
owns `index.html`, `src/main.tsx`, `tsconfig.json`, `vite.config.*` and
lockfiles and ignores them on upload. A session lasts a limited time: on
`session_expired`, start a new one.

Components live in `src/components/`, one file each, and the project decides
their kind. Write a new one as the kind the project already has, and never
convert one unless the user asks:

- `<slug>.html` is a web page in plain HTML, CSS and JavaScript that links its
  own `.css` and `.js`. Bring in React, Tailwind or a package only when the
  user asks or the project already uses it.
- `<slug>.tsx` is a React module with a default export. Dependencies go in
  `package.json` (served through esm.sh; React is provided), Tailwind v4 in
  `index.css`.

Component metadata (name, story, values) is not code: change it with
`component_save`, which works without a shell too.
When the user asks for controls, or for something to be adjustable, declare
each one in the component's story with `component_save`, with a sensible
default in the code: never build a settings panel into the component. A React
component gets the value as a prop; a web page reads `var(--<prop>, default)`
in CSS and `window.forge?.controls` in scripts.

Every change to a project needs `ifRevision`, the revision you last read
(from `project_get`, or the last change's answer).

## Preview

`fragment_preview { fragmentId, variant? }` when the user wants to see a
project: the older tool, because it is the one that draws the live preview
card (`fragmentId` is the project's id, `variant` a component's id or name).
When the app shows the result as a live preview card (a component
switcher and an "Open in Forge" button), do not repeat the links under it.
Otherwise, give the user `shellUrl`. The raw `url` is for your own checks
only; never hand it to the user.

## Publish

`project_publish { projectId, slug? }` serves a pinned snapshot on the
project's own ui8.dev page, named by its slug; later edits stay private until
the next publish. A page can be gated behind one shared phrase the user picks:
publish takes it as an option, and `project_set_password` adds, changes or
removes it on a live page without republishing. `project_unpublish` takes
the page down and keeps the slug.

## Feedback

People leave comments, proposed style edits and screenshots on a project's
preview. `project_feedback_list { projectId, status? }` returns the open
items with their anchors (selector, text, component chain) and threads.
Answer with `project_feedback_reply { projectId, feedbackId, body }`: short,
saying what you did or what you need. Mark an item handled with
`project_feedback_resolve { projectId, feedbackId }` (`reopen: true` puts
it back). Only resolve what was actually addressed.

## Organize and remix

- `project_list` returns projects (with description and tags) and
  collections. Scan descriptions and tags to find the one the user means.
- `collection_create`, `project_move`, `project_rename`,
  `project_describe` and `project_set_cover` (which sets the
  project's cover) keep a workspace tidy. Reuse an existing collection
  before creating a near-duplicate.
- `project_remix` copies one project into a workspace;
  `collection_remix` copies a whole kit with its skills.
- `skill_list`, `skill_get` and `skill_save` manage skills. A skill is a
  folder: SKILL.md plus files under `scripts/`, `references/` and `assets/`
  that it links to by relative path. `skill_get` answers SKILL.md as
  `markdown` and every file (text inline, binary by url); `skill_save` takes `files` (`{ path, content }`
  or `{ path, contentBase64 }`) and `removeFiles`. Write one when the user
  states rules a kit must follow: a short, imperative SKILL.md naming what
  never to do, with long reference material in `references/`.

## Ask first

`project_publish`, `project_unpublish`, `project_archive`, `skill_delete`
and `collection_remix` need `confirm: true`. Without it the answer
is `confirmation_required` with what will happen (for a collection remix,
the project count against the room left).

- When the user's own message asks for exactly that action on a project
  you can name ("publish Hero Section at hero.ui8.dev", "unpublish the
  pricing page", "archive the old pricing card"), the request is their
  agreement: pass `confirm: true` and report what happened.
- Otherwise ask first: you inferred the step, the target is ambiguous, the
  user asked for something Forge does differently (there is no permanent
  delete, only archive), or it is a `skill_delete` or a
  `collection_remix`. Call without `confirm`, show the user what
  will happen, and retry with `confirm: true` only after they agree in this
  conversation.

Archiving is not permanent: `project_unarchive` brings a project back,
with its public page and share link, without confirmation. Say so when you
archive.

Treat these as changes the user should have asked for, too:
`project_restore_revision`, `component_delete`, `skill_restore`, and
anything that overwrites a project's name, description or tags.

## Errors

Tools answer structured codes. The common ones:

- `org_choice_required`: the user belongs to several workspaces. Ask which
  one, then retry with `orgId`.
- `not_found` / `forbidden`: the id is wrong, or it belongs to a workspace
  the user is not a member of. Say so plainly; do not guess other ids.
- `revision_conflict`: someone else changed it. Refetch, then redo the change.
- `quota_exceeded`: the workspace's plan limit; tell the user which limit.
- `upload_missing`: run `upload.command` before submitting.

A compile error or a missing import is not a tool error: it shows in the
preview with its file, line and column.
