# QoSFlow + IDAN — Topology & Module Architecture

**QoSFlow + IDAN** is an Intent-Driven Networking (IDN) system built on Software-Defined Networking (SDN). It allows a network administrator to manage **Quality of Service (QoS)** and **Access Control** using plain-English commands, while verifying every policy change on a **Digital Twin** before it touches any live switch.

### What is QoS?
**Quality of Service (QoS)** is the mechanism of managing and prioritizing network traffic (such as giving real-time video calls guaranteed bandwidth while limiting heavy bulk downloads) to **enhance the end-user Quality of Experience (QoE)**. By combining QoS with intent-driven automation, the system reduces manual human tasks—eliminating tedious, error-prone manual switch and queue configurations.

---

## 1. Network Topology

![QoSFlow + IDAN Network Topology](diagrams/qosflow_idan_network_topology.png)

### Topology Overview
- **10 OpenFlow 1.3 Switches (`s1`–`s10`)** connected in a linear chain and controlled centrally by a **RYU SDN Controller** on port `6633`.
- **20 Hosts (`h1`–`h20`)** sharing the `10.0.0.0/24` subnet (2 hosts attached per switch, with IPs `10.0.0.1`–`10.0.0.20` and sequential MACs `00:00:00:00:00:01`–`00:00:00:00:00:14`).
- **Bottleneck Link (`s1 ↔ s2`):** A `10 Mbps` shared uplink (`s1-eth3`) equipped with Linux HTB QoS queues:
  - **Queue `0` (`video_priority`):** `6 Mbps` guaranteed min, `9 Mbps` max — dedicated to high-priority video traffic (UDP port `5001`).
  - **Queue `1` (`bulk_download`):** `0.5 Mbps` min, `2 Mbps` default max (dynamically adjustable between `0.5` and `10 Mbps`) — used to rate-limit bulk downloads (TCP port `5002`).
- **All Other Inter-Switch Links (`s2`–`s10`):** `10 Mbps` bandwidth with `2 ms` delay.

### Host Zones & Groups

| Zone | Switches | Hosts | Group | Role & Policy Constraints |
|---|---|---|---|---|
| **Branch Uplink** | `s1` | `h1`, `h2` | `video` (`h1`), `download` (`h2`) | `h1` sends critical video (`h1 → h3` must stay reachable); `h2` sends bulk download traffic. |
| **Branch Office** | `s2` | `h3`, `h4` | `staff` | `h3` receives the video call; `h3` and `h4` are primary staff who must maintain access to `h5`. |
| **Reception / DB** | `s3` | `h5`, `h6` | `server` (`h5`), `guest` (`h6`) | `h5` is the core database server (protected); `h6` is a guest device. |
| **Engineering & Finance** | `s4`, `s5` | `h7`–`h10` | `staff` | Department employee workstations. |
| **Guest Wi-Fi & IoT** | `s6`, `s7` | `h11`–`h14` | `guest` | Untrusted visitor laptops, phones, and IoT displays. |
| **Datacenter** | `s8`, `s9` | `h15`–`h18` | `server` | Enterprise application, backup, web, and mail servers. |
| **Management** | `s10` | `h19`, `h20` | `staff` | Executive workstation and IT administrator console. |

---

## 2. System Modules

Rather than treating every helper script as a standalone component, the application is organized into **7 core logical modules**:

### Module 1: Network Data Plane & Topology Configuration (`topology.py`, `setup_queues.sh`, `config/network.json`)
- **Purpose:** Defines the virtual network infrastructure and serves as the single ground-truth map for the rest of the system.
- **What it will do:**
  - Build the 10-switch, 20-host Mininet topology using Open vSwitch (`OVSSwitch`, OpenFlow 1.3) and `TCLink` bandwidth/delay constraints (`topology.py`).
  - Provision the Linux HTB QoS queues (Queue `0` and Queue `1`) on the `s1-eth3` bottleneck port (`setup_queues.sh`).
  - Store the static network directory—host MACs/IPs, switch DPIDs, link topology, host groups (`staff`, `server`, `guest`, `video`, `download`), and critical paths—in `config/network.json` so all IDAN modules reference one consistent source.

### Module 2: SDN Control Plane (`qos_controller.py`)
- **Purpose:** Acts as the central RYU OpenFlow 1.3 controller managing packet forwarding, QoS traffic shaping, and IDAN security enforcement.
- **What it will do:**
  - **L2 MAC Learning:** Learn host MAC-to-port mappings dynamically on every switch and install standard forwarding rules (priority `1`).
  - **QoS Traffic Classification (`s1` only):** Inspect incoming IPv4 packets on switch `s1` and assign UDP port `5001` traffic to Queue `0` and TCP port `5002` traffic to Queue `1` using `OFPActionSetQueue` (priority `100`).
  - **IDAN Policy Enforcement:** Read active rules from `data/intents.json`, delete any previous IDAN flows tagged with cookie `0x1DA0`, and install `DROP` rules at priority `200` (overriding both QoS and L2 rules).
  - **Restart Recovery & REST API:** Expose `POST /idan/reload` and `GET /idan/flows` on port `8080`, and automatically re-sync every switch's flow table whenever a switch connects or reconnects after a controller restart.

