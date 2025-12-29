### Usage & Examples (`Usage.md`)**

```markdown
# Usage Guide

## Generating Test Data
Since you likely don't have a malicious `.pcap` file or a network diagram handy, NetGuard comes with a generator.

Run the following command once:
```bash
python generate_data.py

What this does:

Creates traffic.pcap: A binary file containing legitimate traffic mixed with a simulated SYN Flood attack (DoS) targeting port 3306.

Creates topology.png: A synthetic network diagram showing a User LAN, a Firewall, and a Database Server.

Running the Agents
To start the investigation, run:

Bash

python main.py
Understanding the Output
The CLI uses the rich library to provide a color-coded, readable output.

Forensics Phase (Cyan): You will see the Forensics Agent calling tools. Watch for lines like [Tool] Reading traffic.pcap.... The agent will output a summary identifying suspicious IPs (e.g., 192.168.1.105).

Topology Phase (Purple): The Topology Agent will describe the network map. It might note that the Database Server is behind a firewall.

Synthesis Phase (Green): The Orchestrator combines these findings.

Correlation Example: "The attack coming from 192.168.1.105 (found in logs) is bypassing the firewall depicted in the topology because it originates from the internal User LAN."

Customizing the Incident
You can change the simulated "User Complaint" in main.py to test how the agents react to different prompts:

Python

# In main.py
incident_ticket = "User reports slow database access. Suspected denial of service."
Change this to:

Python

incident_ticket = "Suspicious outbound traffic detected on port 443."