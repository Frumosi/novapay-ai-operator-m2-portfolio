# novapay-ai-operator-m2-portfolio


# NovaPay — AI-Agent-Driven Reporting Skills & Bank Reconciliation

**Role:** AI Operator · an AI operator engagement for a fintech scenario, without code

<img width="1920" height="1080" alt="solution architecture" src="https://github.com/user-attachments/assets/f7d4c20a-8281-47e8-8f6c-885d935e3d4c" />


## The request
The COO in the scenario, Maya Torres: "Every Monday the report looks different, depending on who makes it." The CFO,
Rachel Kim: "The bank and our books don't agree."

## What the AI agents did (and what I did)
- An agent compared two old weekly reports and listed why they differed; I wrote the COO's rules into `CLAUDE.md`.
- The `weekly-report` skill ran twice, in two sessions: the same six sections in the same order.
- I built `/client-proposal` from a proposal that worked (see `SKILL.md`) and reused it for a second merchant.
- A browser agent opened the bank portal; I typed the password and the code. It reconciled the statement with the
  payouts: [2] differences, [$4,870], both values and both sources, prepared for the CFO without picking a side.
- My part: [what you reviewed, fixed and decided].

## Evidence
<img width="1243" height="597" alt="SAME SHAPE no" src="https://github.com/user-attachments/assets/f96aeb04-abbf-41c5-96cf-b47d2b161eb9" />

<img width="1223" height="584" alt="SAME SHAPE yes" src="https://github.com/user-attachments/assets/d0913136-9e5a-4571-bd0b-af341df60a57" />

<img width="1243" height="601" alt="weekly report" src="https://github.com/user-attachments/assets/266af585-68b4-4bec-b9a2-a38e8debe77b" />

<img width="1232" height="596" alt="client-proposal skill" src="https://github.com/user-attachments/assets/0d31952d-024c-4f55-9357-0aee44a61c4f" />

<img width="1235" height="600" alt="proposal copper kettle" src="https://github.com/user-attachments/assets/756f877f-40f2-415f-952c-bd119c1daffc" />

<img width="1234" height="594" alt="proposal summit trail" src="https://github.com/user-attachments/assets/5a1c3833-64c5-4f5e-9882-9504dc68170f" />

<img width="2000" height="966" alt="human-step-covered" src="https://github.com/user-attachments/assets/4b701789-7a68-48a2-8577-9fa343c295bf" />

<img width="1687" height="639" alt="reconciliation-2026-w46 E5" src="https://github.com/user-attachments/assets/6dbc42df-e449-4876-a874-3b95e79e51bc" />

<img width="1242" height="598" alt="briefings message-to-rachel md E6" src="https://github.com/user-attachments/assets/307dd71b-aba2-4a71-a37b-40fb5f59b9b9" />


## What I learned
- Building this taught me that AI agents make good work repeatable, but only when someone defines what "good" means first. Once the report rules were written down, two separate sessions produced the same structure, and a proposal that had already worked became a skill I could reuse for a second merchant. The bank reconciliation showed me the limit: the agent could find the differences and show both values with their sources, but deciding which one was right belonged to the CFO. I also kept the sensitive steps for myself, typing the password and the code by hand. Agents can prepare the work, but a person still has to be accountable for it.

---
Kolotcholoman Youssef Kone · https://www.linkedin.com/in/kolotcholomanyoussefkone/

Built hands-on during the AI Agents Bootcamp (The Cloud Bootcamp).
