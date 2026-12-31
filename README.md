# PodcastAI for ChatGPT

**Turn one podcast episode into weeks of content.** Create captioned Shorts, write show notes, publish your podcast, and schedule posts across YouTube, Instagram, LinkedIn, and X, directly from ChatGPT.

[Connect PodcastAI](https://podcastai.com/docs/help/mcp/chatgpt) · [Explore PodcastAI MCP](https://podcastai.com/mcp) · [Get help](https://podcastai.com/docs/help/mcp/troubleshoot)

This repository contains the ChatGPT plugin package. The version available in ChatGPT may differ from this source.

## Run My Podcast

> Run my podcast this week. Flag anything blocking release. Draft the episode, Shorts, newsletter and social posts. Show the timing, budget and decisions. Keep it here.

Start with one episode or paste a timestamped excerpt. The weekly review ties the copy to the source and separates a draft from permission to send it. If the release time is missing, day zero means the eventual release day. Bring a result from the last experiment to guide your next opening.

When the episode card offers **Run My Week**, use **Compare Cuts** to audition a Short and **Approval Queue** to select drafts for a review copy. Playback requires a compatible clip. **Show Memory** prepares a plain text file for the same show with only the fields you select. Keep it private. The import window is seven days. Clear the current view and delete saved copies separately. Card availability depends on the connected service and host. The guides also work in text.

If a post is due before your episode, you can check whether it was meant to be a teaser and draft a note to the producer. A recommendation leaves your existing schedule alone.

For client work, start a fresh chat for each show. Share only the details you want to reuse. ChatGPT can repeat anything in the conversation, even when asked to leave it out. Check the brief before sharing it. A brief carries no approvals or account access.

> Use Show Handoff once for Field Signal at River Studio. Write a two-sentence teaser using only this excerpt at 02:11–02:15, “The water touched the third rung.” Keep the exact quote and timestamp. Use a calm voice and end with “Read the log.”

For a follow-up, set your goal before trying the change. Give each episode a unique label. If reports disagree, leave that episode out until you can verify the number.

> Use Experiment Review. Did the new opening work? Compare confirmed first-week downloads against our original target. Show the eligible episode labels and counts after removing duplicates and conflicts. What should we check next?

## Try It With One Episode

Start with **View Shows and Analytics**. Pick the workspace that owns your show, then try one of these requests. Each works without saving or publishing anything.

> Find the moment my guest changed their mind. Give me the exact words, the speaker and the timestamp. What question led to it?

> Pick three Shorts from my latest published episode. Give me a surprising claim, a useful tip and a story. Which would you lead with?

> Write a newsletter and a short note my guest can share. Keep both in chat. Leave out anything that wasn't in the conversation.

Continue with the same episode. Try “Use the second moment. Give me a LinkedIn post for hosts and an Instagram caption for first-time listeners.” Or ask “What did we leave unanswered? Give me five questions for a follow-up interview.”

<details>
<summary>Français</summary>

- Retrouve le moment où mon invité a changé d’avis. Donne-moi la citation exacte, le nom de la personne et le minutage.
- Choisis trois Shorts dans mon dernier épisode publié. Lequel recommandes-tu à quelqu’un qui découvre le podcast ?
- Prépare une newsletter et un texte que mon invité pourra partager. Garde les deux dans cette conversation.
- D’après les téléchargements confirmés des 30 derniers jours, quel sujet mérite une suite ?
- Qu’est-ce qui bloque la sortie de mon épisode ? Prépare ensuite deux semaines de publications sans rien programmer.

</details>

<details>
<summary>Deutsch</summary>

- Wann hat mein Gast seine Meinung geändert? Gib mir das genaue Zitat mit Namen und Zeitangabe.
- Wähle drei Shorts aus meiner letzten veröffentlichten Folge. Welchen würdest du neuen Hörern zuerst zeigen?
- Entwirf einen Newsletter und einen kurzen Text für meinen Gast zum Teilen. Lass beides im Chat.
- Welches Thema verdient eine Fortsetzung? Nutze die bestätigten Downloads der letzten 30 Tage.
- Was fehlt meiner Folge noch? Entwirf danach Beiträge für zwei Wochen, ohne sie einzuplanen.

</details>

<details>
<summary>Español</summary>

- Busca el momento en que mi invitado cambió de opinión. Dame la cita exacta, quién la dijo y en qué minuto.
- Elige tres Shorts de mi último episodio publicado. ¿Cuál le enseñarías primero a alguien que acaba de descubrir el pódcast?
- Prepara un boletín y un texto breve que mi invitado pueda compartir. Deja los dos en el chat.
- Según las descargas confirmadas de los últimos 30 días, ¿qué tema merece una segunda parte?
- ¿Qué falta para publicar mi episodio? Prepara dos semanas de publicaciones sin programar nada.

</details>

## Pick a Task

| I want to… | Try asking | Guide |
| --- | --- | --- |
| Resume in a new chat | Give me a brief with only the preferences I cleared for reuse. | [Show Handoff](skills/show-handoff/SKILL.md) |
| Check whether a change worked | Which results count toward our target? What should we do next? | [Experiment Review](skills/experiment-review/SKILL.md) |
| Find the first release blocker | What needs my attention this morning? | [Podcast Health Check](skills/podcast-health-check/SKILL.md) |
| Make a two-week promotion kit | Turn this transcript into 14 days of copy and a clip shortlist. | [Content Engine](skills/content-engine/SKILL.md) |
| Choose an older episode to revisit | Find an older episode worth bringing back and explain why. | [Back Catalog Revival](skills/back-catalog-revival/SKILL.md) |
| Compare an episode with its peers | How did this episode perform at seven days? | [Episode Scorecard](skills/episode-scorecard/SKILL.md) |
| Design a measurable audience test | Plan one four-week audience experiment with a stop rule. | [Audience Growth Planner](skills/audience-growth-planner/SKILL.md) |
| Review private writing preferences | Build a writing brief from my approved examples only. | [Brand Manager](skills/brand-manager/SKILL.md) |
| Track sponsor promises and evidence | Check what we promised the sponsor and what is still missing. | [Sponsor Campaign Manager](skills/sponsor-campaign-manager/SKILL.md) |
| Prepare a guest approval request | Draft a thank-you and request approval for the exact quote. | [Guest Follow-Up](skills/guest-follow-up/SKILL.md) |
| Review each authorized client separately | Give me a private status line for each client I selected. | [Agency Overview](skills/agency-overview/SKILL.md) |
| Write a client-safe monthly update | Prepare a single-client update with wins, gaps and a decision. | [Monthly Client Report](skills/monthly-client-report/SKILL.md) |
| Choose between production investments | Should I invest in interviews or improve my existing format? | [Podcast Consultant](skills/podcast-consultant/SKILL.md) |
| Diagnose a stalled production task | What stalled and what is safe to check before retrying? | [Production Rescue](skills/production-rescue/SKILL.md) |
| Switch shows without mixing client work | Switch to Field Signal and show me the latest draft. | [Switch Clients](skills/client-switch/SKILL.md) |
| Choose the next production decision | Give me one decision, the risks and a ten-minute next step. | [Executive Producer](skills/executive-producer/SKILL.md) |
| Compare episode copy and chapters | Show me three title options and a before-and-after edit. | [Episode Edit](skills/episode-edit/SKILL.md) |
| Catch release and distribution gaps | Check this release for blockers and unverified destinations. | [Distribution Check](skills/distribution-check/SKILL.md) |
| Prepare a guest approval packet | Write a guest note, two share options and a quote check. | [Guest Kit](skills/guest-kit/SKILL.md) |
| Choose between competing Shorts | Compare two clips and give me the strongest opening line. | [Compare Shorts](skills/compare-shorts/SKILL.md) |
| Find duplicate posts and timing conflicts | Check for collisions, repeated hooks and missing approvals. | [Campaign Check](skills/campaign-check/SKILL.md) |
| Compare results at the same release age | Compare guest and solo episodes at seven days. | [Compare Episode Groups](skills/compare-cohorts/SKILL.md) |
| Prepare a monthly client report | Draft a one-page client report for the last complete month. | [Monthly Show Report](skills/monthly-show-report/SKILL.md) |
| Plan five evidence-led episode ideas | Pitch five follow-ups and explain which to record first. | [Next Five Episodes](skills/next-five-episodes/SKILL.md) |
| See my workspace | Which shows can you see? | [Get Started](skills/get-started/SKILL.md) |
| Prepare a release | Help me pick up where I left off with this draft. | [Launch an Episode](skills/launch-an-episode/SKILL.md) |
| Find a line | Where did we talk about our first customer? | [Find Podcast Quotes](skills/find-podcast-quotes/SKILL.md) |
| Plan an interview | What did we promise to come back to? | [Prepare a Podcast Interview](skills/prepare-an-interview/SKILL.md) |
| Improve my notes | Give me two titles and chapters with times. | [Write Episode Details](skills/write-episode-details/SKILL.md) |
| Choose a clip | Can we cut the first five seconds without losing context? | [Pick and Trim Shorts](skills/pick-and-trim-shorts/SKILL.md) |
| Get Chloe's picks | What did Chloe recommend for this episode? | [Work With Chloe](skills/work-with-chloe/SKILL.md) |
| Draft promotional copy | Write a newsletter and a note my guest can share. | [Create a Promotion Kit](skills/create-a-promotion-kit/SKILL.md) |
| Review an episode | What would keep my draft from going live? What would make it better? | [Episode Audit](skills/episode-audit/SKILL.md) |
| Plan two weeks | Give me 14 days of posts. Keep everything in chat. | [Content Calendar](skills/content-calendar/SKILL.md) |
| Decide what to record | Pick a follow-up topic and tell me how to test it. | [Podcast Strategy](skills/podcast-strategy/SKILL.md) |
| Research the archive | How did guests disagree about hiring across our last three episodes? | [Show Archive Research](skills/show-archive-research/SKILL.md) |
| Release an episode | Schedule this draft for Friday at 9 a.m. Toronto time. | [Publish an Episode](skills/publish-an-episode/SKILL.md) |
| Share a Short | Schedule the first Short for Instagram after the episode goes live. | [Post Shorts](skills/post-shorts/SKILL.md) |
| Check the calendar | Which posts are still waiting? Did any fail? | [Review the Social Calendar](skills/review-social-calendar/SKILL.md) |
| Check results | How many downloads were confirmed over the past 30 days? | [Review Podcast Performance](skills/review-podcast-performance/SKILL.md) |
| Refresh my show | Suggest a shorter host bio without saving it. | [Manage Podcast Details](skills/manage-podcast-details/SKILL.md) |
| Test one way to reach more listeners | How could we test whether a guest newsletter helps? | [Podcast Growth Coach](skills/podcast-growth-coach/SKILL.md) |
| Build a source-backed guest profile | What claims in this guest bio can our archive support? | [Guest Research and Briefing](skills/guest-research/SKILL.md) |
| Turn a recording into a campaign | Turn this episode into a teaser, a carousel and a newsletter. | [Episode Repurposing](skills/episode-repurposing/SKILL.md) |
| Match the voice of your show | What writing habits should we keep across these three intros? | [Brand Voice](skills/brand-voice/SKILL.md) |
| Draft a read from approved sponsor copy | Draft a 30-second read using only the approved claims. | [Sponsor Read Assistant](skills/sponsor-read/SKILL.md) |
| Improve search titles and descriptions | Which natural search phrase fits this episode and why? | [Podcast SEO](skills/podcast-seo/SKILL.md) |
| Review the past week and open tasks | What changed this week and what still needs my attention? | [Weekly Producer Report](skills/weekly-producer-report/SKILL.md) |
| Choose three priorities for today | What should I work on today? | [Morning Briefing](skills/morning-briefing/SKILL.md) |
| Build and review an eight-part campaign | Build a full campaign for this episode and let me review each piece. | [Campaign Review](skills/campaign-review/SKILL.md) |
| Compare episodes and plan a growth test | What do my top episodes have in common, and how can I test it? | [Audience Insights](skills/audience-insights/SKILL.md) |
| Prepare a handoff for the right PodcastAI tool | Help me go from a recording idea to a finished episode. | [Production Plan](skills/production-plan/SKILL.md) |

## Choose Your Access

A paid PodcastAI plan is required. Choose the access you need when signing in. Your workspace role and show permissions still apply.

| Access | What you can do |
| --- | --- |
| View Shows and Analytics | Read transcripts, review numbers and draft copy or a calendar in chat. |
| Read and Edit | Also save episode details, create drafts and trim Shorts. |
| Read, Edit and Publish | Also make videos and publish or schedule episodes. |
| Read, Edit, Publish and Post | Also review connected accounts, schedule batches and post Shorts. |

Connect your social accounts in PodcastAI first. You approve publishing and posting. A proposed schedule waits for your confirmation in PodcastAI. A draft in chat does not replace saved text. Saving a change to a published episode can update the public feed immediately.

Some requests use your PodcastAI allowance, including finding new clips, asking Chloe to choose Shorts and rendering videos. You can check access or disconnect in PodcastAI. Disconnecting does not cancel scheduled posts.

## If Something Looks Wrong

- **Missing show?** Ask which workspace is connected. Check that you have access to the show there.
- **No transcript?** Ask whether the episode is still processing.
- **Unsure whether a post went out?** Ask for its status and account before trying again.
- **No preview?** Ask for the details in chat. If PodcastAI gives you a review link, open it yourself.

## Which AI services process your requests?

When you ask PodcastAI to draft titles, descriptions, chapters or key points, PodcastAI sends relevant episode text to OpenAI. An AI model run by OpenAI writes the draft. For social posts, PodcastAI can send clip text to OpenAI and Anthropic, whose models write or review the posts.

When you ask Chloe, PodcastAI’s assistant, to recommend Shorts, PodcastAI sends your request and clip details, including titles and summaries, to Anthropic and OpenAI. An AI model run by Anthropic selects the Shorts and explains each choice. An OpenAI model checks those recommendations.

When PodcastAI transcribes an episode, it sends the audio to Deepgram, whose speech recognition model writes the transcript.

## Your data

- The plugin connects only to PodcastAI, at `https://app.podcastai.com`. It holds no password or key, and runs no code on your computer.
- PodcastAI receives what your assistant sends to do your work, such as a new title, a transcript search or the words of a post. Posts you approve go to the social accounts you connected.
- The plugin includes 52 written guides. Each one explains how to use the tools available to your connection.

## Plugin files

The ChatGPT interface is defined in `plugin.json`. The `mcp.json` file describes the PodcastAI connection and OAuth sign-in. Each folder in `skills/` contains a guide and its ChatGPT settings.

## Help

- [Connect to PodcastAI](https://podcastai.com/docs/help/mcp/chatgpt)
- [Help Center](https://podcastai.com/docs/help) or help@podcastai.com
- [Privacy Policy](https://podcastai.com/privacy) and [Terms of Service](https://podcastai.com/terms)

The files in this plugin are under the MIT License. The PodcastAI name and logo are not.
