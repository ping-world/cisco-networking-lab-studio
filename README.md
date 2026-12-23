# Cisco Networking Lab Studio

### Your Complete Cisco Networking Lab, Practice, Troubleshooting and Learning Platform

Cisco Networking Lab Studio is a comprehensive Cisco networking education and lab engineering platform designed to help network engineers, students and aspiring network professionals build, practise, troubleshoot and document Cisco networking scenarios.

The platform supports learning and lab development across:

- **CCNA** – Cisco Certified Network Associate
- **CCNP** – Cisco Certified Network Professional
- **CCIE** – Cisco Certified Internetwork Expert

From foundational networking concepts to advanced enterprise routing, switching, security, VPNs, wireless and network automation, Cisco Networking Lab Studio provides a structured environment for developing practical networking skills.

The platform uses AI-assisted lab generation with support for multiple AI assistants, including Google Gemini, ChatGPT, Claude and Microsoft Copilot.

It is designed to work with Cisco Modeling Labs (CML) and compatible Cisco virtual network device images.

---

## Project Vision

The goal of Cisco Networking Lab Studio is to provide a central place where network engineers can:

- Learn Cisco technologies through practical labs.
- Generate customised networking scenarios.
- Practise individual technology subtopics.
- Build integrated multi-technology topologies.
- Troubleshoot realistic network problems.
- Validate lab topology and addressing information.
- Maintain a personal library of networking labs.
- Export professional lab documentation.

Rather than relying on static lab exercises, users can generate new scenarios based on their certification level, selected technologies, subtopics and difficulty.

---

## Key Features

### 1. Multi-Certification Support

Organise labs around three major Cisco certification levels.

| Certification | Learning focus |
|---|---|
| CCNA | Networking fundamentals, routing, switching, security and automation |
| CCNP | Advanced enterprise networking, routing, switching, security and services |
| CCIE | Complex enterprise architecture, advanced technologies and integrated troubleshooting |

The technology library is designed to be extensible as Cisco technologies and certification requirements evolve.

### 2. Hierarchical Technology and Subtopic Library

Select specific technologies and individual subtopics instead of generating generic labs.

Technology navigation follows:

Certification → Category → Technology → Subtopic → Lab Scenario

Example:

**CCNP → Routing → BGP**

- BGP Fundamentals
- eBGP
- iBGP
- BGP Neighbour Establishment
- BGP Administrative Distance
- BGP Best Path Selection
- Weight
- Local Preference
- AS Path
- MED
- Next Hop
- Communities
- Route Reflectors
- BGP Confederations
- Route Filtering
- Prefix Lists
- Route Maps
- Redistribution
- BGP Aggregation
- Multipath
- BFD Integration
- BGP Troubleshooting

Other technology libraries include:

**Routing**
- BGP
- OSPF
- EIGRP
- Static Routing
- Dynamic Routing
- Route Redistribution
- Routing Policies

**Switching**
- VLANs
- Trunking
- STP
- Rapid PVST+
- MST
- EtherChannel
- LACP
- PAgP
- FHRP

**VPN and WAN**
- MPLS
- LDP
- MPLS L3VPN
- DMVPN
- GRE
- IPsec
- IKEv1
- IKEv2

**Network Security**
- ACLs
- AAA
- TACACS+
- RADIUS
- uRPF
- CoPP
- DHCP Snooping
- Dynamic ARP Inspection
- Port Security
- IPv6 First Hop Security

**Infrastructure Services**
- DHCPv4
- DHCPv6
- NAT
- PAT
- DNS
- NTP
- SNMP
- Syslog
- IP SLA
- NetFlow
- QoS

**IPv4 and IPv6**
- Subnetting
- VLSM
- CIDR
- Route Summarisation
- IPv6 Addressing
- SLAAC
- DHCPv6
- IPv6 Routing

**Wireless**
- WLAN
- CAPWAP
- Wireless LAN Controllers
- SSIDs
- WPA2
- WPA3
- 802.1X
- Wireless Troubleshooting

**Automation and Programmability**
- REST APIs
- RESTCONF
- NETCONF
- YANG
- Python
- Ansible
- JSON
- XML
- Jinja2
- Controller-Based Networking

