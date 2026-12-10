# Michael Faragalla

**Security analyst** · Cybersecurity BPS · CEH

I focus on SOC workflows, threat detection, incident response, firewall-log forensics, MITRE ATT&CK, and C#/.NET security tooling. I build practical security tools that keep analysis on the analyst's machine, map findings to MITRE ATT&CK, and back their claims with tests.

## VulcansTrace

One idea, built three ways: analyze firewall logs, detect attacker behavior mapped to MITRE ATT&CK, and package the evidence for investigators. Each edition keeps the analysis local.

### [VulcansTrace Linux Edition](https://github.com/MVulcansTrace/VulcansTrace_Linux_Edition): the newest and most complete

<a href="https://github.com/MVulcansTrace/VulcansTrace_Linux_Edition"><img src="https://raw.githubusercontent.com/MVulcansTrace/VulcansTrace_Linux_Edition/main/portfolio-hero.gif" alt="VulcansTrace Linux Edition: analyze a firewall log and open the Incident Story with the attack chain and recommended response" width="100%"></a>

An offline desktop analyzer for iptables and nftables logs. Layered detectors and correlation build attack chains on a Trace Map, the Incident Story recommends a response, Live Stream analyzes events as they arrive, a local Security Agent drafts remediation plans with impact preview and rollback, and 102 detection rules are mapped to MITRE ATT&CK. Evidence bundles are signed with HMAC-SHA256.

C# · .NET 10 · Avalonia · 4,092 passing tests

### [VulcansTrace-Web](https://github.com/MVulcansTrace/VulcansTrace-Web): try it in your browser

**[Open the live demo](https://mvulcanstrace.github.io/VulcansTrace-Web/)**, no install needed.

<a href="https://mvulcanstrace.github.io/VulcansTrace-Web/"><img src="https://raw.githubusercontent.com/MVulcansTrace/VulcansTrace-Web/HEAD/samples/vt-demo-fullres.gif" alt="VulcansTrace-Web: paste firewall logs and get instant detection" width="100%"></a>

Paste firewall logs and get instant analysis: 10 detection badges, MITRE ATT&CK mapping, a DuckDB SQL engine, automated evidence packaging, and a 6-slide boardroom-ready presentation deck. Local-first, with no framework and no build step.

Vanilla JavaScript · DuckDB-WASM · 83 unit tests

### [VulcansTrace-Windows](https://github.com/MVulcansTrace/VulcansTrace-Windows): where it started

<a href="https://github.com/MVulcansTrace/VulcansTrace-Windows"><img src="https://raw.githubusercontent.com/MVulcansTrace/VulcansTrace-Windows/HEAD/gifs/01_overview.gif" alt="VulcansTrace-Windows: overview of the WPF desktop app" width="100%"></a>

Windows Firewall log analysis with behavioral detectors for port scans, beaconing, lateral movement, floods, policy violations, and novelty; cross-signal risk escalation when findings align on one host; HMAC-signed evidence exports; and a WPF desktop UI. Its [Official Docs](https://github.com/MVulcansTrace/VulcansTrace-Windows/tree/main/Official-Docs) walk through each part as a case study.

C# · .NET 9 · WPF · 266 passing tests

## Behind the demos

### [VulcansTrace-Computer-Use](https://github.com/MVulcansTrace/VulcansTrace-Computer-Use): AI agents on real desktops, with guardrails

<a href="https://github.com/MVulcansTrace/VulcansTrace-Computer-Use"><img src="https://raw.githubusercontent.com/MVulcansTrace/VulcansTrace-Computer-Use/main/media/safety-approval.gif" alt="VT-CU refuses an agent's destructive command and holds a risky click until a person approves it, once" width="100%"></a>

An MCP server that lets an AI agent see, click and type in real desktop applications through their accessibility tree, and treats the agent as untrusted: destructive commands are refused before they reach the app, risky actions wait for a person's one-time approval, and every reply says whether the action verifiably landed. An AI agent drove the Linux Edition through it to record the demos above. What is still experimental is labelled as such.

Python · MCP · AT-SPI · 10,607 tests

## What I work on

- Threat detection and firewall-log investigation (Windows Firewall, iptables, nftables)
- MITRE ATT&CK mapping and detection documentation
- Incident response evidence handling: integrity-signed, reviewer-friendly exports
- Security tools that are testable, explainable, and honest about their limits
- AI agents that act on real desktops safely: guardrails, human approval, and verified outcomes

Open to freelance work in threat detection, log analysis, and security tooling.
