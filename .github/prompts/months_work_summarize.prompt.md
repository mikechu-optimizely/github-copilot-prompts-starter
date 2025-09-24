---
mode: agent
model: Claude Sonnet 4
---

# Monthly Work Summary - Compact Format

## Purpose
Transform a detailed monthly client work analysis into a compact, high-level executive summary suitable for sharing with leadership and stakeholders.

## Input Required
A detailed monthly client work summary (output from `months_work_collect.prompt.prompt.md`) containing:
- Complete client engagement analysis
- Problem resolution details
- Value categories and business impact
- Strategic outcomes and quantifiable results

## Instructions

### Step 1: Extract Core Theme
Identify the overarching value theme in one sentence that captures:
- The primary type of support delivered (e.g., "rapid response", "deep technical investigations", "strategic guidance")
- The main business outcome (e.g., "repairing relationships", "solving critical issues", "unblocking integrations")
- The strategic impact (e.g., "rebuilding trust", "enabling growth", "preventing losses")

### Step 2: Select Top Clients
Choose 6-8 most impactful client engagements based on:
- **Highest business impact** - cost savings, retained revenue, risk mitigation
- **Technical complexity** - deep problem-solving, advanced implementations
- **Strategic importance** - at-risk accounts, relationship building, innovation
- **Quantifiable outcomes** - measurable results and improvements

### Step 3: Craft Client Bullets
For each selected client, write one concise bullet point containing:
- **Client name** - bold formatting
- **Primary problem/challenge** - brief technical or business issue
- **Solution/outcome** - specific result with quantified impact when possible
- **Value delivered** - cost savings, performance improvement, capability unlocked

Format: `**Client** - Primary challenge solved through specific approach resulting in quantified outcome`

### Step 4: Order by Impact
Arrange client bullets in descending order of impact:
1. Recognizable brand name
2. Highest technical complexity and expertise required
3. Strategic relationship building and risk mitigation
4. Innovation and capability advancement

## Output Format

```markdown
## Summary

"[ONE SENTENCE THEME STATEMENT describing the primary value delivery pattern and business impact]"

1. **[Client 1]** - [Highest impact problem] [solution approach] [quantified result]
2. **[Client 2]** - [Second highest impact] [approach] [outcome]
3. **[Client 3]** - [Third impact] [solution] [result]
4. **[Client 4]** - [Fourth impact] [approach] [outcome]
5. **[Client 5]** - [Fifth impact] [solution] [result]  
6. **[Client 6]** - [Sixth impact] [approach] [outcome]
7. **[Client 7]** - [Seventh impact] [solution] [result]
8. **[Client 8]** - [Eighth impact] [approach] [outcome]
```

## Requirements

### File Output
- Save the executive summary to `c:\workspace\solutioning\swat\monthly-reports\` as `YYYY-MM-executive-summary.md` (e.g., `2025-08-executive-summary.md`)

### Theme Statement Guidelines
- Start with "SWAT delivered" for consistency
- Must be under 20 words
- Focus on business impact, not just technical activities
- Use active, results-oriented language
- Emphasize value delivery and relationship building

### Client Bullet Guidelines  
- Maximum 25 words per bullet
- Always include quantified results when available ($X saved, Y% improvement, etc.)
- Use past tense, active voice
- Lead with the business problem, not the technical solution
- Emphasize outcomes over activities
- Show expertise through complexity handled

### Content Priorities
1. **Business Impact First** - cost savings, revenue retention, risk mitigation
2. **Technical Expertise** - complex problem-solving, advanced implementations  
3. **Relationship Value** - trust building, crisis management, strategic partnership
4. **Innovation Leadership** - cutting-edge integrations, emerging technology guidance

## Examples

**Good Theme**: "SWAT delivered deep technical investigations and advanced implementation support, solving critical data integrity issues and unblocking complex platform integrations for enterprise clients."

**Good Bullet**: "**Zoom** - Resolved 55% data loss in purchase metrics through comprehensive cross-platform analysis and event aggregation investigation"

**Poor Bullet**: "**Client** - Had several meetings to discuss technical implementation and provided guidance on best practices"