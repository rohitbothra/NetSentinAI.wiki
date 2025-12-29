# Welcome to NetGuard Agents

**NetGuard Agents** is an open-source Multi-Agent System (MAS) designed to automate Tier-1 network security triage. By leveraging **Google Gemini 1.5**, this project introduces a novel approach to security operations: **Multi-Modal Forensics**.

Unlike traditional scripts that only parse text logs, NetGuard can "see" your network diagrams and "read" your packet captures simultaneously, allowing it to correlate physical infrastructure issues with traffic anomalies.

## 🌟 Key Features

* **Multi-Agent Orchestration:** A team of three specialized AI agents (Forensics, Topology, and Orchestrator) collaborating to solve complex tasks.
* **Multi-Modal Analysis:** Combines Computer Vision (for network maps) with Data Analysis (for PCAP files).
* **Agentic Tool Use:** Agents autonomously execute Python code (using `Scapy`) to gather evidence, rather than just Hallucinating answers.
* **Zero-Framework Logic:** Built purely on the `google-genai` SDK, demonstrating deep understanding of LLM architecture without relying on heavy abstractions like LangChain.

## 🚀 Quick Links
* [[System Architecture]] - Understand how the agents think.
* [[Installation Guide]] - Get the system running on your machine.
* [[Usage & Examples]] - Learn how to run an investigation.
