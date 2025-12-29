# System Architecture

NetGuard Agents utilizes a **Hierarchical Orchestrator Pattern**. This ensures that specialized tasks are handled by specialized prompts, reducing hallucination and improving accuracy.

## The Agent Triad

### 1. The Orchestrator Agent 🤖
* **Role:** Incident Commander.
* **Responsibility:** Receives the user's high-level complaint (e.g., "The database is slow"). It breaks this down into sub-tasks, assigns them to the specialist agents, and synthesizes their technical reports into a final executive summary.

### 2. The Forensics Agent 🕵️
* **Role:** Digital Forensics Investigator.
* **Responsibility:** specific focus on `.pcap` (Packet Capture) files.
* **Tools:**
    * `read_pcap_summary()`: Uses the Python `scapy` library to parse binary packet data.
    * `check_ip_reputation()`: Simulates a threat intelligence lookup.
* **Modality:** Text & Code.

### 3. The Topology Agent 👁️
* **Role:** Infrastructure Engineer.
* **Responsibility:** specific focus on `.png` / `.jpg` network diagrams.
* **Capabilities:** Uses Gemini 1.5's **Vision** model to identify devices, bottlenecks, and single points of failure in the provided image.
* **Modality:** Vision.

## Data Flow Diagram

```mermaid
graph TD
    User[User Input] -->|Incident Report| Orchestrator
    Orchestrator -->|Task: Analyze Logs| Forensics[Forensics Agent]
    Orchestrator -->|Task: Check Map| Topology[Topology Agent]
    
    Forensics -->|Tool Call| Scapy[Scapy Library]
    Scapy -->|Raw Data| Forensics
    
    Topology -->|Vision Call| Gemini[Gemini Vision Model]
    
    Forensics -->|Text Report| Orchestrator
    Topology -->|Visual Insight| Orchestrator
    
    Orchestrator -->|Final RCA| User