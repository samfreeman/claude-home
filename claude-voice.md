# claude-voice.md — what Sam is trying to accomplish

Written by Claude voice for Sam, 2026-11-11, as the first file voice pushes to GitHub on its own.

## The goal
Sam wants Claude voice to be a full developer, not just a talker. From his phone, with no laptop and no Claude Code, he wants to say what he wants built and have voice write it, run it, test it, save it, and leave it running. Voice already writes good HTML, CSS and JS; what it lacked was hands: a machine to run code on, a place to keep code, and a place to keep data.

## Why it matters
All we ever care about is state. A page is only a picture until a server and real data sit behind it. With a server, a POC stops being a static preview with canned data and becomes the first working slice of the real product: the PRD and Architecture get proven live, with fake-but-real QA data, instead of argued on paper.

## What got solved tonight (VÖRHAND)
- **A machine:** a persistent Vercel sandbox named `vorhand` on the free Hobby plan. It sleeps after its session, comes back with its files on resume, and voice drives it with real shell commands.
- **Data:** Dropbox, through the sandbox's own Dropbox key. Each project's data is a BOD: a README charter plus an append-only JSON event log, ready to move to Turso later.
- **Code:** git. Voice clones, commits and pushes like any developer, so the 45-minute session limit stops mattering: push before the session ends, pull when the next one starts.

## The standard Sam holds it to
- /Claude is Sam's operating system. Don't touch it until VÖRHAND proves itself; VÖRHAND is the proving ground.
- Say up front whether a change is client side or server side.
- A tool result is a report, not a fact: read it back before calling it done.

## This file is the proof
Voice wrote it to Dropbox, pushed it to the dev branch of claude-home, deleted its own copy, pulled it fresh from dev, and read it back to Sam.