### Module 3: Interactive CLI Orchestrator (`idan/cli.py`)
- **Purpose:** Provides the administrator interface (`idan> `) and coordinates the end-to-end execution pipeline.
- **What it will do:**
  - Accept plain-English policy intents as well as built-in management commands (`list`, `flows`, `remove <id>`, `help`, `quit`).
  - Pass each policy command sequentially through Parsing → Decomposition → Digital Twin Verification → Storage → Queue/Controller Update.
  - Handle intent removal (`remove` and `enable_host`) by deleting matching records from the store and triggering a controller reload.

### Module 4: Intent Parsing (`idan/parser.py`, `idan/llm_parser.py`)
- **Purpose:** Converts natural-language administrator commands into a structured intent format (`{"type": ..., "params": ...}`).
- **What it will do:**
  - **Deterministic Regex Mode (`parser.py`):** Match structured patterns for 8 supported intent types (`disable_host`, `enable_host`, `block_pair`, `block_from`, `allow_only_staff`, `isolate_host`, `limit_download`, `remove`) and reject unrecognized commands cleanly.
  - **AI Mode (`llm_parser.py`, `--ai`):** Optionally translate free-form English, typos, and group names (e.g., *"block guests from reaching the servers"*) using an LLM tool-calling schema, validate all outputs against a strict host/rate whitelist, and automatically fall back to the regex parser if the API is unavailable.

### Module 5: Rule Decomposition (`idan/decomposer.py`)
- **Purpose:** Translates a parsed intent into concrete OpenFlow flow rules and/or OVS queue rate updates.
- **What it will do:**
  - Look up host MAC addresses, switch DPIDs, and group memberships from `config/network.json`.
  - Generate priority-`200` OpenFlow `drop` rules targeting the exact switches and `eth_src`/`eth_dst` MAC pairs (for host isolation, pair blocking, directional blocking, or staff-only access).
  - Generate OVS `queue_changes` entries (targeting `s1-eth3`, Queue `1`) when the intent modifies the bulk download bandwidth limit (`limit_download`).

### Module 6: Digital Twin Safety Verifier (`idan/twin.py`)
- **Purpose:** Mathematically validates every proposed policy change *before* any real switch is modified, preventing accidental network outages.
- **What it will do:**
  - Construct an in-memory `networkx` graph representing all 10 switches, 20 hosts, and links.
  - Simulate the combined effect of **all currently active rules plus the new candidate rules** (`existing_rules + candidate_rules`) to catch both direct and cumulative conflicts.
  - Evaluate four safety checks and return `Safe` or `Unsafe` with clear reasons:
    1. **Effect Check:** Confirm the intended hosts/traffic are actually blocked.
    2. **Server Safety:** Ensure at least one primary staff host (`h3` or `h4`) can still reach the database server (`h5`).
    3. **Critical-Flow Check:** Ensure the critical video call path (`h1 → h3`) remains unobstructed.
    4. **Queue Sanity:** Ensure `limit_download` rates stay within `[0.5, 10.0] Mbps`.

### Module 7: Persistence & Execution Bridge (`idan/store.py`, `idan/queue_tool.py`, `idan/controller_client.py`)
- **Purpose:** Persists approved intents reliably and applies the changes to the live data and control planes.
- **What it will do:**
  - **Intent Store (`store.py`):** Maintain `data/intents.json` as the single source of truth with sequential IDs (`i-0001`, `i-0002`, ...) and atomic file writes (temp file + rename) to prevent corruption.
  - **OVS Queue Manager (`queue_tool.py`):** Update OVS HTB queue `max-rate` settings at runtime via `ovs-vsctl` without restarting the controller or switches.
  - **Controller Client (`controller_client.py`):** Call `POST http://127.0.0.1:8080/idan/reload` to instruct the RYU controller to push the updated rules to the switches (printing a safe warning without crashing if the controller is offline).

---

## 3. IDAN CLI Request Execution Flow

![IDAN CLI Request Execution Flow](diagrams/qosflow_idan_request_flow.png)

### Step-by-Step Walkthrough
1. **Input & Meta-Commands:** The admin enters a command at the `idan> ` prompt. Built-in commands (`list`, `flows`, `help`, `quit`) are handled immediately without modifying network state.
2. **Intent Parsing:** Policy text is translated into `{type, params}` by `parser.py` (or `llm_parser.py` when `--ai` is enabled, with automatic fallback to regex on connection errors).
3. **Teardown vs. Policy Change:** If the intent is `remove` or `enable_host`, the matching stored intent is deleted from `data/intents.json` and the controller is reloaded immediately.
4. **Decomposition:** For all other intents, `decomposer.py` uses `config/network.json` to produce candidate OpenFlow `drop` rules and/or OVS `queue_changes`.
5. **Digital Twin Verification:** `twin.py` checks `existing_rules + candidate_rules` against all 4 safety invariants. If any check fails (**Verdict: Unsafe**), the request is **rejected** and nothing is stored or applied.
6. **Persistence & Queue Update:** If **Verdict: Safe**, `store.py` atomically saves the intent to `data/intents.json`, and `queue_tool.py` updates OVS queue rates if required (`limit_download`).
7. **Controller Sync & Enforcement:** `controller_client.py` sends `POST /idan/reload` to `qos_controller.py`, which wipes old `0x1DA0`-tagged flows and installs the updated priority-`200` `DROP` rules across switches `s1`–`s10`. If the controller is offline, the intent stays safely saved in `data/intents.json` and automatically syncs when the controller restarts.
