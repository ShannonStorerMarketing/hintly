# Hintly: never forget what they wanted

**Live app:** https://shannonstorermarketing.github.io/hintly/ (public, no login)

## The problem
People mention what they want all year ("my wallet is falling apart", "I started pickleball"), and by the birthday the gift giver has forgotten. They fall back on generic gift guides or gift cards, and the gift doesn't feel personal.

## Who it's for
Busy people who buy for a lot of people every year (parents, partners, friends, coworkers, clients) and want every gift to feel personal.

## What Hintly does
1. **Remember:** save hints on each person's profile the moment you hear them, plus what they love, what to avoid or what they already have, and past gifts.
2. **Remind:** see every upcoming birthday and holiday with a countdown.
3. **Recommend:** one click sends everything you know about the person to the AI assistant. It reads the person first, then picks 3 gifts with different roles (shows you listened, thoughtful upgrade, a memory). Each pick comes with the hint it's based on, a personal touch, a card note, and a link to compare ratings and reviews.

## Why GenAI (and not a filter or a plain chatbot)
- Hints are messy, months-old everyday sentences. The model reads them as hidden wants ("back hurts after gardening" plus "started pickleball" means recovery for pickleball, not "a gift for your bad back").
- It combines hints, weighs them, follows budget, timing and avoid-list rules, and writes warm, personal explanations and card notes. A keyword filter can't do that.
- A plain chatbot has no memory of the person and invents products. Hintly keeps the memory, and the AI is grounded in a curated catalog (RAG) so it doesn't make up products or prices.

## How it's built
- **App:** this repo, a single-page web app hosted on GitHub Pages. Profiles are stored in the visitor's browser (localStorage).
- **AI assistant:** a Chatling AI agent embedded in the page. The app sends the selected profile with the widget SDK (`Chatling.sendMessage`). The agent is limited to its knowledge base.
- **Knowledge base (RAG):**
  - `kb_gift_catalog.txt`: 100+ specific, well-known gifts and experiences, each with an ID, an approximate price range, the hints it fits, a personal-touch idea, why it's thoughtful, and a shop link to search results with ratings and reviews.
  - `kb_gifting_playbook.txt`: how to read hints, choose three picks with different roles, budget, timing, avoid-list and sensitivity rules, and card-note style.
- **Agent instructions:** `agent_instructions.txt`

## Limits (pilot)
- Prices are approximate ranges, not live prices.
- Profiles are saved per browser. A full version would add accounts and syncing.
- The free Chatling plan limits the number of AI replies per month.
