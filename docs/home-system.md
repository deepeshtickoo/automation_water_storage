# Automated water supply and storage (ESP32, Home Assistant, Node-RED)

A residential water supply storage solution for a multi-storey home. Municipal water arrives roughly every other day for a few hours, at low pressure, and the first water after supply starts is often contaminated (high TDS, sewage smell). This system finds the supply, rejects bad water, pumps only clean water up to the rooftop tanks and reports what happened.

## What it does

- Detects municipal supply with 5-second drain-valve probes (every 15 minutes while learning, then on a schedule it learns itself), so the pump never runs dry looking for water.
- Flushes the contaminated first water to the drain in 5-minute flushes every 15 minutes, and pumps only once TDS is in range and steady for 30 s.
- Keeps filling through low-pressure spells by testing with short pump pulses every 30 minutes, and ends the supply event when two pulses in a row find no good flow.
- Fills 3 x 2000 L rooftop tanks (one shared volume, about 15 m rising main): 80% is a successful fill, 91% is a completed fill.
- Keeps one daily supply record (one row per day) that the dashboard, the Telegram bot and the AI all read, so they always agree.
- Forecasts the next 7 days of supply from its own history and probes less on days no supply is expected.
- Reports through a Telegram bot (owner and family group), a Home Assistant dashboard and a daily 6 PM email.
- Optional AI layer (any OpenAI-compatible endpoint, free models by default) writes summaries, answers questions with read-only SQL tools and scores its own forecasts. The controller never depends on it.

## Plumbing

Municipal inlet -> 1.5 HP pump -> flow sensor -> TDS sensor -> T junction. One branch goes up the rising main to the tanks, the other to a sewer drain through a normally-closed drain valve. Probes and flushes use the valve only; the pump and the valve are never on together.

## Hardware

| Part | Role |
|---|---|
| ESP32, pump side (ESPHome, motor.yaml) | TDS sensor, water flow sensor, drain valve relay |
| ESP32, tank side (ESPHome, tank.yaml) | Tank level sensor (distance type, reported as %) |
| Smart plug with power monitoring | Switches the pump, reports watts/amps/volts |
| Home Assistant OS (VM on TrueNAS Scale) | Runs Node-RED, the dashboard and helpers |

## Controller routine (v7.1)

- Controller v7.1 (28 Nov 2026), round the clock (or inside a window set with the Telegram /window command): open the drain valve for 5 s every 15 minutes. Flow on a probe keeps the valve open as a 5-minute flush; if flow stops for 30 s it was pipeline water and probing resumes.
- Once TDS is inside 100-210 ppm and steady for 30 s, the valve closes and the pump runs a 50 s pulse. TDS never in range during a flush: no pump, next flush 15 minutes later.
- Pump pulse: if TDS is in range at 50 s, keep filling; otherwise back to flushes every 15 minutes. Once the water has been good, a weak-flow, dry or system stop goes straight to pump pulses every 30 minutes, and two failed pulses in a row end the supply event.
- Tank 91% is a completed fill: no more pumping that day, but valve-only probes keep recording when the supply ends. A single run is capped at 2 hours, then a 2-minute rest and a new pulse. Learning: probes every 15 minutes round the clock until 2 supply events, 2 fills and 1 completed fill, then the controller learns the supply days and hours (up to 60 minutes between probes on quiet days and at night).
- If the pump-side ESP32 drops off Wi-Fi while filling, the pump keeps running for up to 5 minutes, using the plug power reading as the dry-run check.
- Manual mode from the dashboard pauses the controller and returns to automatic after 1h 30m.

## Node-RED flow (node-red/flows.json)

Everything runs in one tab, Water System, split into labelled sections:

- Unified: SQLite recorder, dashboard values, 6 PM email and the daily supply record.
- Controller: probes, flushes, pump pulses, the ESP32 dropout guard, the event layer (one supply event per day) and the supply window learner.
- Telegram bot: /status, /week, /insights, free chat (owner), owner-only settings (/window, /window off, /tds) applied after /yes, access by /join with owner approval (/users), live updates and group notices.
- AI core, context and tools, diagnostics: model routing with fallbacks, call budget, read-only tools, agent loop, model bench.
- Forecast: AI forecast (shadow, scored) and the 7-day supply forecast (code only, no AI).
- Anomalies and digests.

## Water API (water-api/)

A read-only Node.js and Express app that ran as a local Home Assistant app until Nov 2026 and served a phone dashboard (live, today, history charts) and a JSON API from the controller's SQLite database. It now lives on as a demo. See [water-api/README.md](../water-api/README.md).

## Install

1. ESPHome: copy secrets.yaml.example to secrets.yaml, fill it in, then flash motor.yaml and tank.yaml.
2. Node-RED: import node-red/flows.json and install any missing palette nodes (Home Assistant websocket nodes, node-red-node-sqlite, node-red-contrib-telegrambot, node-red-node-email and the LLM nodes used by the flows).
3. Set your own values: Home Assistant server, entity IDs, Telegram bot token and chat IDs (placeholders 123456789 and -1001234567890), email account, AI endpoint and key (the ai-cfg node).
4. Create the Home Assistant helpers used by the flows: input_boolean.water_manual_control, input_boolean.water_ai_enabled and the input_text.water_* status helpers.

## Versioning

This repository is updated automatically from the live system by a Node-RED Git Sync flow: one pull request per noteworthy change, plus a nightly 11 PM sync that publishes only when the flows changed. See CHANGELOG.md. Keys, tokens, chat IDs, email addresses and private hostnames are redacted before publishing.
