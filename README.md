# Cloud Operations & Linux Infrastructure Labs

A hands-on learning portfolio focused on operating, diagnosing and securing a Linux web service in a local lab. Each documented lab includes objectives, implementation steps, verification, troubleshooting and lessons learned.

**[Professional portfolio](https://inshadosani.com) · [AWS Security & IAM projects](https://github.com/insha-projects/cloud-grc-portfolio) · [LinkedIn](https://www.linkedin.com/in/insha-dosani/)**

## Lab environment

Windows host, VirtualBox, Ubuntu Server, Nginx, OpenSSH, curl, Linux networking utilities, DNS tools and UFW. These are guided personal labs, not production infrastructure.

## Published labs

| Lab | Focus | Verified outcome |
| --- | --- | --- |
| [Day 1 — Linux web server](./Day-01) | Ubuntu, SSH, Nginx, permissions | Custom web page served; service and HTTP response verified |
| [Day 2 — Failure and recovery](./Day-02) | Nginx configuration, system logs | Simulated configuration failure diagnosed; known-good configuration restored |
| [Day 3 — Network troubleshooting](./Day-03) | IP addresses, routes, TCP listeners, HTTP | Distinguished successful requests, HTTP 404 and connection failures |
| [Day 4 — DNS troubleshooting](./Day-04) | DNS queries, resolution failures, address overrides | Corrected an intentionally wrong DNS record and verified the application separately |
| [Day 5 — Firewall and reachability](./Day-05) | UFW, SSH, TCP 8080, host-to-VM requests | Restored incoming web access while preserving SSH |

See the [learning journal](./learning-journal.md) for the chronological record.

## Troubleshooting approach

1. Establish a known-good baseline.
2. Check service status and logs.
3. Inspect listening ports and network connectivity.
4. Validate DNS and firewall behavior independently.
5. Verify the actual application response after recovery.
6. Record the evidence and explain the underlying cause.

## Learning roadmap

Bash health checks, Python log processing, metrics, alerting and infrastructure as code are subsequent learning topics. This index lists only labs with published documentation; planned topics are not presented as completed projects.

## Scope and evidence

The individual lab folders contain the technical walkthroughs and available screenshots. All work is performed for personal learning in a controlled local environment.
