# Nasar Flow hub

Shared home for everything that applies to BOTH Nasar Flow apps. Day-to-day building happens in the platform repos; this repo is for cross-platform planning, research and brand rules.

## The repos (sibling folders under `C:\Users\aarif\Claude MCP\`)
- `MultilingualWhisper` - iOS app (github.com/aarif86/MultilingualWhisper)
- `NasarFlowAndroid` - Android app (github.com/aarif86/NasarFlowAndroid)
- `nasarflow-site` - website flow.nasar.sg (not yet under git; has a secrets.json that must stay ignored)

## Rules that apply everywhere
- Offline and on-device is the product promise. Never add a feature that sends audio or transcripts off the phone.
- Never rewrite the user's dialect (lah/leh/lor stay). Raw output is always retrievable.
- Show a mockup and get approval before visual changes; verify builds against real evidence (CI logs, App Store Connect), never assume.
- Be honest in status reports about what is verified vs. unverified on a real device.

## Where things are
- `brand/BRAND.md` - palette, fonts, contrast rules.
- `docs/` - research and roadmap. The competitor KB and DICTATION-PLAYBOOK.md still live in the iOS repo under `docs/`; move them here when convenient.
- Status page: https://claude.ai/code/artifact/b94d28b1-81e7-4d6b-a11d-3ff0e3aeac18
- Testing guide (update with EVERY iOS release): https://claude.ai/code/artifact/821b30c9-ab3f-4f67-b98f-15af6230076f