### 3. AI-Assisted Lab Generation

Generate customised lab prompts based on:

- Certification level.
- Technology category.
- Main technology.
- Selected subtopics.
- Lab type.
- Difficulty.
- Device count.
- Virtual device images.
- Network topology requirements.

Supported AI workflows:

- Google Gemini
- ChatGPT
- Claude
- Microsoft Copilot
- Other compatible AI assistants

The application uses a copy-and-paste workflow and does not require an AI API key.

### 4. Multiple Lab Types

Create different types of networking exercises:

- Practice Labs
- Troubleshooting Labs
- Configuration Challenges
- Design Labs
- Integrated Scenarios
- Assessment Labs

Generate new variations with different IP addresses, device names, routing relationships and troubleshooting faults.

### 5. Cisco Virtual Lab Environment

Primary platform:

**Cisco Modeling Labs (CML)**

Designed to support user-configured Cisco virtual device images, including:

- Cisco IOL Layer 2
- Cisco IOL Layer 3
- Cisco IOSv
- Cisco IOSvL2
- Cisco CSR1000v
- Cisco Catalyst 8000v
- Cisco NX-OSv
- Cisco ASAv
- Cisco FTDv
- Cisco IOS XRv

EVE-NG compatibility can also be configured.

Actual image availability and feature support depend on the user's installed and licensed environment.

### 6. Lab Output Parsing

Paste AI-generated lab content into the application.

The parser is designed to extract:

- Lab metadata.
- Nodes.
- Links.
- Loopbacks.
- IP addressing.
- Device configurations.
- Troubleshooting faults.
- Tasks.
- Verification commands.
- Expected results.
- Answer keys.

A structured machine-readable format helps the application process lab information consistently.

### 7. Mechanical Lab Validation

The validation engine checks:

- IPv4 address syntax.
- Prefix lengths.
- Duplicate IP addresses.
- Overlapping subnets.
- Network and broadcast address assignments.
- Duplicate interface assignments.
- Missing devices.
- Invalid link references.
- Disconnected topology segments.
- Interface naming patterns.
- Missing configurations.
- Selected technology-specific consistency checks.

Validation results include:

- Passed checks.
- Failed checks.
- Warnings.
- Suggested corrections.

**Important:** Mechanical validation does not replace testing the lab on actual Cisco virtual devices.

### 8. Automatic Network Topology Visualisation

Generate topology diagrams from parsed lab information.

Features include:

- Router and switch visualisation.
- Device labels.
- Interface labels.
- Link relationships.
- Zoom controls.
- Automatic layout.
- SVG export.

### 9. Professional PDF Export

Generate structured networking workbooks containing:

- Cover page.
- Certification and technology details.
- Learning objectives.
- Topology diagrams.
- Device inventory.
- IP addressing tables.
- Interface connection tables.
- Lab instructions.
- Complete configurations.
- Verification commands.
- Troubleshooting exercises.
- Answer keys.
- Validation reports.

PDF formatting includes automatic page breaks, column sizing, text wrapping, repeated table headers, portrait and landscape layouts, and readable configuration sections.

### 10. Lab History

Maintain a local library of previously generated labs.

Features include:

- Save labs.
- Reload labs.
- Duplicate labs.
- Delete labs.
- View validation results.
- Store generated prompts.
- Store pasted AI output.

Lab history is stored locally in the browser.

---

## Application Workflow

1. Select CCNA, CCNP or CCIE.
2. Select a technology category.
3. Expand the main technology.
4. Select one or more subtopics.
5. Choose the lab type and difficulty.
6. Configure Cisco CML device images.
7. Generate the AI prompt.
8. Submit the prompt to your preferred AI assistant.
9. Paste the generated lab into Cisco Networking Lab Studio.
10. Validate the lab.
11. Review the topology and configurations.
12. Export the professional PDF workbook.
13. Build and test the lab in Cisco CML.

---

## Technology Stack

The intended application architecture uses:

