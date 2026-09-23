# Continuity and crisis responsibilities

Continuity crosses existing institutions. The [headquarters closeout](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Corporate-Headquarters-Closeout) assigns governance coordination to Corporate Secretary within OGC and ESS; it does not establish another resilience department.

| Question | Existing route |
|---|---|
| Who coordinates crisis governance and formal records? | [Corporate Secretary](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Corporate-Secretary), [General Counsel](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Office-of-the-General-Counsel) |
| Where are technology recovery responsibilities and dependencies documented? | [Technology](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Enterprise-Technology-Services), [runtime estate](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Runtime-Estate-Implementation), [assurance scope](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Runtime-Assurance-Scope-and-Evidence-Dependencies) |
| Where are workplace and physical-security dependencies? | [Facilities](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Facilities-and-Workplace-Services), [Security](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Security), [service dependencies](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Enterprise-Services-Infrastructure-and-External-Dependencies) |
| How can a reader examine a failed or incomplete recovery exercise? | [Native CCF procedures](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/CCF-Preparation-Procedures), [accepted assurance workbench scope](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/CCF-Assessment-and-Framework-Delta-Workbench) |
| How is independent assurance kept separate from management? | [Internal Audit](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Internal-Audit), [ESS/independence doctrine](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Enterprise-Support-Services-and-Independence-Doctrine) |

A useful exercise follows one service dependency, the stated recovery requirement, the evidence actually available, and the responsible review path. Record missing evidence separately from a test failure. A successful synthetic restore does not establish enterprise-wide operating effectiveness, and planning capacity does not prove that a provider contract or deployment exists.

The linked CCF work is independently maintained. This subject page provides access to its accepted source and does not add controls, mappings, conclusions or workflow implementation.

[Subject directory](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/History-and-Relationships) · [Business directory](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Businesses) · [Department directory](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Departments) · [Wiki home](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Home)

<details>
<summary>On this page</summary>

- [Reading guide](#reading-guide)
- [What remains unknown](#what-remains-unknown)
- [Related reading](#related-reading)
- [In-depth reading](#in-depth-reading)
- [Source: SABLE HARBOR — CORPORATE HEADQUARTERS CLOSEOUT](#source-sable-harbor--corporate-headquarters-closeout)
- [3. OGC doctrine](#3-ogc-doctrine)
- [7. Technology Services doctrine](#7-technology-services-doctrine)

</details>

## Reading guide

Follow one dependency from the service that must continue to its recovery requirement, governance owner and available evidence. The work crosses existing functions; the records do not establish a separate resilience department.


## What remains unknown

Plans and synthetic restoration results do not establish enterprise-wide recovery effectiveness or an operating runtime estate. Missing evidence and failed tests remain distinct. See the [open questions register](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Open-Questions) for the evidence needed to resolve tracked gaps.

## Related reading

- [Corporate Secretary](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Corporate-Secretary)
- [Enterprise Technology Services](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Enterprise-Technology-Services)
- [Enterprise security capability](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Security)
- [Internal Audit](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Internal-Audit)

Related reading describes useful connections, not additional reporting lines.

## In-depth reading

### Source: SABLE HARBOR — CORPORATE HEADQUARTERS CLOSEOUT

[Full reading edition](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Corporate-Headquarters-Closeout) · [Repository source](https://github.com/SquirmyWormy275/SABLEHARBOR/blob/594f96fe598fabe7577249ff1524565777fdcb61/docs/canon/CORPORATE_HEADQUARTERS_CLOSEOUT_2026-09-03.md)

Source wording follows. Its dates, qualifications and supersession scope apply; this reading edition does not resolve open decisions.

### 3. OGC doctrine

OGC is deliberately traditional and restrained. Legal advises; management decides. Legal may state when the law forecloses an action, but it is not a substitute management layer. OGC is expected to find lawful paths rather than merely block activity. Privilege is real and must not become a hiding mechanism. Corporate Secretary owns board mechanics, entity-governance administration, formal corporate records, and the coordination spine for enterprise continuity/crisis governance.


### 7. Technology Services doctrine

Enterprise IT is an internal product and engineering organization. Its customer is the employee/business capability that must work. The success criterion is not ticket closure; it is restored and improved capability.

Business/product engineering remains inside the businesses. Technology Services builds the paved road beneath it.

#### Core technology product lines

The enterprise technology function includes:

- employee technology and experience;
- enterprise platforms;
- developer platform and engineering systems;
- cloud/compute infrastructure;
- enterprise AI and automation;
- technology architecture and supply chain;
- reliability/service engineering.

#### Operating doctrine

- standardize the foundation hard; keep edges soft;
- secure baseline, with administrative/developer freedom where materially appropriate;
- approved software should mean supported, not merely tolerated;
- the paved road should be good enough that bypassing it is rarely attractive;
- shadow IT is treated first as signal about unmet need, not as sin;
- technology procurement/review burden scales with consequence;
- IT may restrict autonomy only for a material institutional reason; the restriction bears the burden of proof;
- internal platforms are products with owners, roadmaps, users, and quality expectations;
- repeated ticket volume is treated as a product defect, not as success for the help desk.

#### Security

The CISO has an independent security authority boundary and is not merely a sub-help-desk function. Security doctrine is **strong security, low theater**:

- default response is “yes, securely”;
- a necessary no should include a viable secure path where one exists;
- engineer controls into architecture rather than relying on perfect human memory;
- system monitoring is for systems and threats, not employee surveillance;
- incident postmortems are blameless by default while preserving accountability for malice or clear recklessness;
- red teams exist to reveal attack chains and improve systems, not to catch employees out;
- fewer visible controls are preferable when a better engineered environment can provide the same or stronger protection.

#### Resilience

Resilience is an operating capability, not a binder. Begin with what must continue, set meaningful recovery/recovery-point objectives, test restoration in reality, include critical third parties, remove single-human key dependencies, establish temporary crisis authority, and learn from incidents/near misses.

#### AI and data

Sable Harbor AI should be a secure capability fabric rather than a policy war over model brands. Use tiered capability: local/private models where bounded privacy/predictability matter, Sable Harbor-hosted models as capability grows, and frontier models where their added capability is justified.

Central technology builds secure routing, sandboxing, identity, logging, and infrastructure. Businesses experiment and build inside those guardrails. Govern data, authority, consequence, and capability — not the marketing label “AI.”

Every human, service, device, and consequential AI agent has an identity. Agents receive explicit scoped delegation and do not silently inherit the full authority of a human. Delegation narrows rather than expands. Break-glass access is time-bounded and reviewed. Access reviews should become anomaly-driven where possible rather than spreadsheet rituals.

Detailed control/evidence mechanics belong in the Common Controls Framework and NAILEX/assessment work, not in this constitutional doctrine.

