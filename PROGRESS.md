🛡️ Vernacular FraudShield AI — Autonomous Fraud-Detection Agent

A real-time, vernacular AI agent that verifies text, screenshots, and audio instantly — perceives digital-fraud risk, reasons about it, explains it in simple local language, and acts by guiding victims directly to cybercrime reporting (1930) before damage occurs.

📋 Table of Contents
Problem Statement
Agent Overview
How the Agent Works: Perceive → Reason → Explain → Act
Key Capabilities
Supported Modalities
Supported Languages
Tech Stack
Installation
Usage
Acting on Fraud: 1930 Reporting
Roadmap
Contributing
License
Disclaimer
🚨 Problem Statement

Digital fraud in India has evolved beyond simple spam calls into multimodal social engineering attacks — including:

Fake UPI payment screenshots used to trick victims into "returning" money
"Digital Arrest" voice calls where scammers impersonate police or officials
Phishing links disguised as legitimate bank or government messages
Urgent KYC messages pressuring users to share OTPs or personal details

Existing tools are fragmented and reactive:

Caller ID apps only flag already-reported numbers
Link scanners require technical knowledge and ignore images and audio
Reporting portals help only after the money is lost
Warnings are typically in technical English, leaving everyday citizens, parents, and senior citizens vulnerable in moments of panic

There is an urgent need for a single, real-time, vernacular AI agent that verifies content instantly, explains the risk in simple local language, and guides the victim directly to cybercrime reporting before damage occurs.

🤖 Agent Overview

Vernacular FraudShield AI is an autonomous AI agent built around a continuous Perceive → Reason → Explain → Act loop. It is not a passive scanner — it actively gathers input, reasons about fraud risk, communicates findings in the user's own language, and initiates protective action.

Agent Phase	What It Does	Outcome
Perceive	Ingests text, screenshots, and audio; runs local heuristics and multimodal analysis	Raw input converted into analyzable signals
Reason	Fuses signals across modalities into a risk score (Low / Medium / High / Critical) with plain-language reasoning	A verdict on whether the content is fraudulent
Explain	Renders the verdict and reasoning in the user's selected vernacular language (Hindi, Bengali, Tamil, Telugu, Marathi, Gujarati, Kannada, Malayalam, Punjabi, English)	Simple, non-technical explanation any citizen can understand
Act	Offers one-tap dialing to 1930 (National Cyber Crime Helpline), guided links to cybercrime.gov.in, and pre-filled complaint templates	The victim reports before financial loss occurs

Goal: Detect fraud before money is lost, in a language every Indian citizen understands, and act on it immediately.

🧩 How the Agent Works: Perceive → Reason → Explain → Act
text
User Input (Text / Screenshot / Audio)
        │
        ▼
┌─────────────────────┐
│   PERCEIVE          │  ← Agent ingests multimodal input;
│   Perception Module │     local heuristics + cloud analysis
└─────────────────────┘
        │
        ▼
┌─────────────────────┐
│   REASON            │  ← Agent fuses signals into a risk
│   Reasoning Engine  │     score: Low / Medium / High / Critical
└─────────────────────┘
        │
        ▼
┌─────────────────────┐
│   EXPLAIN           │  ← Agent explains verdict in simple
│   Vernacular Explainer│   local language (Hindi, Tamil, etc.)
└─────────────────────┘
        │
        ▼
┌─────────────────────┐
│   ACT               │  ← Agent offers 1930 call, complaint
│   Action Module     │     link, pre-filled reporting template
└─────────────────────┘
🔑 Key Capabilities
Capability	Description
Multimodal Perception	Analyzes text messages, screenshots (UPI, KYC, fake alerts), and audio clips (voice calls) in real time
Autonomous Reasoning	Fuses text, image, and audio signals into a single color-coded risk score with plain-language reasoning
Vernacular Explanation	Delivers risk assessment and safety guidance in simple Hindi, Bengali, Tamil, Telugu, Marathi, Gujarati, Kannada, Malayalam, Punjabi, and English
Social-Engineering Detection	Identifies UPI scams, "Digital Arrest" calls, phishing links, and urgent KYC fraud patterns
Agentic Action	One-tap reporting flow to the National Cyber Crime Helpline (1930) with guided steps and pre-filled templates
Offline-First Design	Lightweight client-side heuristics work even on weak or intermittent connectivity
Privacy by Design	Media is processed locally where possible; no sensitive OTPs or personal data are stored
📱 Supported Modalities
Text — SMS, WhatsApp messages, emails, social media DMs
Screenshots / Images — Fake UPI payment proofs, KYC alerts, phishing pages
Audio — Recorded "Digital Arrest" or scam voice calls
🌍 Supported Languages