| Component | Technology |
|---|---|
| Front end | HTML5 |
| Styling | CSS3 |
| Application logic | JavaScript |
| Topology diagrams | SVG |
| Data storage | Browser local storage |
| PDF generation | Browser-side PDF library |
| AI integration | Copy-and-paste prompt workflow |
| Virtual lab platform | Cisco CML |
| Optional platform | EVE-NG |

The application is designed to run without a dedicated backend.

---

## Installation and Usage

### Option 1: Run locally

Clone the repository:

```bash
git clone https://github.com/YOUR-USERNAME/cisco-networking-lab-studio.git
```

Open the project directory:

```bash
cd cisco-networking-lab-studio
```

If the application uses a simple static HTML structure, open `index.html` in your browser.

Alternatively, run a local development server:

```bash
python -m http.server 8000
```

Open:

```text
http://localhost:8000
```

If the project uses a build system, follow the specific installation instructions provided in its package configuration.

### Option 2: GitHub Pages

The application can be hosted using GitHub Pages if its implementation is compatible with static hosting.

1. Open the GitHub repository.
2. Navigate to Settings.
3. Select Pages.
4. Choose the deployment branch and directory.
5. Save the settings.
6. Open the published website URL.

No backend is required for the intended local browser workflow.

---

## Project Structure

A suggested structure:

```text
cisco-networking-lab-studio/
│
├── index.html
├── README.md
├── LICENSE
├── .gitignore
│
├── assets/
│   ├── images/
│   └── icons/
│
├── css/
│   ├── styles.css
│   └── responsive.css
│
├── js/
│   ├── app.js
│   ├── lab-builder.js
│   ├── prompt-generator.js
│   ├── lab-parser.js
│   ├── validator.js
│   ├── topology.js
│   ├── pdf-export.js
│   ├── lab-history.js
│   └── technology-library.js
│
└── docs/
    ├── user-guide.md
    ├── installation.md
    └── validation.md
```

This is a recommended structure; actual files should match the implemented application.

---

## Roadmap

### Phase 1 – Core Application
- [ ] Dashboard.
- [ ] CCNA, CCNP and CCIE selection.
- [ ] Technology library.
- [ ] Hierarchical subtopic selection.
- [ ] Lab prompt generation.
- [ ] AI-provider-independent workflow.

### Phase 2 – Lab Processing
- [ ] Paste Lab interface.
- [ ] Machine-readable output parsing.
- [ ] Device configuration extraction.
- [ ] IP address validation.
- [ ] Topology consistency checks.
- [ ] Technology-specific checks.

### Phase 3 – Visualisation
- [ ] Automatic topology diagrams.
- [ ] Device and interface labels.
- [ ] Topology export.
- [ ] Interactive topology preview.

### Phase 4 – Documentation
- [ ] PDF generation.
- [ ] Automatic page layout.
- [ ] Landscape and portrait support.
- [ ] Configuration formatting.
- [ ] Professional lab workbook.

### Phase 5 – Advanced Features
- [ ] Lab history.
- [ ] Custom technology library.
- [ ] Advanced integrated scenarios.
- [ ] Additional platform support.
- [ ] Enhanced troubleshooting scenarios.

---

## Important Notes

- Cisco Networking Lab Studio is an independent educational project.
- Cisco, CCNA, CCNP, CCIE and Cisco Modeling Labs are trademarks or product names of Cisco Systems, Inc.
- This project is not affiliated with, endorsed by or sponsored by Cisco Systems, Inc.
- Users are responsible for obtaining valid software images and licences.
- Feature availability depends on the selected Cisco platform and software version.
- AI-generated configurations must be reviewed before implementation.
- Mechanical validation does not guarantee successful operation in an emulator or production network.

---

## Contributions

Contributions, improvements, feature requests and bug reports are welcome.

Areas where contributions are particularly useful:

- Additional Cisco technology subtopics.
- Lab generation improvements.
- Cisco configuration validation.
- Topology visualisation.
- PDF layout improvements.
- New certification learning paths.
- Documentation and testing.

Please open an issue before making significant architectural changes.

---

## Project Goal

**Learn it. Build it. Break it. Troubleshoot it. Master it.**

Cisco Networking Lab Studio aims to make practical Cisco networking education more accessible through structured learning, AI-assisted lab creation, realistic troubleshooting and professional documentation.

