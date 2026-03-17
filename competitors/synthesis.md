# Tweezr

## Legacy Blockers ➜ Competitive Edge

---

## Feature Comparison: Where We Win (and Where We Don’t)

| **Core Capability** | **TWEEZR** | **General-Purpose AI**<br>(e.g., GitHub Copilot) | **Code Mapping Tools**<br>(e.g., CAST) |
|---------------------|--------------------------------------------------|------------|----------------------------------------|
| **Reverse-engineer Business Processes**<br>*From legacy code → actual journeys, rules, and “what happens when…”* | ⭐⭐⭐⭐⭐<br>**Best-in-class**: evidence-backed process reconstruction | ⭐⭐<br>Can explain patterns, but not grounded without a system model | ⭐⭐⭐<br>Strong static mapping; still needs SME interpretation |
| **Blast Radius of Change**<br>*What breaks if we change X? Downstream impact across programs + data* | ⭐⭐⭐⭐⭐<br>**Change blast radius** with traceable evidence | ⭐⭐<br>Probabilistic guesses based on local context | ⭐⭐⭐⭐<br>Strong graph, but manual to operationalize per change |
| **Design New Functionality on Existing Systems**<br>*Where to change, what to touch, and how to do it safely* | ⭐⭐⭐⭐⭐<br>**Guided change design** with proofs and guardrails | ⭐⭐⭐<br>Helpful for ideas + snippets, but not system-aware | ⭐⭐<br>Shows structure; doesn’t guide implementation steps |
| **Code Writing / Co-generation in IDE**<br>*Day-to-day coding acceleration, refactors, scaffolding* | ⭐⭐⭐<br>Useful for change-specific edits; not a daily coding copilot | ⭐⭐⭐⭐⭐<br>Best-in-class coding copilot | ⭐<br>Not a coding assistant |
| **Runtime Monitoring & Code Quality Governance**<br>*Quality gates, dashboards, portfolio governance* | ⭐⭐⭐<br>Partial coverage (analysis-oriented) | ⭐⭐<br>Local linting + suggestions | ⭐⭐⭐⭐⭐<br>Portfolio-grade monitoring + governance |

---

## Tweezr Differentiator: Change Intelligence (Not a Coding Copilot)

<div class="synthesis-box">

<div>

### 🧑‍💻 What Copilot is great at (not our focus)
- **IDE co-generation**: refactors, scaffolding, day-to-day coding speed
- **Fast iteration** on modern stacks and greenfield work
- *Limitation for legacy change*: not grounded in full-system dependencies

</div>

<div>

### 🗺️ What CAST is great at
- **Mapping + governance**: portfolio views, quality gates, dashboards
- **Strong static analysis** and architecture reporting
- *Limitation for change work*: you still translate insights into a change plan manually

</div>

<div>

### ✅ What Tweezr is built for
- **Reverse-engineer business processes** from legacy code with evidence
- **Blast radius of change**: downstream impact across programs + data stores
- **Guided change design**: where to change, what to touch, what to validate

We turn “business asks” into **traceable system answers** — fast enough for delivery, rigorous enough for production.

**Business outcome:** System analysts execute senior-level changes in days instead of weeks, with quantified blast radius and evidence they can trust.

</div>

</div>

---

## How They Answer Real Questions

<div class="qa-section">

### Q1: "How does our system handle email notifications for failed transactions?"

<div class="qa-row">

<div class="qa-box highlight">
<div class="qa-tool">TWEEZR</div>
<div class="qa-response specific">
When validation fails in `▸ TXN_VALIDATE`, it calls `▸ FAIL_HANDLER` which triggers `▸ MSG_ROUTER` to send via `🗄 EMAIL_SVC`.

**Evidence:** 12 code references with line numbers
</div>
<div class="qa-verdict pass">✓ Complete call chain with evidence</div>
</div>

<div class="qa-box">
<div class="qa-tool">Copilot</div>
<div class="qa-response generic">
"The system likely uses an event-driven architecture where failed transactions trigger notification services. Check your email configuration and error handling. Look for event listeners that subscribe to transaction failure events."
</div>
<div class="qa-verdict fail">❌ Generic - no actual programs or code flow</div>
</div>

<div class="qa-box">
<div class="qa-tool">CAST</div>
<div class="qa-response vague">
"Which programs? Specify the transaction modules you want to analyze. Navigate the dependency graph manually to find email flows."
</div>
<div class="qa-verdict fail">❌ Needs manual navigation - you find the answer</div>
</div>

</div>

### Q2: "We need to add joint account functionality. What's the effort?"

<div class="qa-row">

<div class="qa-box highlight">
<div class="qa-tool">TWEEZR</div>
<div class="qa-response specific">
Account modules `▸ ACCT01`, `▸ ACCT15R`, `▸ ACCT_MAINT` need updates. Customer linkage `▸ CUST_LINK`, `▸ CUST_JOIN` must change. Authorization `▸ AUTH_CHK`, `▸ AUTH_DUAL`, `▸ AUTH_VALID` require new rules. Batch jobs `⟲ NIGHTLY_BAL`, `⟲ STMT_GEN`, `⟲ ACCT_AGG` need rework.

**8 programs | 3 batch jobs | 47 test paths | 3-4 weeks**
</div>
<div class="qa-verdict pass">✓ Quantified effort with risk score</div>
</div>

<div class="qa-box">
<div class="qa-tool">Copilot</div>
<div class="qa-response generic">
"Modify your account model to support multiple owners, update authentication logic, and adjust authorization. Consider a many-to-many relationship. You'll also need to update reporting and compliance modules."
</div>
<div class="qa-verdict fail">❌ Textbook answer - ignores your actual system</div>
</div>

<div class="qa-box">
<div class="qa-tool">CAST</div>
<div class="qa-response vague">
"This is a business question. CAST shows account and customer modules in architecture view, but you manually assess impact, estimate effort, and plan implementation."
</div>
<div class="qa-verdict fail">❌ No effort estimation - analysis only</div>
</div>

</div>

</div>
