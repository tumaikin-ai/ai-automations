# 6 AI employees that run your social media

From the reel where you comment **TEAM**.

A map of an AI content team: six roles and the tools behind each one. **n8n** connects them all.

| # | Role | Tools |
|---|------|-------|
| 1 | Researcher: finds trending topics | Apify + Claude |
| 2 | Analyst: watches competitors | Apify + Claude |
| 3 | Creator: makes the video and voice | HeyGen + ElevenLabs |
| 4 | Editor: adds captions, music, sound | Claude Code + Remotion |
| 5 | Approver: asks for your yes | **You**, in Telegram |
| 6 | Publisher: posts everywhere | Blotato |

**Start with the researcher and the approver, then add the rest one at a time.**

Good to know:
- This is a suggested stack, not a ready-made product. Most of these services are paid.
- Keep a human approver. Nothing should go out without your OK.
- This channel runs on this exact setup (learning in public).

## Ready-made n8n blueprint

[**workflow.json**](workflow.json): the whole team as one n8n workflow. Every morning it finds what's trending, writes a script, makes the video, sends it to you in Telegram, and posts only after you tap **Post it**.

```
Schedule → Researcher (Apify) → Analyst (Apify) → Claude: topic + script
→ ElevenLabs voice → HeyGen video → Telegram: Post it / Skip → Blotato: Instagram, TikTok, YouTube
```

### Setup (about 20 minutes)

1. **Import.** Download `workflow.json`. In n8n: **Workflows → Import from File**.
2. **Fill the Config node:** your niche and audience, hashtags, competitor accounts, Telegram chat ID, ElevenLabs voice ID, HeyGen avatar ID, Blotato account IDs (leave `PASTE_…` for any platform you don't use).
3. **Add credentials.** Open each grey node and create a **Header Auth** credential:

| Service | Header name | Header value | Where to get it |
|---|---|---|---|
| Apify | `Authorization` | `Bearer YOUR_TOKEN` | apify.com → Settings → API & Integrations |
| Anthropic (Claude) | `x-api-key` | your key | console.anthropic.com → API Keys |
| ElevenLabs | `xi-api-key` | your key | elevenlabs.io → Developers → API Keys |
| HeyGen | `X-Api-Key` | your key | app.heygen.com → Settings → API (the API has its own balance) |
| Blotato | `blotato-api-key` | your key | Blotato → Settings → API |

   Telegram nodes use a **Telegram** credential: the bot token from @BotFather.
4. **Test by hand.** Click **Execute workflow** and watch each step. When a video reaches Telegram and posts correctly, turn the workflow **Active** so it runs every morning at 9:00.

### Good to know
- Every service is paid per use. Check each one's current prices before you switch on the schedule.
- HeyGen makes the talking video from your avatar and your ElevenLabs voice. Captions and motion graphics are not included: I add those with Claude Code + Remotion on my computer.
- Nothing is posted without your tap in Telegram. If you don't answer in 12 hours, it's skipped.
- Never paste keys into the workflow itself. Keep them in n8n credentials.

![cheat sheet](cheatsheet.png)

---
More every day on Instagram and TikTok: **@tumaikin_ai**. Questions or ideas: open an issue in this repo.
