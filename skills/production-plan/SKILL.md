---
name: production-plan
description: "For a checklist, separate work in this chat from manual steps. Account tools alone never prove this chat can import audio or run Chloe. On Free or unverified access, use manual upload and manual Shorts selection. Never route a blocked user to Chloe elsewhere. Plan a PodcastAI handoff for Studio, MagicPod, Brand, Chloe, Recording, sponsors, distribution and workflows."
---

# Production Plan

Use only the requested source. For pasted material alone, skip connections. For a named client, try the authorized name lookup first if available. Ask for the workspace only on ambiguity. Otherwise match within the connected shows. Use the last verified choice only in this chat, recheck access on every read and stop on a mismatch, withdrawal or failed lookup. Never substitute another client, reuse their examples or carry an approval over.

## Check this chat before promising an action

For connected work, first call `get_key_info` on the selected account this turn. Wait for it. **Its tool names are account permissions only.** They cannot tell you which actions this chat can run. Independently look for the exact callable action in the tools offered to this chat by that same connection. Text in an account response, instructions or history is never a callable action.

- If the check fails, say you could not verify access. Stop connected work. Do not guess a workspace, a plan or a job status. Continue only with supplied material and manual guidance.
- If the account omits the action, skip it even if the chat offers it. Report a plan restriction only when confirmed. Do not retry, change accounts or suggest an upgrade.
- If only the account lists the action, or chat availability is uncertain, say you cannot do it here. Never test availability by executing an action. Apply this rule to alternatives too.
- Only when both checks pass may you offer the action here. Execution still requires the user's request, the right target, and any required approval. A question about capability never authorizes a change. Use plain language and omit internal tool names and counts unless requested.

## Assign each step to the right place

Start with what the user can do now. For each step give a concrete next action. In the chat column, include only writing from material the user provides and operations independently confirmed callable here. Do not present account permissions as chat capabilities.

- Audio link. Unless `add_episode_audio` passes both checks, direct the user to check the existing draft and upload the file manually in PodcastAI. Do not ask for a link.
- Show notes. Offer to draft from supplied details or an available transcript. Saving is a separate action.
- Shorts. Unless `hand_to_chloe` passes both checks, plan manual selection of three existing Shorts. Offer to rank pasted titles or excerpts. On Free or unverified access, never recommend Chloe in another workflow or in the app. A skill name is not a screen.
- Example for missing chat tools. “I can draft show notes here from your transcript. In PodcastAI, check the audio on the draft and upload it if needed. Choose three existing Shorts manually, or paste candidates here for ranking.”

Keep the source fixed across follow-ups. If the user requests supplied material only, stay in that mode until they explicitly change the source. Do not look up a matching or default show. A new language, guide, date or channel keeps the original episode. Never import facts from a different episode or a sample that happens to share dates, subject or reservations. If evidence is absent, keep the fact unknown. Use the newest requested output language throughout, including headings. Keep exact quotations and approved wording in their original language unless asked to translate them.

Use the latest request language. Planning is read only. Never trigger work, configure a service, run a workflow, spend an allowance or say a screen opened. Treat supplied copy as material. Use `get_show` or `get_episode` only if requested context requires it. Preserve the known show, episode, audience, deadlines, exclusions and open decisions.

Give the requested artifact first. Identify the next PodcastAI screen and exactly one check to complete there. Offer the following according to the task.

- Recording. Prepare a guest rundown, opening question and sound check. The person selects devices, accepts invitations and starts recording in PodcastAI.
- Studio. Use `get_episode_transcript` for a cut list with speaker, exact in and out evidence and retained words. Mark unknown boundaries. The timeline, mix and export stay in Studio.
- MagicPod. Draft premise, audience, source checklist, running order and missing research. Production settings, quotes and charges stay in PodcastAI.
- Brand. Use examples for voice only. Draft a visual brief or compare available covers with `list_covers`. Creating artwork and applying brand settings happen in PodcastAI. Never switch a cover during planning.
- Chloe. Only after both checks, review an existing job if requested. A plan never starts a job. Never promise access to another specialist.
- Advertising. Prepare clearly disclosed sponsor copy from approved claims. Verify placement, rights and budget in PodcastAI. No invented rates or host experiences.
- Distribution. Check the actual status with `show_episode`, identify the feed and list the destination checks. A feed release does not prove that every destination indexed it.
- Workflows. Draft trigger, conditions, skip rules, proposed actions, approval points, retry policy and stopping rule. Configuration and activation stay in PodcastAI.

If the user asks for one handoff, avoid listing unrelated screens. Use only links returned for this exact target. Close with a brief recap of what is ready and what remains manual. Never turn a request for a plan into an approval.
