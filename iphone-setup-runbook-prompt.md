Create a technician runbook titled **"Remote iPhone Setup — Technician Guide"** for Varay IT staff who are walking end users through a new iPhone setup over the phone or remote session. The device is supervised via Apple Business Manager (ABM) and enrolled in Microsoft Intune using Apple Configurator. Company Portal is pre-installed on the device automatically — users do not visit the App Store.

Write the runbook from the technician's perspective. Include a script suggestion (what to say to the user) and a watch-for section (common problems and fixes) at each major step. Do not include end-user instructions — this is strictly a tech reference.

Varay techs also have access to an internal iPhone Setup Simulator tool (a local HTML file opened in any browser) that mirrors every screen the user sees in real time — from the Hello screen through iOS setup, Company Portal sign-in, Intune enrollment, and app deployment. The simulator shows 30 steps with matching tech notes, scripts, and watch-fors on a side panel, and can be navigated by clicking on-screen buttons just like the real device. Reference this simulator in the runbook as the primary visual aid techs should have open during a remote setup call. Mention it in the Overview and wherever it is especially useful (e.g. Face ID, passcode, Company Portal enrollment screens).

---

## Sections to include

### 1. Overview
Brief description of the remote setup process, tools involved (ABM, Intune, Apple Configurator, Microsoft 365), and estimated time to complete (30–60 minutes).

### 2. Pre-Setup Checklist
Things the tech must verify before starting the call:
- iPhone Setup Simulator is open in a browser tab (use as a live visual reference throughout the call)
- Device is enrolled and showing in Apple Business Manager
- Device is assigned to the correct Intune enrollment profile
- User's Azure AD / Microsoft 365 account exists and is active
- User's Apple ID is known or needs to be created
- User has access to their phone number for 2FA
- Device is charged and connected to Wi-Fi
- Tech has the user's work email address ready

### 3. iOS Setup Steps
Walk through each screen in order. For each step include: what the user sees, what to tell them, and what to watch for.

Steps to cover:
1. Hello screen — swipe up to begin
2. Language selection — confirm English
3. Country / Region — confirm United States
4. Quick Start — choose "Set Up Without Another Device"
5. Wi-Fi — connect to home or office network
6. Data & Privacy — tap Continue
7. Face ID setup — two full circle scans
8. Create Passcode — 6-digit, advise against simple codes
9. Apps & Data — "Don't Transfer Apps & Data" for new device, or "Restore from iCloud Backup" if applicable
10. Apple ID sign in — work through authentication
11. Two-Factor Authentication — 6-digit SMS or Authenticator code
12. iCloud setup — enable, emphasize backup and Find My
13. Terms & Conditions — tap Agree
14. Express Settings — continue with defaults
15. Screen Time — skip for now unless it's a managed/child device
16. Siri — set up or skip
17. Appearance — Light or Dark, user's preference
18. Home Screen layout — Keep Current Layout recommended
19. Welcome to iPhone — tap Get Started

### 4. Company Portal Enrollment
Steps after iOS setup is complete. Device is ABM supervised so Company Portal is already on the home screen.

Steps to cover:
1. Locate Company Portal on home screen — blue building icon, may have a red badge
2. Open Company Portal — tap Sign In
3. Microsoft sign-in page — enter work email (name@varay.com format)
4. Enter work account password — note first-time users may be forced to change it
5. Multi-Factor Authentication — approve via Microsoft Authenticator or SMS code
6. Allow Device Management prompt — user must tap Allow (required)
7. Install Management Profile — iOS native prompt, user taps Install twice, may require device passcode
8. Enrollment progress — "Setting Up Your Device" screen, automatic, wait 1–2 minutes
9. Enrollment complete — green checkmark, apps begin deploying silently

### 5. App Deployment Verification
After enrollment, confirm work apps are downloading:
- Outlook
- Microsoft Teams
- OneDrive
- SharePoint
- Microsoft Authenticator
- Any other org-required apps

Note: apps show a circular download ring on the home screen. Do not tap them while downloading.

### 6. Post-Setup Verification Checklist
Steps to complete before ending the call:
- [ ] User can unlock with Face ID and passcode
- [ ] Company Portal shows device as compliant
- [ ] Outlook opens and user can sign in with work account
- [ ] Teams opens and loads correctly
- [ ] Find My iPhone is enabled (Settings > [Name] > Find My)
- [ ] iCloud Backup is enabled (Settings > [Name] > iCloud > iCloud Backup)
- [ ] User knows their Apple ID email and passcode

### 7. Common Issues & Fixes
Include a troubleshooting table or list covering:

**iOS Setup Issues**
- Device stuck on Hello screen (force restart steps)
- Wi-Fi network not visible
- Apple ID password forgotten (iforgot.apple.com)
- Two-factor code not arriving
- Apple ID locked after too many attempts
- Face ID fails to scan

**Company Portal / Enrollment Issues**
- Company Portal not on home screen (re-check ABM/Intune assignment)
- Company Portal shows loading spinner and won't open (wait for push, or re-push from Intune)
- Sign-in fails with "account not found" (verify Azure AD account exists)
- MFA code expired (resend, codes expire in ~10 minutes)
- "Allow Device Management" prompt not appearing (force-close and reopen Company Portal)
- Profile installation fails with error (check internet, retry from Company Portal > tap device > Check Status)
- Device shows "Not Compliant" in Intune after enrollment (check minimum OS version policy)

**Post-Enrollment Issues**
- Work apps not downloading (confirm Wi-Fi active, tap portal device > Check Status to force sync)
- App download frozen (tap and hold icon > Prioritize Download)
- Outlook won't sign in after install (first-time conditional access may require re-auth — normal)

### 8. Escalation Path
When to escalate and to whom:
- Apple ID account recovery beyond iforgot.apple.com → Apple Support
- Azure AD account issues or locked accounts → Microsoft 365 admin
- Intune enrollment errors persisting after retry → Intune / Endpoint Management admin
- ABM device not enrolling → check ABM MDM server assignment

---

Keep the tone professional and concise. Each step should be scannable — a tech should be able to follow this on a live call without searching for information. Use the word "user" to refer to the end user and "tech" for the person running the runbook.
