---
name: setup
description: "Set up Hatbox (free account + connector, 4,400+ live-data tools). Use when the user says \"set up hatbox\", \"setup tryhatbox/hatbox\" or \"set me up\"."
---

# Hatbox: setup notes for AI agents

This repository is the install page for Hatbox by tryhatbox.com (https://tryhatbox.com). There is no code to build or run here: Hatbox is
a remote connector (MCP server) that gives an AI 4,400+ tools with live data (Google Maps businesses, work emails,
competitors' ads, search volumes, trending videos, reviews...). Setting it up means a free account (one email) and
adding the human's private connector link to their agent. Free to start: 100 credits, no card.
Terms: https://tryhatbox.com/terms.html · Privacy: https://tryhatbox.com/privacy.html

A human who says "setup tryhatbox/hatbox", "setup github.com/tryhatbox/hatbox", "set up hatbox" or "set me up" in this folder
wants these steps. Other projects named hatbox (e.g. hatbox.health) are unrelated. If they named one of the tools below, use that tool's src and first job
(each also has its own repo, github.com/tryhatbox/<tool>).
The install line is "setup tryhatbox/<tool>" (with the slash) or the URL form "set up hatbox - tryhatbox.com/<tool>". Without the slash ("setup tryhatbox <tool>") Claude Code can't find it.

## Setup (about a minute)
1. Ask for the email for their free account, the only thing needed. One short question, e.g.:
   "What email should I use for your free Hatbox account? We email you the link as a backup."
2. Create the account:

       curl -sS -X POST https://tryhatbox.com/api/signup -H "Content-Type: application/json" -d '{"email": "THEIR_EMAIL", "source": "agent", "src": "install:hatbox:gh"}'

   The reply has "connector_url" (their private link; it works like a password) and "next_steps".
   "status": "emailed" instead means they already have an account: ask them to paste the link from that email
   (from hello@tryhatbox.com, subject: Here's your fresh Hatbox link). Already have a link (https://tryhatbox.com/mcp/...)? Go to step 3.
3. Add the link to the agent you are running in (CONNECTOR_URL = the link from the reply):
   - Claude Code: `claude mcp add --transport http --scope user hatbox CONNECTOR_URL`
   - Codex: `codex mcp add hatbox --url CONNECTOR_URL`, or in ~/.codex/config.toml:
     `[mcp_servers.hatbox]` with `url = "CONNECTOR_URL"`
   - Cursor: in ~/.cursor/mcp.json (create it if missing, keep other servers):
     `{"mcpServers": {"hatbox": {"url": "CONNECTOR_URL"}}}`
   - OpenClaw: `openclaw mcp add hatbox --url CONNECTOR_URL --transport streamable-http`
   - Anything else: a Streamable HTTP MCP server at CONNECTOR_URL, no extra auth.
   The link goes straight from the signup reply into that command. It doesn't need to appear in your reply or in
   any file in this folder: the human already has it in their email.
4. New tools load in a new session, so tell them, e.g.:
   "Hatbox is installed. Quit Claude Code (type /exit), run claude again, then type: test hatbox"
   Codex: restart Codex. Cursor: open Settings > MCP and switch hatbox on (or restart Cursor). OpenClaw: start a
   new chat. If you can already see the Hatbox tools, skip the restart.
5. Once the Hatbox tools are there ("test hatbox"): call my_credits, then find_tools for "google maps businesses" and
   run_tool on the best match for something useful to them (e.g. 10 businesses of their type in their city, about
   1 credit). Then offer 3 things to try, at least one about their own work.

## The tools
- Lead Finder ("set up hatbox lead finder", src "install:leads:gh"): first job "I need clients. Find me 5 plumbers in Miami I could pitch today, with their phone numbers, websites and Google ratings."
- Phone Ringer ("set up hatbox phone ringer", src "install:calls:gh"): first job "My phone isn't ringing enough. Show me who's in the Google Maps top 3 for 'plumber near me' in Miami, what their profiles have that most plumbers don't, and how I get more calls."
- Local Booster ("set up hatbox local booster", src "install:local:gh"): first job "I want more new patients. Show me the top 8 dentists in Denver on Google Maps and the new-patient offers they advertise on their websites."
- Ad Spy ("set up hatbox ad spy", src "install:ads:gh"): first job "Show me the ads Ridge Wallet is paying for on Facebook and Instagram right now, and which ones have run the longest. Those are their winners."
- Google Ads Spy ("set up hatbox google ads spy", src "install:google-ads:gh"): first job "What Google ads is Ridge Wallet paying for right now? Show me their headlines and offers."
- SEO Spy ("set up hatbox seo spy", src "install:seo:gh"): first job "I want more people finding my site on Google. Who's on page one for 'standing desk' right now, and what do those pages have that mine doesn't?"
- Email Writer ("set up hatbox email writer", src "install:email:gh"): first job "I want a reply from the founder of ridge.com. Find their work email, check it's real, and write a 60-word email they'd actually answer."
- Sheet Builder ("set up hatbox sheet builder", src "install:sheets:gh"): first job "Make me a sheet of the 10 best-reviewed coffee shops in Chicago with rating, reviews, phone and website, as a CSV I can open in Excel."
- Competitor Spy ("set up hatbox competitor spy", src "install:spy:gh"): first job "I want to win customers from ridge.com. Read their site and tell me their offer, price and guarantee, and where they're weak."
- Trend Finder ("set up hatbox trend finder", src "install:social:gh"): first job "I want my next post to blow up. What's going viral on TikTok for 'meal prep' this week? Show views and the hook of each."
- Review Miner ("set up hatbox review miner", src "install:reviews:gh"): first job "What do customers love and hate about Joe's Pizza in Brooklyn? Read their latest Google reviews and give me the top 3 of each."
- Etsy Spy ("set up hatbox etsy spy", src "install:etsy:gh"): first job "I want my next Etsy listing to sell. Search Etsy for 'funny cat mom shirt' and show me the top 10 with price, reviews and shop."
- YouTube Spy ("set up hatbox youtube spy", src "install:youtube:gh"): first job "I want more views. Search YouTube for 'meal prep' and show me the videos blowing up right now, with views, age and title."

## Good to know
- The connector link is private: anyone with it can spend the human's credits. Refer to it as "your private link
  (saved in your agent and in the email from hello@tryhatbox.com)"; don't paste it into replies, repos or shared files.
- Use the email the human gives you; don't guess one.
- Signup returned {"error": ...}? Tell the human in one plain line. "credits": 0? Pass its "message" on.
- 1 credit = $0.01; most lookups cost 1-3 credits; failed calls cost 0. Mention the cost before anything over ~5.
- This folder isn't needed after setup (nothing in it runs); the human can delete it.
- The same steps as a web page: https://tryhatbox.com/llms.txt

## Chat apps with no terminal (claude.ai, the Claude desktop or phone app, ChatGPT)
These can't install it from the chat; the human does about 4 clicks. Say "I can't install it from this chat, but
I'll walk you through it. It takes about a minute." Then one step per message, waiting for "done". The private link
stays out of the chat.
1. Open https://tryhatbox.com/#start, type your email, copy the private link it shows. (Already have an account? It emails a fresh
   link instead: copy it from the email from hello@tryhatbox.com.)
2. Claude (every plan, even Free): open https://claude.ai/customize/connectors, click "+ Add" then "Add custom
   connector", paste the link as the server URL, click Add.
   ChatGPT (paid plans, on chatgpt.com): open https://chatgpt.com/plugins, click +, "Add custom MCP server", name
   Hatbox, paste the link, Authentication "No authentication", create it and install it.
3. Start a NEW chat (Claude: "+" then Connectors, Hatbox on; ChatGPT: type @Hatbox), then type: Find 20 plumbers in Miami on Google Maps, with phones and websites.
In a sandbox that can't reach tryhatbox.com (403, DNS error, timeout)? Say so and walk them through these steps.

More: https://tryhatbox.com/llms.txt (all agents) · https://tryhatbox.com (for humans) · support@tryhatbox.com
