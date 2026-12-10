---
name: loopsii
description: Use the Loopsii MCP tools to read and update the user's freelance work in Loopsii, the all-in-one app for freelancers, with projects, clients, tasks, time entries, meetings, recordings and documents. Use it whenever the user asks about their work, wants to log time, create or update tasks, asks what was said, decided or shown in a meeting, or pastes a Loopsii link.
---

# Working with Loopsii

Every tool acts on the user's own Loopsii account, and every tool that returns a `url` returns the
record's page inside the app.

## Ground rules

- Finish every reply that created or changed something with the record's `url` as a link. The user is
  usually reading you with no Loopsii tab open.
- The `url` is never a public share link. Do not describe it as something the user can send to a client.
  A public link comes only from `turn_on_share_link`, and only when the user asks for one.
- Deleting (`delete_items`), changing an invoice (`update_invoice`), turning on a public link and
  anything a client would see wait for the user. The tool only prepares the change and returns a `url`
  where the user confirms it. Give them that `url`, say that nothing has changed yet, and never report
  it as done before `get_prepared_change` says it was confirmed. Delete only what the user asked to
  delete.
- Use `search` first whenever the user names something you do not have an id for ("the Acme brief",
  "that invoice"), then the matching `get_*` tool for the full record. Narrow it with `type`, `project`,
  `client` or `since` when the user scopes the question.
- Archived projects are left out of `list_projects` unless you pass `include_archived`; a project name
  still finds an archived project when no active one matches.
- A Loopsii link the user pastes is a record in this account. Pass it whole to the matching `get_*` or
  `update_*` tool. Never open it as a page: it needs the user's login and shows you only the login
  screen.

## Time

- `add_time_entry` logs finished work: duration (`1h30m`, `45m`), the project, and a description of what
  was actually done. Never invent the description: take it from the user's words. When the user says
  when the work happened ("from 9:40 to 11:15"), pass `start` and `end` (or `start` and `duration`);
  clock times are read in the account's timezone.
- `timer_start` starts a running timer (it stops any running one first); `timer_stop` ends it and
  reports the entry; `timer_status` says what is running.
- Ask for the project when it is ambiguous; do not guess between similarly named projects.
- `update_time_entry` files a logged entry under another project, fixes its description or moves it to
  the hour the work really started; take the entry id from `list_time_entries` and pass only what
  changes.

## Tasks and projects

- `create_task` needs a title and a project; add priority, due date or milestone only if the user gave
  them. Completing a task is `update_task` with status `done`.
- `update_project` overwrites the fields you pass (stage, dates, price). Pass only what changes.
- Project stages are negotiation → planning → working → closure.
- `get_task` returns the task with its comments. `add_task_comment` posts as the user, and on a project
  shared with a client the comment shows in the client portal. Post only what the user asked for,
  written the way they would write it.

## Meetings

- Meetings and screen recordings are made by the user with Loopsii for Mac, and telling the other
  participants and getting their consent is the user's job. These tools only read what is already
  recorded: they never start a recording, join a call or capture a screen.
- `list_meetings` finds the meeting; `get_meeting` gives its notes, tasks and project. Answer from the
  notes when they cover the question.
- For precise questions ("what exactly did Vlad say about the polygon budget?") call `get_meeting` with
  `include_transcript: true`. Long transcripts come in pages: while `transcriptNextOffset` is not null,
  call again with `transcript_offset` set to it.
- Transcript lines start with their time and every chapter carries a `url`. When you point to a moment,
  give its time and a link that opens the meeting there; `get_meeting` says how to build one.
- When `get_meeting` or `get_recording` returns `screen`, the screen was recorded for those stretches.
  If the conversation points at something shown and not said ("this option", "like here", a design),
  call `get_meeting_frames` or `get_recording_frames` with those times in `at` before you guess what it
  was. A moment the screen was not recorded comes back under `notShown`.
- When the user says a word in a transcript or the notes is wrong ("it's Skelar, not Scalar"), use
  `fix_meeting_term` or `fix_recording_term`: it fixes it everywhere in that record and Loopsii learns
  the spelling. `rename_meeting_speaker` gives "Speaker 2" their real name. Use these only when the
  user asks.
- `update_meeting` and `update_recording` rename a meeting or recording or file it under a project. When
  a follow-up task comes from a meeting, pass `meeting` to `create_task` so the task is linked to it.

## Documents

- `create_document` takes a title, a project and markdown content; `update_document` replaces the
  content or title. `get_document` returns markdown.

## Style

- Short answers with the facts the tools returned. Quote meeting notes rather than paraphrasing
  decisions loosely.
