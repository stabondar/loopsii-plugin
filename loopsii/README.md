# Loopsii plugin for Claude

Projects, clients, tasks, time tracking and meeting notes from [Loopsii](https://loopsii.com), inside
Claude. The plugin adds the Loopsii MCP server (`https://app.loopsii.com/api/mcp`) and a skill that
teaches Claude how to use it well: search first, log time from your words, complete tasks, quote what
was decided in a meeting, and always link back to the record.

## Install

Add it from the Claude directory, or in Claude Code:

```
claude plugin install loopsii
```

On first use Claude opens the Loopsii login screen; check the account and press **Allow**.

## What it can do

- Search your whole workspace and open any project, client, task, document, meeting or recording.
- Read meeting notes and full transcripts with timestamps, and answer what was said or decided in a meeting.
- Look at what was on screen in a meeting or a screen recording, at the moments you ask about.
- Fix a word the transcription got wrong, or give a speaker their real name.
- Log hours, start and stop your timer, and correct recent entries.
- Create and update projects, clients, tasks and documents, and comment on tasks. It never deletes anything.

## Recording and consent

Meetings are recorded by the account owner with Loopsii for Mac on their own computer: no bot joins the
call, and when screen recording is on it captures the call window. The person recording must tell
everyone on the call and get any consent the law requires before recording, as section 7 of the
[Terms](https://loopsii.com/terms) and the [Privacy Policy](https://loopsii.com/privacy) say. While
recording, Loopsii for Mac offers a button that copies a heads-up message for the call chat.

This plugin only reads meetings and recordings that already exist in the account. It never starts a
recording, never joins a call and never captures a screen.

## Privacy Policy

The plugin sends tool requests to Loopsii's own API (`app.loopsii.com`) on your behalf and returns
the matching records; nothing goes to any other service. Loopsii does not receive your conversation
with Claude. The connection is standard OAuth: Loopsii stores the app identity, the permissions you
granted and hashed short-lived tokens, and you can disconnect at any time in Loopsii → Settings → API
→ Connected apps. Full policy: https://loopsii.com/privacy

## Support

hey@loopsii.com · setup guides at https://loopsii.com/connect
