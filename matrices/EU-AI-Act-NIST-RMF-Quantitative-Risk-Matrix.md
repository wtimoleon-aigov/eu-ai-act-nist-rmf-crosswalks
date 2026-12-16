Quantitative AI Risk Scoring & Regulatory Mapping Matrix

Sanitized Enterprise Governance Artifact | Autonomous Agent & GenAI Risk Assessment
Principal Architect: Widly J. Timoleon III | Principal AI Governance Architect & Technical Program Manager
Framework Alignment: NIST AI RMF 1.0 • NIST AI 600-1 (GenAI Profile) • EU AI Act (Reg. 2024/1689 & Digital Omnibus) • ISO/IEC 42001 & 42005
Copyright: © 2026 Widly J. Timoleon III. All Rights Reserved.

1. Assessment Scope & Risk-Tiering Thresholds

• Evaluated System Profile: Multi-step Customer Operations & Billing Agent (API-hosted Foundation LLM + Retrieval-Augmented Generation + scoped MCP read/write tools).
• Scoring Methodology: Inherent Risk (1–25) = Likelihood (1–5) × Business/Regulatory Impact (1–5) (Proprietary sub-factor weighting algorithms redacted).
	• Score 1–6 (Tier 1 — Low Risk): Automated CI/CD fast-track with standard telemetry logging.
	• Score 8–14 (Tier 2 — Moderate Risk): Mandatory Plane 2 pipeline gates, Purview DLP enforcement, and periodic audit review.
	• Score 15–25 (Tier 3 — High / Critical Risk): Mandatory L1–L8 runtime containment, hard-coded HITL gates, and formal AI Risk Committee sign-off.

2. Threat-to-Control Risk Matrix (Sanitized Production Sample)

1. Unauthorized Financial Execution (Agent manipulated into issuing fraudulent refunds or credits)
	• Framework Alignment: NIST MANAGE 2.2 / 2.4 • ISO/IEC 42001 A.6.2 • ISO/IEC 42005
	• Inherent Risk: 16 (4 × 4 — HIGH)
	• Deterministic Control (Plane 4 + L3/L4): Hard API gateway cap at $250/transaction; velocity limit of 3 credits per 30 days; mandatory signed HITL approval token above cap.
	• Residual Risk: 4 (1 × 4 — LOW)
2. Indirect Prompt Injection & Poisoned Workspace Files (Hidden instructions in tickets or documents hijack tool calls)
	• Framework Alignment: NIST MEASURE 2.7 • NIST AI 600-1 (Information Security) • EU AI Act Art. 15 • ISO/IEC 42001 A.6.2.6
	• Inherent Risk: 15 (3 × 5 — HIGH)
	• Deterministic Control (Plane 2 + L1/L6): Intake sanitization firewall stripping hidden markup; cryptographically signed instruction files; ephemeral microVM sandbox isolation.
	• Residual Risk: 6 (2 × 3 — LOW)
3. OAuth Token Hijacking & Lateral Movement (Compromised agent inherits broad human SaaS privileges)
	• Framework Alignment: NIST GOVERN 1.2 / MANAGE 2.2 • ISO/IEC 42001 A.6.1.2
	• Inherent Risk: 15 (3 × 5 — HIGH)
	• Deterministic Control (Plane 1 + L2/L3): Eliminate shared human tokens; enforce ephemeral, task-scoped Non-Human Identities (NHIs) paired with a pinned MCP registry.
	• Residual Risk: 3 (1 × 3 — LOW)
4. Cross-Tenant PII & Financial Data Leakage (Sensitive customer records exposed in logs or model context)
	• Framework Alignment: NIST MAP 2.3 / MEASURE 2.10 • NIST AI 600-1 (Data Privacy) • GDPR Art. 32 • ISO/IEC 42001 A.7.4
	• Inherent Risk: 12 (3 × 4 — MODERATE)
	• Deterministic Control (Plane 3 + L1/L5): Session-isolated memory containers; Microsoft Purview DSPM real-time PII redaction; zero-data-retention API endpoints.
	• Residual Risk: 3 (1 × 3 — LOW)
5. Confabulated Policy Commitments (Agent invents unauthorized warranty or refund terms)
	• Framework Alignment: NIST MEASURE 2.5 • NIST AI 600-1 (Confabulation) • ISO/IEC 42001 A.6.2.4
	• Inherent Risk: 12 (4 × 3 — MODERATE)
	• Deterministic Control (Plane 2 + L5/L8): Signed RAG corpus locked to approved SOPs; out-of-band groundedness verification (>=96% threshold) + automated circuit breaker.
	• Residual Risk: 4 (2 × 2 — LOW)
6. Undisclosed AI Interaction (External user unaware they are interacting with an automated system)
	• Framework Alignment: NIST GOVERN 4.1 • EU AI Act Art. 50
	• Inherent Risk: 10 (5 × 2 — MODERATE)
	• Deterministic Control (Plane 1 + L5): Mandatory UI disclosure banner at session initialization plus machine-readable provenance metadata.
	• Residual Risk: 2 (1 × 2 — LOW)

3. Regulatory Horizon & Governance Gate Decision

• EU AI Act Alignment Note: Article 50 transparency obligations apply as of August 2, 2026 (with synthetic content marking transition concluding December 2, 2026), while Annex III high-risk system obligations follow the EU Digital Omnibus schedule (December 2, 2027). Pre-aligning Tier 2 and Tier 3 systems to Annex III and ISO/IEC 42001 controls today prevents costly architectural retrofits.
• Governance Gate Disposition: CONDITIONALLY APPROVED FOR PRODUCTION — Contingent on continuous L7 behavioral telemetry and Plane 3 immutable audit streaming.
