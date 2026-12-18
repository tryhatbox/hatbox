# Hatbox

Every hat your AI needs. Hatbox gives Claude Code, Codex, Cursor and OpenClaw live data and 4,400+ tools, so your AI
can actually do the job: find leads, spy on competitors' ads, research keywords, build lists. One install, 100 free
credits.

## Install

Tell your AI agent:

```
setup tryhatbox/hatbox
```

It asks for your email, connects Hatbox and tells you what to type first. You don't type any commands. Free to
start: 100 credits, no card. Type it with the slash (`setup tryhatbox hatbox` without it doesn't work). Using the Claude
or ChatGPT app instead? Follow the steps at [tryhatbox.com](https://tryhatbox.com).

Want one job done? Each tool has its own one-line install:

| Tool | What it does | Tell your agent |
|---|---|---|
| [Lead Finder](https://github.com/tryhatbox/leads) | Get a list of local businesses you can pitch today: names, phone numbers, websites and Google ratings, straight from Google Maps. | `setup tryhatbox/leads` |
| [Phone Ringer](https://github.com/tryhatbox/calls) | More calls for home-service businesses (plumbers, roofers, HVAC, landscapers, cleaners): see who beats you on Google Maps for your service, what their Business Profile has that yours doesn't, and what their customers complain about, so you win the next call. | `setup tryhatbox/calls` |
| [Local Booster](https://github.com/tryhatbox/local) | Fill your chairs and tables: see who beats you on Google Maps and in Google's AI answer in your town (dentists, restaurants, med spas, any local shop), what they offer and what their customers complain about, so you know exactly what to fix to pass them. | `setup tryhatbox/local` |
| [Ad Spy](https://github.com/tryhatbox/ads) | See every ad your competitor is paying for on Facebook and Instagram, which ones have run the longest (their winners), and the angles behind them. | `setup tryhatbox/ads` |
| [Google Ads Spy](https://github.com/tryhatbox/google-ads) | See the Google ads your competitors pay for, with their headlines and offers, before you spend a dollar. | `setup tryhatbox/google-ads` |
| [SEO Spy](https://github.com/tryhatbox/seo) | Find out what people actually search for and who takes that traffic on page one, so you know exactly what to write to get found on Google. | `setup tryhatbox/seo` |
| [Email Writer](https://github.com/tryhatbox/email) | Get the real email of the person who can say yes, checked so it won't bounce, plus a short personal email that gets replies. | `setup tryhatbox/email` |
| [Sheet Builder](https://github.com/tryhatbox/sheets) | Get the numbers you need in one clean sheet: businesses, prices, reviews, search volumes, social stats. | `setup tryhatbox/sheets` |
| [Competitor Spy](https://github.com/tryhatbox/spy) | Know exactly how your competitor wins: their offer, their ads, where their traffic comes from and what their customers hate. | `setup tryhatbox/spy` |
| [Trend Finder](https://github.com/tryhatbox/social) | Know what's blowing up in your niche today, so your next post rides a proven idea instead of a guess. | `setup tryhatbox/social` |
| [Review Miner](https://github.com/tryhatbox/reviews) | Find out what customers really love, hate and wish for from real reviews, so your offer and your ads say exactly what they want to hear. | `setup tryhatbox/reviews` |
| [Etsy Spy](https://github.com/tryhatbox/etsy) | Find designs that already sell on Etsy, with their prices and reviews, so your next listing is a proven winner, not a guess. | `setup tryhatbox/etsy` |
| [YouTube Spy](https://github.com/tryhatbox/youtube) | See which videos are blowing up in your niche today and what their titles promise, so your next video gets the views. | `setup tryhatbox/youtube` |

Claude Code plugin: `/plugin marketplace add tryhatbox/hatbox`, then `/plugin install hatbox@hatbox`, then say
`set up hatbox`.

## How it works

Hatbox is one connector (a remote MCP server). Nothing runs on your computer and there is nothing to update. Your
agent creates your free account, saves your private link in its settings (it is also in your email), and you start
asking. 1 credit = $0.01, most lookups cost 1-3 credits, failed calls cost 0.

## For AI agents

Setup steps: [AGENTS.md](AGENTS.md) (same as [CLAUDE.md](CLAUDE.md)) and https://tryhatbox.com/llms.txt.

---

[tryhatbox.com](https://tryhatbox.com) · [Terms](https://tryhatbox.com/terms.html) · [Privacy](https://tryhatbox.com/privacy.html) · support@tryhatbox.com

Hatbox by tryhatbox.com. Other projects named hatbox (e.g. hatbox.health) are unrelated. Not affiliated with Anthropic or OpenAI.
