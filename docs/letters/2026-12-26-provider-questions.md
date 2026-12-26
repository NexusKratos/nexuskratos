# Letters to AI providers — drafts (2026-12-26)

Status: **drafts, not sent.** Only the project owner sends them. Replace every `[bracketed]` field first.

They ask whether volunteers may use their own provider accounts for open-source community work. The background is in the [research report](../reports/2026-12-23-planning-and-builder-app-architecture.md). Every quotation was checked against its source page on 2026-12-26.

## Where to send each letter

| Provider | Channel | Basis |
| --- | --- | --- |
| Anthropic | [Contact sales form](https://www.anthropic.com/contact-sales) | Its Claude Code legal page names this channel for questions about permitted authentication |
| OpenAI | [Contact sales form](https://openai.com/contact-sales/), or [Help Center](https://help.openai.com/en/) | Our choice; the pages we read name no channel for this question |
| Google | [Google Cloud contact page](https://cloud.google.com/contact) | Our choice; the pages we read name no channel for this question |
| GitHub | [GitHub Support](https://support.github.com/contact) | Its Terms of Service name the Support portal for questions about the terms |

Ask for the answer in writing. Record the date, the sender's role and the exact wording of each reply. A reply from a support agent may not bind the company, so ask whether it can be relied on.

## 1. Anthropic

**Subject:** May volunteers use their own Claude API keys for open-source community tasks?

Hello,

I maintain NexusKratos (https://github.com/NexusKratos/nexuskratos), an open-source project at the design stage. Nothing has launched. Before we build, I would like to confirm in writing what your terms allow.

**What we plan.** Open-source communities publish small coding tasks. A volunteer installs our program on their own computer, chooses which projects to help, and an AI coding tool does the task there in an isolated virtual machine. The result goes to the project for review. The volunteer uses their own Anthropic API key and Anthropic bills them directly. The key stays on their computer: a small local program holds it and passes on only the requests that task needs. NexusKratos never receives the key and does not resell usage.

**API keys**

1. May a volunteer use their own API key for a task that a community proposed and the volunteer accepted?
2. Is the answer the same if the volunteer approves a project once, and our program then picks tasks from it automatically within limits they set?
3. Your Claude Code legal page says customers may not "pay for, resell, or intermediate Claude usage on their end users' behalf". Does the local program described above count as intermediating?
4. May a volunteer use the monthly API credits included with Max, Ultra and Team plans for this work?

**Claude Code**

5. The same page says customers may not "remove, disable, or restrict any authentication method built into" Claude Code. If volunteers install Claude Code themselves and our program starts it, may we support API keys only?
6. May a volunteer sign in to unmodified Claude Code with their own Claude subscription and use it for these tasks? If so, does that count as "ordinary, individual usage", and does the answer change when tasks are picked automatically?

**Funding**

7. May a project or sponsor pay for this work with its own API key, on its own computers, to build its own open-source software?

If any answer is "yes, with conditions", please tell me the conditions. Please also tell me whether we may rely on your reply and quote it in our public documentation.

Thank you,
[Your name]
[Your role], NexusKratos
[Reply address]

## 2. OpenAI

**Subject:** May volunteers use their own OpenAI API keys for open-source community tasks?

Hello,

I maintain NexusKratos (https://github.com/NexusKratos/nexuskratos), an open-source project at the design stage. Nothing has launched. Before we build, I would like to confirm in writing what your terms allow.

**What we plan.** Open-source communities publish small coding tasks. A volunteer installs our program on their own computer, chooses which projects to help, and an AI coding tool such as Codex does the task there in an isolated virtual machine. The result goes to the project for review. The volunteer uses their own OpenAI API key and OpenAI bills them directly. The key stays on their computer: a small local program holds it and passes on only the requests that task needs. NexusKratos never receives the key and does not resell usage.

**API keys**

1. May a volunteer use their own API key for a task that a community proposed and the volunteer accepted?
2. Is the answer the same if the volunteer approves a project once, and our program then picks tasks from it automatically within limits they set?
3. Your Services Agreement bars customers from acting to "buy, sell, or transfer API keys from, to, or with a third party". Can you confirm that a key held only by a program on the volunteer's own computer is not a transfer?
4. May a project or sponsor pay for this work with its own API key, on its own computers, to build its own open-source software?

**ChatGPT plans**

5. Your Sign in with ChatGPT terms say "Another user's activity must not trigger requests to the authenticated user's account" and bar "Using one user's subscription to fulfill another user's requests". Does a community task fall under these rules even when the volunteer reviews and accepts each task?
6. Your Codex guide says of account login in automation: "Do not use this workflow for public or open-source repositories." Does that also cover a volunteer running Codex on their own computer, signed in to their own ChatGPT plan, for a public repository?

Unless you tell us otherwise, we will support API keys only and leave ChatGPT plan sign-in switched off.

If any answer is "yes, with conditions", please tell me the conditions. Please also tell me whether we may rely on your reply and quote it in our public documentation.

Thank you,
[Your name]
[Your role], NexusKratos
[Reply address]

## 3. Google

**Subject:** May volunteers use their own Gemini API keys for open-source community tasks?

Hello,

I maintain NexusKratos (https://github.com/NexusKratos/nexuskratos), an open-source project at the design stage. Nothing has launched. Before we build, I would like to confirm in writing what your terms allow.

**What we plan.** Open-source communities publish small coding tasks. A volunteer installs our program on their own computer, chooses which projects to help, and an AI coding tool does the task there in an isolated virtual machine. The result goes to the project for review. The volunteer uses their own paid Gemini API key and Google bills them directly. The key stays on their computer: a small local program holds it and passes on only the requests that task needs. NexusKratos never receives the key and does not resell usage.

**Gemini API**

1. May a volunteer use their own paid Gemini API key for a task that a community proposed and the volunteer accepted?
2. Is the answer the same if the volunteer approves a project once, and our program then picks tasks from it automatically within limits they set?
3. Your Gemini API terms say the API is "for professional or business purposes, not for consumer use". Does unpaid volunteer work on open-source software meet that condition?
4. May a project or sponsor pay for this work with its own API key, on its own computers, to build its own open-source software?

**Antigravity and Google AI plans**

5. Your Antigravity terms permit "using the Antigravity CLI in headless mode" and calling the unmodified program from another tool, but bar "sharing, pooling, or reselling individual entitlements across multiple users". May a volunteer's own Antigravity account, running unmodified on their own computer, do community tasks they accepted?
6. Your pilot for using a Google AI Ultra plan in other coding tools covers only listed apps. We read that as excluding NexusKratos. Is that correct, and is there a way to apply?

If any answer is "yes, with conditions", please tell me the conditions. Please also tell me whether we may rely on your reply and quote it in our public documentation.

Thank you,
[Your name]
[Your role], NexusKratos
[Reply address]

## 4. GitHub

**Subject:** Terms of Service question: may volunteers use their own Copilot plan for open-source community tasks?

Hello,

I maintain NexusKratos (https://github.com/NexusKratos/nexuskratos), an open-source project at the design stage. Nothing has launched. Before we build, I would like to confirm in writing what your terms allow.

**What we plan.** Open-source communities publish small coding tasks. A volunteer installs our program on their own computer, chooses which projects to help, and an AI coding tool does the task there in an isolated virtual machine. The result goes to the project for review. One tool we are considering is the unmodified Copilot CLI, signed in to the volunteer's own account. NexusKratos would never receive the volunteer's credentials and does not resell usage.

1. May a volunteer use their own individual Copilot plan, through Copilot CLI, for a task that a community proposed and the volunteer accepted?
2. Is the answer the same if the volunteer approves a project once, and our program then picks tasks from it automatically within limits they set?
3. Your terms say "a single login may not be shared by multiple people". Can you confirm that a volunteer using only their own login, on their own computer, for a community's task is not sharing it?
4. Do the answers differ for Copilot Business or Copilot Enterprise seats?
5. Our system would open pull requests through a GitHub App that each project installs, on behalf of volunteers who may not have GitHub accounts. Does that raise any concern under your terms?

Unless you tell us otherwise, we will leave Copilot support switched off.

If any answer is "yes, with conditions", please tell me the conditions. Please also tell me whether we may rely on your reply and quote it in our public documentation.

Thank you,
[Your name]
[Your role], NexusKratos
[Reply address]

## Sources quoted

- Anthropic: [Claude Code legal and compliance](https://code.claude.com/docs/en/legal-and-compliance); [monthly API credits](https://support.claude.com/en/articles/17154008-monthly-api-credits-for-max-ultra-and-team-plans). The credits' separate Supplemental Credit Terms were not read.
- OpenAI: [Services Agreement](https://openai.com/policies/services-agreement/); [Sign in with ChatGPT terms](https://openai.com/policies/sign-in-with-chatgpt-terms/); [Codex CI/CD authentication](https://learn.chatgpt.com/docs/auth/ci-cd-auth).
- Google: [Gemini API terms](https://ai.google.dev/gemini-api/terms); [Antigravity terms](https://antigravity.google/terms); [Google AI plan pilot](https://aistudio.google.com/docs/google-ai-plan-in-other-apps).
- GitHub: [Terms of Service](https://docs.github.com/en/site-policy/github-terms/github-terms-of-service). The Copilot Business and Enterprise terms were not read.
