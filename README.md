# Suroksha AI
🔗 **Live demo:** [Try Suroksha AI](https://hhjoti0620-suroksha-ai-demo.static.hf.space)

**Suroksha AI : An AI-based digital support and referral pathway for women facing technology-facilitated gender-based violence (TFGBV) in Bangladesh.**

In Bangladesh, only 4.6% of TFGBV survivors approach the police. Many fear stigma and family blame, share a phone with relatives, and cannot tell which helplines are real. Suroksha AI is a privacy-first prototype that helps a survivor get guidance, understand how urgent her situation is, and reach a verified responder, without leaving a trace on the device.

## What the prototype does

| Feature | What it does |
|---|---|
| **Safety shell** | Covert Mode disguises the app as a weather and study-notes page. A dummy PIN shows the decoy, the real PIN unlocks the app, and pressing ESC twice triggers Quick Exit and clears session memory. |
| **Multilingual triage assistant** | Understands Bangla, English, and Banglish. It gives trauma-informed, step-by-step guidance and refuses unsafe requests, such as medical prescriptions or fake legal notices, and points to licensed help instead. |
| **20-indicator safety matrix** | A fixed checklist across four domains: physical and self-harm danger, digital extortion, device and account compromise, and coercion and stigma. Unanswered items count as uncertainty, never as "safe". Any Priority-1 indicator immediately raises a red alert with 999 and 109. |
| **Verified directory and consent-gated referral** | Each agency card shows who verified it, the verification date, hours, and whether it offers anonymous support. Unconfirmed organisations stay sandboxed. A survivor can keep her name and phone off and share only her district and incident type. |
| **Group advisory and provider desk** | Separate anti-doxxing guidance for targeted survivors, at-risk users, and bystanders. Responders see only the fields the survivor consented to, with live case status (Received, Under Review, Connected). |

## Run it

It is a single static file with no build step and no backend.

1. Download `suroksha_ai_digital_support_referral_platform.html`.
2. Open it in any modern browser. An internet connection is needed once, to load Tailwind CSS and Google Fonts from their CDNs.

**Demo PINs:** real PIN `2468`, dummy PIN `0000`.

### Quick demo path

1. In the **Triage** tab, run one of the sample scenarios or type your own message. Try the Banglish message `amar private photo edit kore telegram group e viral korar threat dicche`.
2. Open the **Assessment** tab and set `IND-01` to Yes to see the Priority-1 alert.
3. In **Referrals**, open an agency and walk through the consent screen.
4. In **Provider** view, change a case status.
5. Press **ESC twice** to trigger Quick Exit.

## Privacy approach

- Nothing is written to `localStorage`, cookies, or any server. Chat messages and matrix answers live only in temporary session memory.
- Quick Exit clears that memory and shows a neutral screen.
- It does **not** claim to erase ISP records or the browser history kept by the device.

## Prototype limits

This is a demo built to show the concept and the user flow, not a production system.

- **Triage is rule-based.** Keyword rules stand in for the NLP and retrieval pipeline. Intent labels, confidence percentages, and cited sources are scripted examples, not live model output.
- **OTP, bot check, and referral submission are simulated.** No message leaves the browser.
- **Provider tickets are sample data.** The directory entries and their verification dates are illustrative and must be re-verified with each agency before any real deployment.
- **Not a substitute for emergency services.** In immediate danger, call **999** or **109**.

## Built with

HTML, vanilla JavaScript, Tailwind CSS (CDN), and Google Fonts (Inter, JetBrains Mono, Noto Sans Bengali).

## Full documentation

📄 [Read the full project report (PDF)](docs/Suroksha_AI_Hackathon_Report.pdf)

The report has the complete feature walkthrough, demo screenshots, and the audited helpline matrix.
