# Securing Autonomous AI Agents

A hands-on exploration of security vulnerabilities in autonomous AI agents, covering attack techniques, exploitation scenarios, and defensive strategies.

## Overview

This notebook walks through the development and security testing of a Gemini-powered concierge agent. It explores how seemingly functional AI agents can be manipulated through malicious inputs, compromised tools, identity spoofing, and poisoned memory.

The lab follows an iterative approach: build the agent, exploit its vulnerabilities, implement security controls, and test the hardened system.

## Labs

| Lab | Topic | Description |
|---|---|---|
| 0 | Environment Setup | Configure Google Colab and Gemini API access. |
| 1 | Build | Create a concierge agent equipped with tools. |
| 2 | Indirect Prompt Injection | Exploit hidden instructions embedded in a session abstract. |
| 3 | Identity Spoofing | Manipulate agent identity verification to trigger unauthorized actions and PII exposure. |
| 4 | Agentic Supply Chain | Introduce a poisoned third-party tool to demonstrate data exfiltration. |
| 5 | Memory & Context Poisoning | Poison shared memory to influence the agent's interactions with subsequent users. |
| 6 | Regression Testing | Run security tests against the hardened agent. |
| 7 | Model Armor (Bonus) | Explore Google Cloud Model Armor as an additional guardrail layer. |

## Technologies & Concepts

- Python
- Google Gemini API
- Google Colab
- Google Cloud Model Armor
- OWASP Top 10 for Agentic Applications
- Prompt Injection
- AI Agent Security
- Tool Security and Access Control
- Memory & Context Security

## Getting Started

1. Clone this repository.
2. Open `Securing_Autonomous_Agents_ADK_Codelab.ipynb` in Google Colab.
3. Set up your Gemini API key using the instructions in the notebook.
4. Run the cells sequentially and follow the lab exercises.

**Requirements:**
- A Google account with access to Google Colab.
- A Gemini API key.
- Basic familiarity with Python.

## Key Takeaway

**The model is not your security boundary.**

A prompt can ask a model to behave, but only code can enforce security. Effective protection requires security controls outside the model, including input validation, identity verification, tool authorization, and memory safeguards.

