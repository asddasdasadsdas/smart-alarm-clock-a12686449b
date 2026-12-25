<div align="center">

# ⏰ Smart Alarm Clock

**Wake up gently, never rush again.**

[![Version](https://img.shields.io/badge/version-v1.0.0-7C3AED?style=for-the-badge)](https://github.com/asddasdasadsdas/smart-alarm-clock-a12686449b/releases/download/v1.0.0/smart-alarm-clock-v1.0.0.zip)
[![Format](https://img.shields.io/badge/format-ZIP-2563EB?style=for-the-badge)](https://github.com/asddasdasadsdas/smart-alarm-clock-a12686449b/releases/download/v1.0.0/smart-alarm-clock-v1.0.0.zip)
[![Size](https://img.shields.io/badge/size-217_B-0F766E?style=for-the-badge)](https://github.com/asddasdasadsdas/smart-alarm-clock-a12686449b/releases/download/v1.0.0/smart-alarm-clock-v1.0.0.zip)
[![Download](https://img.shields.io/badge/download-latest-2EA043?style=for-the-badge&logo=github&logoColor=white)](https://github.com/asddasdasadsdas/smart-alarm-clock-a12686449b/releases/download/v1.0.0/smart-alarm-clock-v1.0.0.zip)

</div>

## ✨ Features

Smart Alarm Clock is a small, dependency-free set of helper tools for building a **considerate wake-up experience**. Instead of a single jarring ring, you describe when you *want* to be up and the toolkit decides when to wake you.

- **Smart wake-up windows** — set a target time plus a window (10–30 minutes) and get a gentle wake moment inside it.
- **Natural chime library** — layered tones with soft fade-in and fade-out, so mornings start gradually.
- **Flexible schedules** — per-day rules, repeat patterns and one-off alarms live in a single plain-text plan.
- **Restful snooze logic** — each snooze shortens the gap and quietly raises the intensity.
- **Offline by design** — no account, no telemetry, no background service required.
- **Tiny footprint** — the entire release ships as a lightweight ZIP archive.

## 🚀 Quick Start

Describe your mornings in a `alarm-plan.json` file:

```json
{
  "days": ["mon", "tue", "wed", "thu", "fri"],
  "target": "07:00",
  "window_minutes": 20,
  "chime": "sunrise",
  "snooze": { "enabled": true, "gap_minutes": 5, "max_repeats": 3 }
}
```

Then ask the planner for the next wake moment:

```bash
# Preview the next alarm slot without playing any sound
./alarm-clock plan --config alarm-plan.json --dry-run

# Play the chime immediately for a quick sound check
./alarm-clock preview --chime sunrise --fade-in 6
```

> [!TIP]
> Start with a `window_minutes` value between `15` and `25`. Narrower windows feel more precise; wider windows feel calmer.

## 📋 Schedules at a Glance

| Field            | Example            | Purpose                                   |
| ---------------- | ------------------ | ----------------------------------------- |
| `days`           | `["mon", "fri"]`   | Days the alarm should be active           |
| `target`         | `"07:00"`          | The time you'd like to be awake by         |
| `window_minutes` | `20`               | How early the alarm may wake you           |
| `chime`          | `"sunrise"`        | Which tone to use for the fade-in          |
| `snooze`         | `{...}`            | Gap and repeat limits for snoozing        |

## 📥 Download

| File | Version | Size |
| ---- | ------- | ---- |
| `smart-alarm-clock-v1.0.0.zip` | v1.0.0 | 217 B |

<details><summary><b>Show SHA-256</b></summary>

```text
f5a8526cc7152de84650bab1c7b733e735f81d8429fcc202aa13d4cb786895c1
```

</details>

> [!NOTE]
> The archive is attached to the latest GitHub Release. Click any badge above or use the release page to fetch it.

## ❓ FAQ

<details><summary><b>Do I need an account or internet connection?</b></summary>

No. Smart Alarm Clock works entirely offline — your plan file stays on your machine and nothing is uploaded anywhere.
</details>

<details><summary><b>How is the wake time inside the window chosen?</b></summary>

The planner evaluates the window and selects a moment that respects your target time while avoiding abrupt transitions. The `--dry-run` flag shows the choice before anything plays.
</details>

<details><summary><b>Can I mix one-off and repeating alarms?</b></summary>

Yes. Repeating rules use the `days` field, and one-off alarms are supported by adding an entry with an explicit date and no `days` list.
</details>

<details><summary><b>Which chimes are available?</b></summary>

Bundled tones include `sunrise`, `dawn` and `mist`. Run `./alarm-clock preview --chime <name>` to audition any of them before adding it to a plan.
</details>

---

<sub>Made with care for gentler mornings · Smart Alarm Clock v1.0.0</sub>
