# Kilimo Connect

**Farm fresh. Fair prices. Secure.**

Kilimo Connect is an AI-powered platform that connects small farmers in Kenya directly to buyers, and gives them practical farming advice.

Farmers sign in with just a phone number. No email, no password. Buyers browse and order without an account. The **Kilimo Advisor**, an AI assistant that speaks English and Kiswahili, answers questions about stock, prices, and farming.

Built for **AI Build Day (GDG on Campus JKUAT)**. Theme: **AI for Agriculture**.

- Live demo: https://https-arnold-agoma-musungu-github-io-kilimo-connect.primecloud.cloud
- Team: Arnold Agoma Musungu

## The problem

- Small farmers have produce to sell but no easy way to show buyers what they have, how much, and at what price.
- Buyers cannot see availability without calling around or travelling.
- Most online marketplaces assume a smartphone, steady data and an email address, which leaves many farmers out.

## What it does

### Marketplace
- **Phone-number-only farmer sign-in** with a 6-digit one-time code.
- **Farmer dashboard:** add, edit and delete stock. Choosing a crop pre-fills a typical unit and suggested price.
- **Buyers browse and search** without an account, choose a quantity, and send an order request.
- **Farmers accept or decline** each request. Accepting reduces stock automatically.

### Farmer Financial Dashboard
- Live view of money: Paid, Reserved, Costs, Net Profit, Margin.
- Charts: Cumulative revenue + Where money goes.
- **Ask AI about my shop** - AI explains your real numbers, not generic advice.
- Example: KES 41,200 paid, KES 6,500 net profit, +16% margin.

### Simulated IoT Farm Monitor
Real smart farms use sensors in the field. We don't have real sensors yet, so this is simulated in the browser to show the full flow.

Live cards:
- Soil moisture
- Air temperature
- Humidity
- Water tank level

Numbers update every few seconds. When soil gets too dry, it warns "Irrigate now".

**AI uses YOUR farm's live readings:**
> "Soil is very dry (18%). Irrigate today, early morning or evening."

Demo buttons for judges:
- **Simulate dry spell** - soil dries fast, alerts fire
- **Irrigate now** - moisture goes back up
- **Reset** - back to normal

### Kilimo Advisor (the AI)
- **Stock and prices:** "Do you have maize?", "Una mahindi?", "When will tomatoes be back?" Answered from live stock, so it never invents prices.
- **Farming advice for all of Kenya:** planting times, pests, soil, storage, reducing losses. It asks your county first - Nakuru is not the same as Makueni, Kilifi, or Kajiado - then adapts to that county's soil, rain and crops.
- **English and Kiswahili.** It replies in the language you write in.
- **Cheap local solutions first** - neem, ash, manure - before chemicals.
- **Hands over to a person** when asked.

### AI is built into every screen
- Ask bar in the hero
- "Meet the Kilimo Advisor" section with example questions
- "Ask AI" on every product card
- For farmers: "Ask AI about my shop" + "Ask AI about my farm conditions"

## Try it

1. Open the live demo: https://arnold-agoma-musungu.github.io/kilimo_connect/
2. Use the **Ask AI** bar and try: `Niko Makueni, nataka kupanda mangoes` or `Niko Kilifi, udongo ni mchanga`
3. Click **Farmer Sign In** and use sample farmer **0700000001**. The one-time code appears on screen in demo mode.
4. In the dashboard, click **Simulate dry spell**, then **Ask AI about my farm conditions**, then **Irrigate now**.
