# HoneyPot API

> **Note:** This repository is dedicated to conceptual documentation and project presentation (no source code is hosted here), linked to the live deployment on Render.

**Honey Pot API** is a smart cybersecurity system designed to detect and analyze attacks targeting APIs[cite: 2]. It uses a fake environment to attract attackers, monitor their behavior, and collect attack data for analysis to improve security and threat detection[cite: 2].

🔗 **Live Demo:** https://honeypot-dashboard-s.onrender.com/

---

## Problem Statement
Traditional security measures leave gaps in understanding attacker behavior against APIs:
* **Visibility Gap:** Firewalls block requests without explaining the "how" or "why" behind malicious API traffic.
* **Operational Risk:** Studying live attacks on production systems is dangerous and can lead to data breaches.
* **Data Scarcity:** High-quality, structured attack data is scarce for training AI-based defensive models[cite: 3].

---

## Objectives & Key Contributions
* **Secure Attack Capture:** Isolated environment to safely log malicious API traffic without risking production.
* **Intelligent Analysis:** AI-driven classification of attack types and severity assessment.
* **Advanced Visualization:** Real-time dashboard for monitoring attack patterns and statistics.
* **Proactive Defense:** Actionable intelligence that turns raw malicious traffic into structured security insights[cite: 4].

---

## Architecture & Workflow
Built with an incremental and iterative model across three phases—**Lure & Capture**, **Intel & Brain**, and **Presentation**[cite: 8]—the system follows a three-layer design:
* **Presentation Layer:** React-based dashboard for real-time monitoring, alerts, attack details (payloads, headers, attacker info, timeline), settings, and embedded help.
* **Application Layer:** Flask API handling core logic, AI/NLP classification, threat intelligence enrichment, and attack-chain modeling.
* **Data Layer:** SQLite storage for attack payloads and reputation data, indexed on `attacker_ip`, `timestamp`, `attack_type`, and `kill_chain_stage`[cite: 7, 8, 9].

---

## Survey & Comparative Context
* **User Survey (25 responses):** 76% rated collected data accuracy as very important, 96% wanted breach alerts, and 64% flagged setup difficulty as an expected challenge.
* **Positioning:** Unlike Cowrie (SSH/Telnet), T-Pot (broad multi-sensor telemetry), and Dionaea (malware capture), Honey Pot API focuses specifically on API endpoint abuse, payload logging, AI/NLP classification, kill-chain mapping, and analyst-facing dashboards[cite: 10, 11].

---

## Future Work
* **Real-time Blocking:** Automated firewall rules to block identified malicious IPs immediately.
* **Advanced AI Models:** Deep learning and behavioral analysis for stronger classification accuracy.
* **Scalability:** Distributed cloud deployment for broader threat telemetry[cite: 12].

---

## Project Info
* **Course:** Graduation Project II — Honey Pot API
* **Institution:** University of Hail, College of Computer Science & Engineering, Department of Information Security[cite: 1]
