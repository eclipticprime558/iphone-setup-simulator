# iPhone Setup Simulator

An interactive, browser-based simulator that mirrors every screen a user sees when setting up a new iPhone — from the initial Hello screen through iOS configuration, Company Portal sign-in, and Microsoft Intune enrollment. Built as a live reference tool for IT techs supporting remote iPhone setups.

## What It Does

When walking a user through an iPhone setup over the phone or a remote session, it's hard to anticipate every screen without seeing what they see. This tool solves that by letting the tech follow along step-by-step on their own screen — seeing the exact UI, interactive elements, and layout at each stage.

Each step includes a **Tech Notes panel** with:
- What's happening on this screen
- A suggested script to read to the user
- Watch-fors — common problems and how to fix them

## Features

- **30-step guided flow** covering the full setup from Hello → iOS configuration → Company Portal enrollment → app deployment
- **Realistic iPhone mockup** — iPhone 15-style frame with Dynamic Island, hardware buttons, live clock, and proper status bar
- **Fully interactive screens** — tap buttons, select Wi-Fi networks, enter the passcode, choose appearance, tap the Company Portal icon — just like the real device
- **Step sidebar** — jump to any screen instantly by clicking the step list
- **Progress bar** — tracks how far through the setup you are
- **Keyboard navigation** — use ← → arrow keys to move between screens
- **Tech Notes panel** — scripts and watch-fors for every single screen
- **No install required** — single self-contained HTML file, open in any browser

## Setup Flow Covered

| # | Screen | # | Screen |
|---|--------|---|--------|
| 1 | Hello | 16 | Screen Time |
| 2 | Language | 17 | Siri Setup |
| 3 | Country / Region | 18 | Appearance |
| 4 | Quick Start | 19 | Home Screen Layout |
| 5 | Wi-Fi | 20 | Welcome to iPhone |
| 6 | Data & Privacy | 21 | Company Portal on Home Screen |
| 7 | Face ID Setup | 22 | Open Company Portal |
| 8 | Face ID Scan | 23 | Work Email Sign In |
| 9 | Create Passcode | 24 | MFA / Password |
| 10 | Apps & Data | 25 | Allow Device Management |
| 11 | Apple ID Sign In | 26 | Install MDM Profile |
| 12 | Two-Factor Auth | 27 | Enrolling Device |
| 13 | iCloud Settings | 28 | Enrollment Complete |
| 14 | Terms & Conditions | 29 | Apps Populating |
| 15 | Express Settings | 30 | Setup Complete |

## Environment Assumptions

This simulator is built for the following environment:

- **Device management:** Apple Business Manager (ABM) + Microsoft Intune
- **Enrollment method:** Apple Configurator supervised enrollment
- **Company Portal:** Pre-installed automatically via MDM — users do not visit the App Store
- **Identity:** Microsoft 365 / Azure AD work accounts
- **MFA:** Microsoft Authenticator or SMS

If your environment differs (e.g. different MDM, manual enrollment), the Company Portal screens (steps 21–30) can be updated in the `SCREENS` array in `index.html`.

## Usage

1. Open `index.html` in any modern browser
2. Keep it open in a browser tab during the remote setup call
3. Navigate with the **Next / Back** buttons or **← →** arrow keys
4. Click buttons on the iPhone screen to advance interactively
5. Reference the **Tech Notes** panel on the right for scripts and troubleshooting

## Runbook

A companion prompt file (`iphone-setup-runbook-prompt.md`) is included. Paste it into Claude (with your runbook formatting skill) to generate a full printed runbook covering all 30 steps, pre-call checklist, troubleshooting, and escalation paths. The generated runbook references this simulator as a live visual aid.

## Keeping It Up to Date

All screen content lives in the `SCREENS` array near the top of the `<script>` block in `index.html`. Each screen is a self-contained object:

```js
{
  id: 'screen-id',
  name: 'Step Name',          // shown in sidebar
  statusDark: true,           // white or black status bar text
  darkHome: true,             // white or black home indicator
  render() {                  // returns HTML string for the iPhone screen
    return `...`;
  },
  notes: {
    what: 'What is happening on this screen',
    script: '"What to say to the user"',
    tips: [
      { type: 'blue',   text: 'Informational tip' },
      { type: 'orange', text: 'Warning or common problem' },
      { type: 'green',  text: 'Positive / recommended action' },
    ]
  }
}
```

To add a screen: copy any existing object, give it a new `id`, drop it in the right position in the array.  
To update a screen: edit the `render()` function or the `notes` block.  
To reorder: move the object in the array — step numbers update automatically.

## Tech Stack

Vanilla HTML, CSS, and JavaScript. No frameworks, no build step, no dependencies. One file.
