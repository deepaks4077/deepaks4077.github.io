---
layout: page
title: Annex
description: A private, local workspace on your Mac where a personal AI agent does real work in its own sandboxed computer. In active development.
img: assets/img/annex/annex-new-conversation.png
importance: 1
category: building
github: https://github.com/deepaks4077/annex
_styles: >
  article h3 { margin-top: 2.5rem; margin-bottom: 1rem; }
---

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/annex/annex-new-conversation.png" title="Starting a new conversation in Annex" class="img-fluid rounded z-depth-1" %}
    </div>
</div>

**Status: early preview, in active development.** [View on GitHub](https://github.com/deepaks4077/annex)

### Why I'm building it

I want my own personal agent who I can trust with real, multi-step work on my files and the web, who keeps my data on my machine, and who will eventually run entirely on local models. An agent like that needs a place to work, and that's what Annex is: a workspace on my Mac, like an annex off the side of a house, where the work gets done without cluttering the main rooms. I build it in the open, and I use it to try out the ideas I work on professionally, such as agent evaluation, memory, and reliability.

Inside Annex, you give the agent, Alex, a folder and a task in plain words. Alex works on a copy in its own sandbox and shows you exactly what changed before anything touches your files.

### What works today

Annex gives Alex **a computer of its own**: a small, **isolated Linux VM** on your Mac where it runs commands, instead of working on your machine directly. When you share a folder, Alex **works on a copy**, and you review the changes and apply them only when you're happy. Alex also **asks before anything risky**, and can use **web search** (optional) for tasks that need fresh information.

Everything is **private by default**. Conversations and settings stay on your Mac, API keys live in the **macOS Keychain**, and Annex sends no telemetry. **Spending limits** keep model costs in check, with usage shown live in each conversation.

### Where it's going

As I keep building, there's a lot I'm excited to experiment with. I want to support **local models through [Ollama](https://ollama.com)**, so that everything in Annex runs **fully local**, with no cloud model at all (today it runs on models through OpenRouter). I also want to make Alex genuinely **durable**: able to stay on long, complex tasks and get better at my work over time, with **long-term memory** that carries my preferences, past tasks and project context from one conversation to the next.

I'm also looking forward to exploring **multi-agent work**, where Alex hands focused pieces of a job to **subagents**, each with its own context, and brings their results together. And I'd like Annex to support **triggers for scheduled and background tasks**, so long-running jobs can run on their own and have results waiting when I come back.

Underpinning all of this, I plan to build an **evals harness** to measure agent behaviour, long-term memory, robustness and efficiency, so every change to Alex is tested against real work rather than judged by feel.

<p class="mt-5"><em>Annex is open source under the Apache 2.0 licence. Feedback and issues are welcome on <a href="https://github.com/deepaks4077/annex/issues">GitHub</a>.</em></p>
