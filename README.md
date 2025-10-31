### Trusted Loan Network PH

### Technology Stack
Frontend Framework: React.js
- Page Builder: Frappe Builder
 
Backend Framework:Frappe Framework 
- Language: Python
 
Realtime Cloud database: MariaDB
- Cache Layer: Redis
 
Prebuilt Open Source solutions:
- Frappe CRM  
- Frappe Insights 
- Frappe Drive 
- Frappe Builder 
 
Frontend/Backend Communication: 
- REST API and WebSocket
 
Hosted services:
- Local: Frappe Bench CLI
- Cloud: Frappe Cloud

### Github APC-SoCIT project repository URL Link
https://github.com/APC-SoCIT/APC_2025_2026_T1_MI231_G03-Trusted-Loan-Network
### Openproject Team Site URL Link
https://openproject2025.apc.edu.ph/projects/apc-2025-2026-t1-mi231-g03-fourtune-trusted-loan-network/
### Cloud hosted site URL Link
https://tln-ph.s.frappe.cloud/app/frappe-crm

### Installation
You can install this app using the [bench](https://github.com/frappe/bench) CLI:

```bash
cd $PATH_TO_YOUR_BENCH
bench get-app $URL_OF_THIS_REPO --branch main
bench install-app tln_ph
```

### Contributing

This app uses `pre-commit` for code formatting and linting. Please [install pre-commit](https://pre-commit.com/#installation) and enable it for this repository:

```bash
cd apps/tln_ph
pre-commit install
```

Pre-commit is configured to use the following tools for checking and formatting your code:

- ruff
- eslint
- prettier
- pyupgrade
### CI

This app can use GitHub Actions for CI. The following workflows are configured:

- CI: Installs this app and runs unit tests on every push to `develop` branch.
- Linters: Runs [Frappe Semgrep Rules](https://github.com/frappe/semgrep-rules) and [pip-audit](https://pypi.org/project/pip-audit/) on every pull request.


### License
