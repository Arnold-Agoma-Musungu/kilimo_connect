# Kilimo Connect

**Farm fresh. Fair prices. Secure.**

Kilimo Connect is an AI-powered platform that connects small farmers in Kenya directly to buyers and gives them practical farming advice. Farmers sign in with just a phone number (no email, no password). Buyers browse and order without an account. The **Kilimo Advisor**, an AI assistant that speaks English and Kiswahili, answers questions about stock and prices and gives general farming advice.

Built for **AI Build Day** (GDG on Campus JKUAT). Theme: **AI for Agriculture**.

- Live demo: _add the PrimeCloud link here after deploying_
- Team: _add team names here_

## The problem

- Many small farmers have produce to sell but no easy way to show buyers what they have, how much, and at what price.
- Buyers cannot see availability without calling around or travelling.
- Most online marketplaces assume a smartphone, steady data and an email address, which leaves many farmers out.

## What it does

### Marketplace
- **Phone-number-only farmer sign-in** with a 6-digit one-time code (shown on screen in demo mode).
- **Farmer dashboard:** add, edit and delete stock. Choosing a crop pre-fills a typical unit and suggested price, and the farmer can change both. Sold-out items can show a "Back on" date.
- **Buyers browse and search** without an account, choose a quantity (never more than the stock), and send an order request.
- **Farmers accept or decline** each request. Accepting reduces the stock automatically.
- Responsive layout with smooth animations and page transitions.

### Kilimo Advisor (the AI)
- **Stock and prices:** "Do you have maize?", "Una mahindi?", "When will tomatoes be back?" Answered from the live stock, so it does not invent products, quantities or prices.
- **Farming advice:** planting times, pests and diseases, soil, storage, reducing losses, and selling. Examples: "How do I store maize?", "Tomato leaves have spots", "Maharagwe yapandwe lini?"
- **English and Kiswahili.** It replies in the language the person writes in and tolerates typing mistakes.
- **Remembers the conversation** and asks one short question when it needs more detail (crop, area, symptoms).
- **Knows who is asking:** a signed-in farmer gets advice that takes their own products into account.
- **Hands over to a person** when asked.

### AI is built into every screen
- **Ask bar in the hero:** type a question on the home page and the advisor opens and answers.
- **"Meet the Kilimo Advisor" section** with example questions you can click.
- **"Ask AI" on every product card:** buyers get storage tips for that crop.
- **For farmers:** an "Ask AI" button on each of their own products (pricing, storage, reducing losses) and an "Ask AI about my shop" button.

## How the AI works

```
Browser (index.html)  ->  Cloudflare Worker (holds the API key)  ->  Google Gemini
        |
        +-- if the AI is unreachable: built-in farm tips and rules answer instead
```

- The **API key never appears in the website code.** It is stored as a secret in the Worker.
- The Worker limits the size of each question and can be locked to the live site address (`ALLOWED_ORIGINS`).
- **Offline fallback:** if the AI is slow or unavailable, the advisor answers from built-in rules and short farm tips for the main crops, so the demo keeps working in low-network conditions.
- The Worker tries a list of Gemini models in order and uses the first that answers. Check Google's current model list before changing it, because older models are retired over time.

### Responsible AI
- It is told **not to give pesticide or animal-drug doses**, to say what a problem *could* be rather than diagnose it, and to send serious problems to a local extension officer or a vet.
- Advice is general guidance only. A note in the chat says so.
- Prices are only quoted from the stock list.

## Tech stack

- Plain HTML, CSS and JavaScript (no framework)
- Cloudflare Workers + Google Gemini API for the advisor
- Browser `localStorage` for demo data (a real launch needs a shared online database)
- Planned: Africa's Talking (USSD, SMS, voice) and deployment on PrimeCloud

## Try it

1. Open `index.html` in a browser (keep the picture file next to it). No install or server needed.
2. Use the **Ask AI** bar at the top of the page, or the **Ask the advisor** button (bottom right), and try the quick questions.
3. Click **Farmer Sign In** and use a sample farmer, for example **0700000001**. The one-time code appears on screen in demo mode.

The live AI needs an internet connection. Without one, the advisor still answers with its built-in rules and tips.

```bash
git clone https://github.com/Arnold-Agoma-Musungu/shamba-sokoni.git
cd shamba-sokoni
# then open index.html
```

## Set up the AI Worker

1. Create a Cloudflare Worker and paste in `worker/kilimo-advisor-worker.js`.
2. Add a secret named `GEMINI_API_KEY` with your Gemini key. Never commit the key.
3. Optional: add a variable `ALLOWED_ORIGINS` with your live site address (comma separated). Leave it empty while testing.
4. Deploy, then put the Worker's address in `index.html` (the `AI.endpoint` setting).

Opening the Worker's address in a browser should show `Worker is alive`.

## Limitations (honest list)

- Demo data is saved in the browser, not in a shared database.
- The sign-in code is shown on screen in demo mode. A real launch sends it by SMS.
- USSD, SMS and voice are not yet connected. The plan is one shared code and number for all farmers, so costs grow with usage and not with the number of farmers.
- No payments yet. Orders are requests the farmer and buyer confirm directly.
- The advice is general, has not been reviewed by an agronomist, and the Kiswahili text should be proofread by a native speaker.
- The support phone number in the advisor is a placeholder.

## Roadmap

1. Deploy on PrimeCloud with a shared online database and SMS one-time codes
2. USSD so farmers can create a shop and update stock from a basic phone (Africa's Talking sandbox first)
3. SMS and voice advisor for buyers, with hand-over to a person
4. Price suggestions, low-stock alerts, agronomist review of the advice, payments
