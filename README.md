![Charles Vosburgh — 60 public CVEs, 21 repository GHSAs, 4 accepted Linux fixes, 67 public research cases](assets/profile-header.png)

I investigate how software crosses trust boundaries—and build tools that make security research more practical, accountable, and useful.

## About me

I'm an independent, self-taught security researcher and developer. I learn by building, reading source, testing assumptions, and working with maintainers to turn findings into focused fixes.

My research spans authorization failures, sandbox escapes, parsers and deserialization, payment integrations, and kernel protocol and permission handling. I use AI-assisted development alongside hands-on source analysis and human review.

## Security research

<!-- public-research:begin -->
**67 distinct public cases · 60 CVEs · 21 repository GHSAs · 4 accepted Linux mainline fixes.**

Linux credit: 2 authored patches, 2 Reported-by fixes, 18 verified stable backports. CVE/GHSA aliases share a case rather than adding to the case count.

Public evidence checked 2026-12-27. [Case inventory and source/role metadata](https://github.com/the-vibe-dev/CVE-GHSA/blob/main/data/public-research.json). Additional unassigned upstream reports remain separate.
<!-- public-research:end -->

I've contributed research affecting projects including **Apache HTTP Server, Apache Fory, Apache OFBiz, Apache Solr, Axios, ComfyUI-Manager, OpenID Connect Generic, vm2, PyJWT, TypeBox, isomorphic-git, fast-xml-parser, launch-editor, libheif, KEDA, and Yamcs**, alongside WordPress plugins and payment integrations. My additional public upstream work includes reported issues in **libucl** and **cert-manager**, with fixes merged upstream.

In cert-manager, my report led to a merged fix enforcing ownership of the Secret used for a Certificate's next private key. [PR #9224](https://github.com/cert-manager/cert-manager/pull/9224) credits me as reporter; `wallrj` authored the fix. [Read the technical write-up](https://github.com/the-vibe-dev/CVE-GHSA/tree/main/findings/cert-manager-9224_Next-Private-Key-Ownership/).

Recent reports include [ComfyUI-Manager's model-installation boundary](https://github.com/the-vibe-dev/CVE-GHSA/tree/main/findings/GHSA-wr38-g54r-qrc8_ComfyUI-Manager/), [Apache Solr's authorization boundary](https://github.com/the-vibe-dev/CVE-GHSA/tree/main/findings/CVE-2026-48963_Apache-Solr/), [Axios's direct-request proxy behavior (CVE-2026-149493)](https://github.com/the-vibe-dev/CVE-GHSA/tree/main/findings/GHSA-wwgw-vggh-5g74_Axios/), and [OpenID Connect account linking](https://github.com/the-vibe-dev/CVE-GHSA/tree/main/findings/GHSA-j5hg-4fgw-54f9_OpenID-Connect-Generic/).

| Portfolio | What you'll find |
|---|---|
| [CVE & GHSA research](https://github.com/the-vibe-dev/CVE-GHSA) | Published disclosures, root-cause analysis, affected versions, and remediation |
| [Linux kernel contributions](https://github.com/the-vibe-dev/Linux-Kernel) | Accepted patches, reported findings, mainline commits, and stable backports |

## Projects I'm building

### SecHive.ai

SecHive is the cybersecurity research operation of **TideCore Technology Services LLC**, a North Carolina limited liability company. My earlier discoveries and upstream contributions retain their personal attribution.

The public research identity for scoped investigations, reproducible analysis and remediation review. The underlying tools are works in progress; TideCore is not currently selling software access, subscriptions or commercial packages. Existing open-source licenses remain unchanged.

[Explore SecHive.ai](https://sechive.ai)

### GuardianNode

GuardianNode remains an independent, personally owned open-source public-interest project, separate from the LLC. It is not a registered nonprofit organization.

A local-first AI safety project for families, with a visible Windows agent, a parent-owned backend, local analysis, encrypted evidence storage, and a parent review dashboard. It's currently an **alpha / developer preview** built to support review and conversation, not replace human judgment.

[Explore GuardianNode](https://github.com/the-vibe-dev/guardiannode)

### Mosaivue

A local-first RTSP camera wall for Raspberry Pi and Linux, with a visual layout editor, live HDMI layout changes without rebooting, and independently rotating tiles. Cameras, credentials, layouts, and previews stay on the appliance, with no required cloud account. It's now available as a **public beta**.

[Explore Mosaivue](https://github.com/the-vibe-dev/mosaivue)

### More of my work

- [ThreatHive overview](https://sechive.ai/about.html#projects) — defensive honeypot telemetry and controlled lab analysis. The repository is not currently publicly accessible.
- [Dashburg](https://github.com/the-vibe-dev/dashburg-public) — a local-first control center for agents, nodes, and AI infrastructure.

## Connect

I'm interested in collaborating with maintainers, security researchers, and builders working on open-source security and practical tooling.

[LinkedIn](https://www.linkedin.com/in/charles-vosburgh/) · [Security research](https://github.com/the-vibe-dev/CVE-GHSA) · [Linux contributions](https://github.com/the-vibe-dev/Linux-Kernel) · [SecHive.ai](https://sechive.ai)
