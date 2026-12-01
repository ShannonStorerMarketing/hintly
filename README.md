# Hintly: never forget what they wanted

Live app: https://shannonstorermarketing.github.io/hintly/

Hintly is a GenAI gift-memory app. People mention things they want all year, and by the birthday the gift giver has forgotten. Hintly lets you save those hints on each person's profile when you hear them. When an occasion comes up, the AI assistant turns the saved hints, budget and date into 3 ranked gift picks, with the hint behind each one.

## How it works
- **App (this repo, GitHub Pages):** people profiles, saved hints, and upcoming-occasion countdowns. Data is stored in the visitor's browser.
- **AI assistant (Chatling AI agent, embedded):** receives the selected person's profile (sent with the widget SDK's `sendMessage` when the user clicks Get gift ideas) and answers using retrieval (RAG) over Hintly's knowledge base.
- **Knowledge base:** `kb_gift_catalog.txt` (curated gift catalog with IDs, price ranges, matching hints and reasons) and `kb_occasions_and_rules.txt` (hint interpretation, budget rules, occasion calendar, shipping lead times, etiquette). The agent is limited to the knowledge base so it does not invent products.

## Why GenAI
A generic gift search needs keywords. Hintly's hints are messy, months-old, everyday sentences ("my wallet is falling apart", "started pickleball"). The model reads them as hidden wants, matches them to the catalog, applies budget and timing rules, and explains each pick in plain language.
