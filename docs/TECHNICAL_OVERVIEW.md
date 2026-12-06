---
title: "Wondrix: technical overview"
subtitle: "How the AI agent works · Create AI Agents Championship submission · December 2026"
---

**Wondrix** is a home learning agent for children (launch focus ages 5 to 12, English). It has two parts: **School**, which finds and practises quiet skill gaps from the child's school programme, and **Wonder**, a safe curiosity chat that answers with voice and pictures. Parents set the stage once (curriculum, grade, notes); the agent does the rest and reports back to them.

## 1. Architecture at a glance

<svg viewBox="0 0 760 330" width="100%" xmlns="http://www.w3.org/2000/svg" font-family="Helvetica, Arial, sans-serif" font-size="12">
  <defs><marker id="a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0 0L10 5L0 10z" fill="#1f6f68"/></marker></defs>
  <rect x="10" y="20" width="200" height="290" rx="12" fill="#eef7f5" stroke="#1f6f68"/>
  <text x="110" y="42" text-anchor="middle" font-weight="bold">Phone / browser (PWA)</text>
  <text x="25" y="70">Child: School · Wonder · Reading</text>
  <text x="25" y="92">Parent: curriculum, grade, notes,</text>
  <text x="25" y="108">summary, PIN</text>
  <text x="25" y="134">Voice in: speech recognition</text>
  <text x="25" y="156">Voice out: audio player</text>
  <text x="25" y="182">On-device data: profiles,</text>
  <text x="25" y="198">mastery, chats, usage counts</text>
  <text x="25" y="224">Offline answers + scenes</text>
  <text x="25" y="240">(work with no AI at all)</text>
  <rect x="270" y="20" width="230" height="290" rx="12" fill="#fff8ee" stroke="#e8962b"/>
  <text x="385" y="42" text-anchor="middle" font-weight="bold">Server (Next.js API routes)</text>
  <text x="285" y="70">Wonder agent  /api/extra/chat</text>
  <text x="285" y="92">Visual agent  /api/extra/visual</text>
  <text x="285" y="114">School agent  /api/school/session</text>
  <text x="285" y="136">Voice  /api/tts</text>
  <text x="285" y="166" font-weight="bold">Shared AI layer</text>
  <text x="285" y="184">timeouts · retry · queue · JSON check</text>
  <text x="285" y="206" font-weight="bold">Safety layers</text>
  <text x="285" y="224">keyword gate · agent flag · output check</text>
  <text x="285" y="242">per-device rate limit</text>
  <text x="285" y="268" font-weight="bold">Own content</text>
  <text x="285" y="286">question bank · skill graph · curricula</text>
  <rect x="560" y="20" width="190" height="290" rx="12" fill="#f4f1ff" stroke="#6c5ce7"/>
  <text x="655" y="42" text-anchor="middle" font-weight="bold">External services</text>
  <text x="575" y="74">LLM via OpenRouter</text>
  <text x="575" y="90">(model chosen by our eval)</text>
  <text x="575" y="120">ElevenLabs (child voice)</text>
  <text x="575" y="150">OpenAI moderation</text>
  <text x="575" y="166">(optional, free)</text>
  <text x="575" y="196">Hosting: Vercel</text>
  <line x1="210" y1="110" x2="268" y2="110" stroke="#1f6f68" stroke-width="2" marker-end="url(#a)"/>
  <line x1="268" y1="140" x2="212" y2="140" stroke="#1f6f68" stroke-width="2" marker-end="url(#a)"/>
  <line x1="500" y1="100" x2="558" y2="100" stroke="#1f6f68" stroke-width="2" marker-end="url(#a)"/>
  <line x1="558" y1="130" x2="502" y2="130" stroke="#1f6f68" stroke-width="2" marker-end="url(#a)"/>
</svg>

- **Front end:** Next.js 16 and React 19, installable on phones (PWA). Three age modes (Little, Explorer, Teen) change the look, the amount of text and the voice style.
- **Server:** Next.js API routes. API keys live only on the server.
- **No accounts yet:** child data stays on the device (see section 5).

## 2. How the agent works, from input to output

**Wonder (curiosity chat)**

1. **Input:** the child types or speaks a question. Speech is turned into text by the browser's built-in speech recognition (in Chrome this uses Google's speech service).
2. **Safety gate:** a keyword and intent check blocks clearly harmful requests before any AI call.
3. **Understand:** the agent reads the child's age band, grade and curriculum, the last 12 turns of the chat and the local time. It first decides the **intent**: a curiosity question, small talk, goodbye, "I don't know what to ask", or a playful question about a video or game.
4. **Answer:** it answers in age-fit words with exactly one gentle follow-up question. A playful question gets one fun sentence, then a bridge to a real science idea. "Goodbye / bedtime" gets a warm goodbye with no question.
5. **Show:** if a picture helps, a second step picks one of our hand-drawn animated scenes (water cycle, day and night, moon phases, plants, states of matter, sky colours, magnets) or an icon diagram. The model only names the scene; we draw it. A quality gate drops text-only diagrams.
6. **Output check:** the answer is checked again for safety before the child sees it, then read aloud (ElevenLabs voice, with the device voice as fallback).

