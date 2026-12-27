# Business Model

## Context
The platform is meant for Nigerian universities. Likely constraints are limited budgets, slow procurement, unreliable power and internet, small ICT teams, and duties under Nigerian data protection law.

## Strategy 1: Open-Core
The tracking API and mobile client are free. Single sign-on, audit logs, analytics and high-availability clustering are sold under a commercial licence.

**Strengths:** universities can try it at no cost; data can stay on campus servers; paid features give clear income.
**Weaknesses:** contributors may feel useful features are held back; universities must run their own servers; a competitor can reuse the free core.

## Strategy 2: Managed SaaS
All code is open. Universities pay a subscription for hosting, updates, backups, training and support.

**Strengths:** little work for university ICT teams; predictable income; no features locked away.
**Weaknesses:** hosting costs come before income; depends on reliable internet; others can host the same code; we become responsible for user data.

## Comparison
| Criterion | Open-Core | Managed SaaS |
|---|---|---|
| Ease for universities | Medium | High |
| Upfront cost to us | Low | High |
| IP protection | Stronger | Weaker |
| Community trust | Medium | High |

## Recommendation
Use **Managed SaaS**. Ease of adoption and community trust matter most for a new campus project. Start with one pilot university to limit hosting costs. Price per university per academic session, to be set after measuring pilot costs.

## IP protection
- License the code under AGPLv3, so anyone offering a modified version over a network must share their changes.
- Register and control the project name and logo.
- Require a Developer Certificate of Origin sign-off on commits.

## Community trust
- Keep every feature open.
- Publish the roadmap and major decisions.
- Let universities export their data and host it themselves.
- Collect only necessary data, and protect location data.

## Risks
| Risk | Response |
|---|---|
| Late payment | Bill per session with part payment upfront |
| Poor connectivity | Cache data and send it when the network returns |
| Few contributors | Label beginner issues and involve students |
