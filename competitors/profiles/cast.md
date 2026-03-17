# CAST Highlight — Competitor Profile

**Category:** Deterministic Analysis & Code Mapping
**Tier:** 1 (Direct Sales Encounter)
**Sales Encounters:** Leumi, Mizrahi, Kyndryl

---

## Company Overview

- **Company:** CAST Software
- **URL:** https://www.castsoftware.com/
- **Pricing:** $0.024-0.03/LOC (nearly 2x Tweezr's $0.013/LOC)

## Website Messaging & Taglines

- **Primary tagline:** "Software Intelligence" / "Measure and improve your software"
- **Positioning:** Industry-leading static analysis and portfolio management platform for enterprise software
- **Core claim:** Complete system model with architectural layers and portfolio-level governance

## SEO Keywords They Target

- Software intelligence
- application modernization
- technical debt management
- code quality analysis
- software architecture analysis
- CAST Highlight
- legacy modernization assessment
- portfolio analysis

## How They Position

- Enterprise-grade static analysis platform with deep architectural understanding
- Portfolio-level visibility across entire application estates
- Architectural governance with quality gates and dashboards
- Strong dependency mapping and dead code detection
- Industry-standard parser for mainframe languages (COBOL, PL/I)

## Strengths

- **Industry-leading system model** — complete with architectural layers and portfolio view
- **Best-in-class dead code detection** — portfolio-level with confidence scoring
- **Strong data flow analysis** — comprehensive across entire portfolio
- **Deep static analysis** — strong pattern recognition for architectural styles and anti-patterns
- **CI/CD integration** — strong quality gates
- **On-premise deployment** — full data control
- **Established market position** — well-known in enterprise modernization

## Weaknesses (Tweezr Advantages)

- **Analysis only, no execution** — shows structure but doesn't guide implementation steps
- **No guided change workflow** — requires manual interpretation and translation to action
- **No AI-powered code generation** — no generative capabilities (AI used mainly for similarity detection)
- **No agentic workflows** — requires manual query construction for impact analysis
- **No test generation** — no automated test creation capabilities
- **No change-specific verification** — can validate architectural rules but not change-specific outcomes
- **No effort estimation** — provides analysis but can't quantify change effort
- **Higher price point** — $0.024-0.03/LOC vs Tweezr's $0.013/LOC
- **Slower time to value** — 8-12 weeks for full portfolio analysis vs Tweezr's 2-4 weeks

## Tweezr Sales Positioning

> "CAST gives you a great map of your system, but maps don't make changes. Tweezr takes CAST's deep analysis and adds an AI-powered workflow that guides your team from impact analysis to safe execution."

## Key Comparison

| Capability | CAST | Tweezr |
|-----------|------|--------|
| Complete system model | Best-in-class portfolio view | Full call graph, data flow, control flow |
| Impact analysis | Strong but requires manual query construction | Deterministic with precise dependency chains |
| Business rule extraction | Can identify complex logic, no semantic understanding | Automated discovery from decision tables and conditions |
| Guided change process | No — provides insights only | End-to-end: Analyze > Plan > Execute > Test > Verify |
| Test generation | None | Impact-driven test generation for affected paths |
| AI capabilities | Minimal (similarity detection) | Domain-specialized AI with agentic workflows |
| Pricing | $0.024-0.03/LOC | $0.013/LOC |
| Time to value | 8-12 weeks | 2-4 weeks |

## How Real Questions Are Answered Differently

**Q: "How does our system handle email notifications for failed transactions?"**
- **CAST:** "Which programs? Specify the transaction modules you want to analyze. Navigate the dependency graph manually to find email flows."
- **Tweezr:** Complete call chain with evidence — 12 code references with line numbers showing the full flow from TXN_VALIDATE through FAIL_HANDLER to MSG_ROUTER and EMAIL_SVC.

**Q: "We need to add joint account functionality. What's the effort?"**
- **CAST:** "This is a business question. CAST shows account and customer modules in architecture view, but you manually assess impact, estimate effort, and plan implementation."
- **Tweezr:** Quantified answer — 8 programs, 3 batch jobs, 47 test paths, 3-4 weeks, with specific program names and risk scores.