English, Hindi, Bengali, Tamil, Telugu, Marathi, Gujarati, Kannada, Malayalam, Punjabi (roadmap: additional Indian regional languages).

🛠️ Tech Stack
AI/LLM (Agent Brain): Multimodal fraud-detection model with vernacular instruction tuning; Perceive → Reason → Explain → Act agent loop
Perception Module: OCR (text from screenshots), ASR (audio transcription), local heuristics
Reasoning Engine: Risk fusion across modalities; Low / Medium / High / Critical scoring
Vernacular Explainer: IndicT5 / LLM with vernacular instruction tuning + localized template system
Action Module: tel:1930 deep link; cybercrime.gov.in web-form integration; pre-filled complaint templates
Frontend: Mobile-friendly web / PWA interface
Platform: Android / iOS / Web (planned)
⚡ Installation
bash
# Clone the repository
git clone https://github.com/your-org/vernacular-fraudshield-ai.git
cd vernacular-fraudshield-ai
# Install dependencies
pip install -r requirements.txt    # Python backend (agent services)
# or
npm install                        # Node.js frontend (if applicable)
# Run the agent
python app.py                      # or npm start

Replace your-org with the actual repository owner. Detailed setup instructions will be added as the project matures.

🖥️ Usage
Perceive: Paste a suspicious message or link, upload a screenshot, or play/record an audio call.
Reason: The agent analyzes the input and computes a risk score (Low / Medium / High / Critical).
Explain: Receive an instant vernacular-language explanation of why the content may be fraud.
Act: Follow the guided steps to report to 1930 if the content is suspicious.
📞 Acting on Fraud: 1930 Reporting

If the agent detects Medium / High / Critical risk:

Call 1930 (National Cyber Crime Helpline) immediately via the one-tap shortcut.
File a complaint at cybercrime.gov.in.
Preserve screenshots, call recordings, and message logs as evidence.
Inform your bank to block or freeze affected accounts/UPI handles.

Vernacular FraudShield AI provides direct shortcuts and pre-filled reporting templates to speed up this process.

🗺️ Roadmap
Phase	Agent Capability	Timeline
MVP	Text-only agent: Perceive → Reason → Explain → Act with 1930 shortcut	Q2 2027
Beta	Image + audio perception added to the agent loop	Q3 2027
GA	Full multimodal agent + offline mode + mobile apps	Q4 2027
 Multimodal fraud detection (text + image + audio)
 Vernacular explanations in 10+ Indian languages
 Direct 1930 reporting integration
 Offline mode for low-connectivity areas
 Community-sourced scam pattern database
 Mobile apps (Android & iOS)
🤝 Contributing

Contributions are welcome! Please read our contributing guidelines (to be added) before submitting pull requests. Areas where help is needed:

Dataset collection for Indian fraud patterns (agent training/evaluation)
Vernacular language support and translation for the Explainer module
Mobile app development
Integration with 1930 / cybercrime.gov.in APIs (Action module)
Agent loop optimization (latency, accuracy, false positives)
📄 License

This project is licensed under the MIT License — see LICENSE for details.

⚠️ Disclaimer

Vernacular FraudShield AI is an assistive AI agent and does not replace official cybercrime authorities or law enforcement. Always verify critical financial decisions with your bank and report suspected fraud to 1930 or your nearest cybercrime cell. The maintainers are not liable for any financial loss or decisions made based on this agent's output.

Built with ❤️ to protect everyday Indian citizens from digital fraud.
