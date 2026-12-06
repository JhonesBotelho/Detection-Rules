# Detection Rules

A curated collection of detection rules and playbooks for threat detection engineering.

This repository aims to share practical knowledge on building, documenting, and operationalizing detection logic. Each rule follows a consistent structure: a YAML detection rule paired with a playbook that explains the use case, maps it to MITRE ATT&CK, lists false positive scenarios, and provides investigation questions and containment actions.

## Purpose

- Share real-world detection rules across different vendors and data sources.
- Standardize how detection logic is documented and operationalized.
- Bridge the gap between detection engineering and incident response.
- Provide a reference for blue teams building or improving their detection coverage.

## Repository Structure

Detection-Rules/

├── Initial Access/

│ ├── okta/

│ │ └── multiple-admin-console-attempts-followed-by-success.md

│ ├── aws/

│ ├── Windows/

│ ├── Linux/

│ └── ...

├── Execution/

├── Persistence/

├── Privilege Escalation/

├── .../

├── templates/

│ └── rule-template.md

├── README.md

└── LICENSE
