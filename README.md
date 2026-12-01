# Shamba Sokoni

Fresh Produce, Straight from Local Farmers.

Shamba Sokoni connects small farmers in Kenya directly to buyers - no middlemen, no email/password barrier. Farmers list with just a phone number. Buyers browse and order without an account.

## AI Feature: Shamba Assistant

The star of the app is the **Shamba Assistant** - an offline-first AI assistant for buyers.

- Ask in **English or Kiswahili**: `Do you have maize?` / `Una mahindi?`
- Answers stock, price, and when sold-out items return
- Fuzzy matching: understands typos like `tomatoe`, `mahindi`, `sukuma`
- Quick chips: "What is in stock?", "Price of tomatoes", "Talk to a person"
- Works **offline** - rule-based + fuzzy matching, so it never crashes in a demo or in low-network rural areas
- **LLM-ready**: `askModel()` plug-in point is built in - connect any LLM endpoint later without rewriting the logic. No API keys are stored in the frontend.

Try it: Click **"Ask about stock"** bottom-right.

## Features

- Phone-number-only farmer login with 6-digit OTP (shown on screen in demo mode)
- Farmers can manage their own product listings
- Buyers can browse and place order requests without an account
- Buyer order flow with quantity stepper + total calculation
- Out-of-stock handling with "Back on" date
- Mobile-friendly, animated hero + product cards
- Plain HTML, CSS and JavaScript - no framework

## How to Run - No Install Needed

This is a single-file demo. No Node, no server, no database setup.

```bash
git clone https://github.com/Arnold-Agoma-Musungu/shamba-sokoni.git
cd shamba-sokoni

# Just open it
open index.html
# or double-click index.html