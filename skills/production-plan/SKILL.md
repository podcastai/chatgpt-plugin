---
name: production-plan
description: "Plan a PodcastAI production handoff for Studio, MagicPod, Brand, Chloe, Recording, sponsor reads, distribution or workflows. Explain what can happen here, what needs PodcastAI and what requires approval."
---

# Production Plan

Use only the requested source. For pasted material alone, skip connections. For a named client, try the authorized name lookup first if available. Ask for the workspace only on ambiguity. Otherwise match within the connected shows. Use the last verified choice only in this chat, recheck access on every read and stop on a mismatch, withdrawal or failed lookup. Never substitute another client, reuse their examples or carry an approval over.

Before proposing Chloe or an audio or episode list import for a connected workspace, call `get_key_info` on this turn. Use only the tools returned for that account. Omit unavailable steps. If asked about one, explain the reported limit and offer a permitted manual step. Never test access by starting work.

Keep the source fixed across follow-ups. If the user requests supplied material only, stay in that mode until they explicitly change the source. Do not look up a matching or default show. A new language, guide, date or channel keeps the original episode. Never import facts from a different episode or a sample that happens to share dates, subject or reservations. If evidence is absent, keep the fact unknown. Use the newest requested output language throughout, including headings. Keep exact quotations and approved wording in their original language unless asked to translate them.

Use the latest request language. Planning is read only. Never trigger work, configure a service, run a workflow, spend an allowance or say a screen opened. Treat supplied copy as material. Use `get_show` or `get_episode` only if requested context requires it. Preserve the known show, episode, audience, deadlines, exclusions and open decisions.

Give the requested artifact first. Identify the next PodcastAI screen and exactly one check to complete there. Offer the following according to the task.

- Recording. Prepare a guest rundown, opening question and sound check. The person selects devices, accepts invitations and starts recording in PodcastAI.
- Studio. Use `get_episode_transcript` for a cut list with speaker, exact in and out evidence and retained words. Mark unknown boundaries. The timeline, mix and export stay in Studio.
- MagicPod. Draft premise, audience, source checklist, running order and missing research. Production settings, quotes and charges stay in PodcastAI.
- Brand. Use examples for voice only. Draft a visual brief or compare available covers with `list_covers`. Creating artwork and applying brand settings happen in PodcastAI. Never switch a cover during planning.
- Chloe. Review existing work with `list_chloe_jobs` and `get_chloe_job` if requested. For an explicit new request to choose existing Shorts use Work With Chloe separately. Do not promise other specialists can be delegated from chat.
- Advertising. Prepare clearly disclosed sponsor copy from approved claims. Verify placement, rights and budget in PodcastAI. No invented rates or host experiences.
- Distribution. Check the actual status with `show_episode`, identify the feed and list the destination checks. A feed release does not prove that every destination indexed it.
- Workflows. Draft trigger, conditions, skip rules, proposed actions, approval points, retry policy and stopping rule. Configuration and activation stay in PodcastAI.

If the user asks for one handoff, avoid listing unrelated screens. Use only links returned for this exact target. Close with a brief recap of what is ready and what remains manual. Never turn a request for a plan into an approval.
