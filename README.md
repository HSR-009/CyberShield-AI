
# CyberShield AI — Scam & Fraud Risk Analyzer

## Overview

CyberShield AI is an experimental cybersecurity web application developed for a Google Developer Groups (GDG) event to explore digital fraud detection and security awareness.

The objective was to understand how suspicious messages, phishing attempts, and social engineering patterns could be identified through automated text analysis and risk scoring.

The project represents an early-stage proof of concept rather than a complete fraud detection solution. The current implementation uses a rule-based detection engine. AI/ML integration was not implemented.

## Features

- Rule-based scam and fraud detection
- Keyword and contextual pattern analysis
- Risk scoring based on predefined security indicators
- Detection of common phishing and social engineering patterns
- Security recommendations based on calculated risk levels
- JWT-based authentication
- Password hashing using bcrypt
- Guest access for demonstration
- Per-user analysis history containing timestamps, categories, and risk scores

## Tech Stack

| Component | Technology |
|-----------|------------|
| Frontend | HTML, CSS, JavaScript |
| Backend | Node.js, Express.js |
| Authentication | JWT, bcrypt |
| Data Storage | Local JSON and log files |
| Detection Engine | Rule-based JavaScript logic |
| Deployment | Render |

## How It Works

1. The user submits a potentially suspicious message.
2. The detection engine checks for predefined keywords and combinations of security indicators.
3. A heuristic risk score is calculated.
4. The application displays the detected category, risk score, and suggested precautions.
5. Analysis metadata is recorded in the user's history.

## Installation and Usage

Clone the repository:

```bash
git clone https://github.com/HSR-009/CyberShield-AI.git
cd CyberShield-AI
```

Install dependencies:

```bash
npm install
```

Configure a strong JWT secret as an environment variable.

Linux/macOS:

```bash
export JWT_SECRET="replace-with-a-strong-random-secret"
```

Windows PowerShell:

```powershell
$env:JWT_SECRET="replace-with-a-strong-random-secret"
```

Start the application:

```bash
npm start
```

Open the application at:

http://localhost:3000

## Live Demo

https://cybershield-ai-c47m.onrender.com/

## Learning Outcomes

- Understanding common phishing and social engineering patterns
- Translating security indicators into rule-based detection logic
- Developing a full-stack web application
- Implementing authentication and protected API endpoints
- Working with backend logging and user-specific data
- Deploying a web application on a cloud platform
- Understanding the limitations of heuristic security detection

## Limitations

- Detection relies on predefined keywords and conditional rules.
- No trained AI or machine learning model is implemented.
- Detection performance has not been formally evaluated against a labelled dataset.
- False positives and false negatives are possible.
- Local file-based storage is intended for prototype use.
- Risk scores are heuristic estimates, not verified probabilities of fraud.
- The application should not be relied upon for real-world security decisions.

## Project Status

**Experimental Prototype — Learning and Event Project**

This repository preserves the implementation developed during an early exploration of automated fraud detection and full-stack cybersecurity development.

It is maintained as a record of practical learning and experimentation, rather than an actively developed or production-ready security product.