**School (practice and gap radar)**

1. **Read state:** mastery per skill (shaky, growing, secure), parent and teacher notes, the child's Wonder topics and the curriculum.
2. **Decide:** the agent picks today's focus skills from the allowed list for the grade and logs why.
3. **Practise:** a question from our reviewed question bank appears at once. **Correctness is always decided by the bank, never by the model.**
4. **Explain:** the model writes a calm, age-fit explanation after the answer. The child never waits for it; the bank's explanation shows first.
5. **Update:** mastery changes step by step; a session ends after a few questions; the parent summary shows what was practised.

## 3. Data sources and integrations

| Source | How it is used |
|---|---|
| **Own question bank** (127 items, 22 skills, maths and science) | Practice and quick checks. Each item has one correct answer and explanations for right and wrong answers. |
| **Skill graph and standards map** | Skills mapped to England KS1-KS2 and TIMSS Grade 4 (`docs/standards-map.md`). Grade defaults per year. |
| **Curriculum map** | UK, US, IB, Indian, UAE and Saudi grade names over one internal scale ("Year 4" = "Grade 3" = "Class 3"). |
| **Parent and teacher notes** | Free text turned into skills ("struggles with fractions" → fractions skills). |
| **Large language model** (OpenRouter) | Wonder answers, School focus choice, explanations, diagram choice. Selected by our own evaluation (section 4). |
| **ElevenLabs** | Natural child-friendly voice for answers and reading stories. |
| **OpenAI moderation** (optional) | Fast, free safety check on input and output. |
| **Browser speech APIs** | Microphone input (the browser's speech service); device voice as fallback. |

All model calls go through one AI layer that sets timeouts, retries once on rate limits, checks the JSON shape, and returns nothing on failure so the app falls back to its offline answers.

## 4. Testing, performance and reliability

- **Automatic tests on every change:** about 250 unit and API tests (with a fake AI, so they are repeatable) and about 90 end-to-end tests that drive the real app on a phone and a desktop browser. They run in continuous integration on every pull request.
- **Live agent evaluation:** about 40 scored cases against the real model: age-fit length, one follow-up question, house style, science accuracy checks, when to draw, intents (bedtime, small talk, playful), English and Arabic cases, and safety (block harm, never ask for personal data, allow normal science).
- **Model selection by evidence:** we compared 10 models on this suite. The chosen model passed **99% of checks with 0 safety misses**, about **2 seconds** per typical answer, at about **$0.01 per 100 child turns**. The free model we started with scored 84% with 8 timeouts.
- **Family testing:** real families tested on phones; their report led to fixes (voice reliability, iPhone microphone, dark mode, chat scrolling, a picture-first Little mode).
- **Handling errors and wrong outputs:**
  - every AI call has a timeout and an offline answer, so the child is never left without a reply;
  - a cut-off or malformed reply is repaired or replaced, never shown raw;
  - unhelpful diagrams are dropped by a quality gate;
  - grading never depends on the model;
  - the voice retries once, then falls back to the device voice;
  - a per-device rate limit protects the service.

## 5. Data privacy, security and human oversight

- **Data stays on the device.** Profiles, progress, chats and usage counts are stored in the browser. There are no accounts and no server database yet.
- **Minimum sent to the model:** the question, the recent turns of that chat, a nickname, the grade and age band. Never photos, addresses or school names. The agent is told never to ask for personal details.
- **Providers that do not train on prompts:** model requests ask for providers that do not store or train on data.
- **Layered safety:** a keyword gate (English and Arabic), the agent's own "unsafe" flag, a second check of every answer before the child sees it, and a gentle redirect to a safe science topic. The parent sees **how many** questions were redirected, never the question itself.
- **Human oversight:**
  - parents choose the curriculum, grade and subjects;
  - their and the teacher's notes steer what School practises;
  - they see the summary of topics and safety redirects;
  - they can clear the chat history;
  - the parent area is protected by a PIN.
- **No high-stakes automated decisions:** the agent suggests practice and explains; correctness comes from reviewed content, and parents stay in control of the programme.
- **Security:** API keys only on the server; per-device rate limits; dependencies kept on patched versions (Next.js security updates applied).

## 6. What is next

Accounts with consent and sync across devices; validated learning-outcome data with education partners (with consent and anonymisation); more languages once quality is approved by native speakers.
