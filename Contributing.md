### **Wiki Page 5: Contributing (`Contributing.md`)**

```markdown
# Contributing to NetGuard Agents

We welcome contributions! This project is an excellent sandbox for experimenting with Agentic AI.

## Ideas for Extension

If you want to fork this project and make it your own, here are some "Next Level" features you could add:

1.  **New Tools:** Add a tool to `tools.py` that parses `syslog` or firewall logs.
2.  **Remediation Agent:** Add a fourth agent capable of generating generic Ansible playbooks or Python scripts to block the IPs found by the Forensics Agent.
3.  **Graph Database:** Instead of just reading the image, have the Topology Agent convert the image into a NetworkX graph object for pathfinding analysis.

## Pull Request Process
1.  Fork the repo.
2.  Create a feature branch (`git checkout -b feature/AmazingFeature`).
3.  Commit your changes.
4.  Push to the branch.
5.  Open a Pull Request.