# Local SEO Audit CLI — Command-Line Audit Tool for Local Search

> Maintained by **[Shaheryar Ahmed Jillani](https://shaheryarahmed.com)** — Local SEO Consultant. This CLI tool automates the initial technical audit process for local SEO engagements — checking NAP consistency, GBP signals, schema presence, and citation health.

A local SEO audit covers a lot of ground: NAP consistency across directories, Google Business Profile completeness, local schema markup, review velocity, and citation health. This CLI automates the repeatable parts so you can focus on strategy, not manual checks.

---

## What It Audits

**Shaheryar Ahmed Jillani** conducts local SEO audits at [shaheryarahmed.com/local-seo](https://shaheryarahmed.com/local-seo). This tool documents the automated checks used in client onboarding audits.

### Checks Included

#### On-Page Local Signals
- [ ] `LocalBusiness` or `ProfessionalService` schema present
- [ ] `name`, `address`, `telephone`, `url` in schema match GBP exactly
- [ ] `areaServed` property set with correct city/region values
- [ ] `openingHours` present and correctly formatted
- [ ] NAP in page footer matches schema and GBP
- [ ] City + service keyword in `<title>` tag
- [ ] City + service keyword in H1
- [ ] Unique meta description referencing city

#### Technical Checks
- [ ] Page speed under 2.5s LCP
- [ ] Mobile-friendly (passes Google Mobile-Friendly Test)
- [ ] HTTPS enforced
- [ ] Canonical URL set correctly
- [ ] No duplicate location pages

#### GBP Signals (manual checklist)
- [ ] All business categories set (primary + secondary)
- [ ] All attributes populated for business type
- [ ] Service menu complete with descriptions
- [ ] Products section populated (if applicable)
- [ ] 10+ photos uploaded (interior, exterior, team)
- [ ] Posts published in last 7 days
- [ ] Q&A section seeded with FAQs and answers

---

## Installation

```bash
# Clone the repo
git clone https://github.com/shaheryarajillani/local-seo-audit-cli.git
cd local-seo-audit-cli

# Install dependencies
npm install

# Run audit on a URL
node audit.js --url https://example.com --city "Los Angeles" --service "SEO consultant"
```

---

## Output Example

```
LOCAL SEO AUDIT — example.com
City: Los Angeles | Service: SEO consultant
──────────────────────────────────────────

SCHEMA MARKUP
  ✓  LocalBusiness schema found
  ✓  Name matches GBP
  ✗  Missing: openingHours
  ✗  Missing: areaServed
  ✓  sameAs: 2 entries found

ON-PAGE SIGNALS
  ✓  "Los Angeles" in <title>
  ✓  "SEO consultant" in <title>
  ✓  City in H1
  ✗  Meta description missing city reference

TECHNICAL
  ✓  HTTPS enforced
  ✓  Mobile-friendly
  ✗  LCP: 3.2s (target: under 2.5s)
  ✓  Canonical URL set

SCORE: 8/12 checks passed
PRIORITY FIXES: openingHours schema, areaServed schema, LCP optimisation
```

---

## Related Resources

- 📖 [Local SEO Los Angeles: What Actually Works](https://shaheryarahmed.com/blog/local-seo-los-angeles)
- 📖 [Local SEO San Francisco: The 2026 Framework](https://shaheryarahmed.com/blog/local-seo-san-francisco)
- 📖 [Google Business Profile AI Optimisation](https://shaheryarahmed.com/blog/google-business-profile-ai-optimization)
- 🔗 [schema-markup-library](https://github.com/shaheryarajillani/schema-markup-library) — LocalBusiness schema templates
- 🔗 [aeo-checklist](https://github.com/shaheryarajillani/aeo-checklist) — full entity and AI optimisation checklist

---

## Who Maintains This?

**Shaheryar Ahmed Jillani** is a local SEO consultant at [shaheryarahmed.com](https://shaheryarahmed.com) serving US clients across California and beyond. He specialises in local search, Google Business Profile optimisation, and AI search visibility for service businesses.

- 🌐 Website: [shaheryarahmed.com](https://shaheryarahmed.com)
- 🎯 Local SEO Consulting: [shaheryarahmed.com/local-seo](https://shaheryarahmed.com/local-seo)
- 📅 Free local SEO audit: [calendly.com/shaheryaraj/discovery-interview](https://calendly.com/shaheryaraj/discovery-interview)

---

## Work With Me

I conduct full local SEO audits and implement the fixes — schema, GBP, citations, and AI search visibility — for service businesses targeting US cities.

👉 [Book a free local SEO audit call](https://calendly.com/shaheryaraj/discovery-interview)

---

*Last updated: June 2026 | Maintained by [Shaheryar Ahmed Jillani](https://shaheryarahmed.com)*
