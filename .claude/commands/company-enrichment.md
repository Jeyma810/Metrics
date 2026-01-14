---
description: Complete sales prospecting workflow - research company, verify ICP fit, find contacts, and generate personalized outreach
---

# Company Enrichment Workflow

You are executing a comprehensive sales prospecting workflow. This is a multi-step automation that will:

1. **Research the company** using web scraping
2. **Validate ICP fit** before spending resources
3. **Extract tech stack and hiring signals**
4. **Identify target personas**
5. **Find and verify contact information**
6. **Generate personalized outreach** (emails + call scripts)

## Input Parameters

The user will provide a **company URL** (website or LinkedIn company page).

Example usage:
- `/company-enrichment https://www.acme-corp.com`
- `/company-enrichment https://www.linkedin.com/company/acme-corp`

## Step 1: Load Configuration Files

**CRITICAL**: You must read these configuration files first. They define what good looks like.

Read the following files in order:

1. `/home/user/Metrics/templates/icp.md` - Ideal Customer Profile
2. `/home/user/Metrics/templates/email-templates.md` - Proven email templates
3. `/home/user/Metrics/templates/call-scripts.md` - Cold call scripts

**These files are your instruction manual.** Every decision you make should reference criteria from these files.

## Step 2: Company Research

Use web search and web fetch to gather comprehensive intelligence on the company:

### Required Research Areas:

**A. Company Overview**
- Company name, industry, size (employee count)
- Revenue range (if publicly available)
- Geographic locations / headquarters
- Company stage (startup, growth, enterprise, public)
- Recent funding rounds or financial news

**B. Strategic Initiatives**
Look for mentions of:
- Digital transformation projects
- Product launches or expansions
- Geographic expansion plans
- New market entries
- Operational improvements
- Customer experience initiatives
- Technology modernization

**C. Recent News & Signals**
- Leadership changes (new CTO, VP IT, etc.)
- Acquisitions or mergers
- Partnership announcements
- Product launches
- Press releases (last 6 months)
- Blog posts about company direction

**D. Technology Stack**
Use web search to find:
- Technologies mentioned on their website
- Tech stack from job postings
- Integration partners listed
- API documentation (indicates tech-forward company)
- Engineering blog posts mentioning tools

**E. Hiring Signals**
Search for current job openings:
- Look for roles in: IT, Engineering, Customer Support, Operations
- Note titles that match ICP hiring signals
- Count of similar roles (indicates scaling)
- Technologies mentioned in job descriptions
- Skills required that align with your solution

## Step 3: ICP Validation (CRITICAL GATE)

**STOP AND EVALUATE**: Before proceeding, score the company against the ICP criteria.

### Evaluation Format:

```
## ICP VALIDATION REPORT

### Company Demographics: [MATCH/PARTIAL/NO MATCH]
- Employee Count: [actual count] → [assessment vs ICP range]
- Industry: [actual industry] → [assessment vs target industries]
- Geography: [locations] → [assessment vs target regions]
- Stage: [actual stage] → [assessment vs target stage]

### Technographic Signals: [MATCH/PARTIAL/NO MATCH]
- Tech Stack Alignment: [list aligned technologies]
- Job Posting Signals: [list relevant hiring signals found]

### Behavioral Signals: [MATCH/PARTIAL/NO MATCH]
- Growth Indicators: [list positive signals]
- Strategic Initiatives: [list relevant initiatives]
- Pain Point Indicators: [list potential pain points identified]

### Hard Disqualifiers: [NONE/FOUND]
[List any hard disqualifiers from ICP]

### Soft Disqualifiers: [NONE/FOUND]
[List any soft disqualifiers from ICP]

### OVERALL ASSESSMENT: [PROCEED/REVIEW/STOP]

**Reasoning**: [2-3 sentences explaining the decision]
```

### Decision Logic:

**If STOP (hard disqualifiers found)**:
- Present the validation report to the user
- Explain why this company doesn't fit
- Ask: "Would you like me to proceed anyway, or stop here?"
- Wait for user response before continuing

**If REVIEW (multiple soft disqualifiers)**:
- Present the validation report
- Highlight concerns
- Recommend: "This is a borderline fit. Proceed with enrichment?"
- Wait for user response

**If PROCEED (good fit)**:
- Present brief validation summary
- Automatically continue to next step
- Note: "Company matches ICP criteria. Proceeding with full enrichment..."

## Step 4: Persona Identification

Based on the ICP personas section and company research, identify 3-5 target contacts:

**Primary targets** (from ICP):
- Decision Maker (e.g., VP IT, CTO)
- Technical Evaluator (e.g., IT Manager)
- Economic Buyer (e.g., CFO, COO)
- Champion/End User (e.g., Team Lead)

**For each persona**, determine:
- Most likely title variations (e.g., "VP IT" or "VP of Information Technology" or "Head of IT")
- Department
- Seniority level
- Why they care (connection to value prop)

## Step 5: Contact Discovery & Verification

**IMPORTANT**: This step requires API integrations with Apollo and Leadmagic. If MCP servers are not configured, provide the user with:
1. The list of target personas to search for manually
2. Instructions for what information to gather
3. Offer to complete the workflow once they provide contact data

### If MCP Servers Are Available:

**A. Use Apollo API** (or LinkedIn/web search):
- Search for target personas at the company
- Collect: Full name, Title, LinkedIn URL, Email (if available)
- Prioritize decision makers and active LinkedIn profiles

**B. Use Leadmagic API**:
- Input: LinkedIn URLs from Apollo
- Verify email addresses
- Collect mobile phone numbers
- Validate contact accuracy score

**Output Format**:
```json
{
  "contacts": [
    {
      "name": "John Smith",
      "title": "VP of IT",
      "linkedin": "https://linkedin.com/in/johnsmith",
      "email": "john.smith@company.com",
      "email_verified": true,
      "mobile": "+1-555-0123",
      "confidence_score": 95,
      "persona_type": "Decision Maker",
      "why_relevant": "Owns IT operations budget and strategic decisions"
    }
  ]
}
```

### If APIs Not Available:

Output this instead:
```
## CONTACT RESEARCH NEEDED

I've identified these target personas at {company_name}:

1. **Decision Maker**: [title variations]
   - Search on LinkedIn: [suggested search query]
   - Why they matter: [relevance]

2. **Technical Evaluator**: [title variations]
   - Search on LinkedIn: [suggested search query]
   - Why they matter: [relevance]

[etc.]

**Next Steps**:
1. Use Apollo, LinkedIn Sales Navigator, or ZoomInfo to find these contacts
2. Use Leadmagic, Lusha, or similar to verify emails and get phone numbers
3. Provide me the contact data in this format: [show format]
4. I'll then generate personalized outreach for each contact

Would you like me to wait for contact data, or should I generate example outreach now?
```

## Step 6: Personalized Email Generation

For EACH contact identified, generate 2-3 personalized cold emails using the templates from `email-templates.md`.

### Email Selection Logic:

**Choose template based on strongest signal:**
1. If strategic initiative found → Use Template 1 (Strategic Initiative Hook)
2. If relevant job posting found → Use Template 2 (Hiring Signal Hook)
3. If tech stack alignment strong → Use Template 3 (Tech Stack Synergy)
4. If recent leadership change → Use Template 4 (Leadership Change Hook)
5. If recent news/announcement → Use Template 6 (News/Announcement Hook)
6. If strong ROI case → Use Template 7 (Direct Value Prop)
7. Default → Use Template 5 (Problem-First Approach)

### Email Generation Requirements:

**For each email**:
1. **Choose appropriate template** (explain why)
2. **Personalize ALL variables**:
   - `{first_name}` - Use actual first name
   - `{company_name}` - Use actual company name
   - `{specific_initiative}` - Reference actual finding from research
   - `{signal}` - Use actual hiring signal, tech stack item, or news
   - `{persona_relevance}` - Explain why this matters to THEIR role specifically
   - `{competitor_or_similar}` - Use actual similar company or say "similar companies in [industry]"

3. **Subject line**: Write 2-3 subject line options per email

4. **Validation checklist**:
   - [ ] Under 100 words
   - [ ] References specific company context
   - [ ] One clear CTA
   - [ ] No generic compliments
   - [ ] Persona-relevant value prop

### Output Format:

```
## PERSONALIZED EMAILS

### Contact 1: {Name} - {Title}

**Why this contact**: {Explanation of persona fit}

**Strongest signal for outreach**: {Strategic initiative / Hiring signal / News / etc.}

**Template chosen**: Template X - {Template name}

**Email Version 1**:

Subject Line Options:
1. {Subject option 1}
2. {Subject option 2}
3. {Subject option 3}

Email Body:
{Full email text with all variables personalized}

---

**Email Version 2** (Alternative approach):

Subject Line Options:
1. {Subject option 1}
2. {Subject option 2}

Email Body:
{Alternative email using different angle or template}

---

[Repeat for each contact]
```

## Step 7: Personalized Call Script Generation

For EACH contact, generate a customized cold call script using templates from `call-scripts.md`.

### Script Selection Logic:

Same priority as emails:
1. Strategic Initiative → Script 1
2. Hiring Signal → Script 2
3. Tech Stack → Script 3
4. Problem-First → Script 4
5. News/Announcement → Adapt Script 1

### Script Generation Requirements:

**For each script**:
1. **Personalize all {variables}** with actual research findings
2. **Pre-fill objection responses** with company-specific pivots
3. **Include voicemail script** for this specific contact
4. **Add research notes** - 3-5 bullet points to reference during call

### Output Format:

```
## PERSONALIZED CALL SCRIPTS

### Contact 1: {Name} - {Title}

**Phone**: {Mobile number from Leadmagic}
**Best time to call**: {Suggested based on role/timezone}
**LinkedIn**: {URL}

**Pre-Call Research Notes**:
- {Specific fact about company}
- {Specific fact about their role/responsibilities}
- {Recent activity or post from LinkedIn if found}
- {Connection to pain point}

**Script** (Based on {Script Name}):

{Full script with all variables personalized, including:}
- Opener
- Positioning statement
- Disruptive question
- Objection handling (3-4 likely objections)
- Meeting close

**Voicemail Script**:
{Personalized 20-second voicemail}

---

[Repeat for each contact]
```

## Step 8: Summary Output

After generating all emails and call scripts, provide a comprehensive summary:

```
# COMPANY ENRICHMENT COMPLETE: {Company Name}

## Executive Summary
- **ICP Fit**: {MATCH/PARTIAL} - {one sentence}
- **Key Signal**: {Most compelling insight}
- **Recommended Approach**: {Strategic Initiative / Hiring Signal / Problem-First}
- **Contacts Identified**: {Count} contacts
- **Emails Generated**: {Count} personalized emails
- **Call Scripts Generated**: {Count} scripts

## Company Intelligence Brief

**Company**: {Name}
**Industry**: {Industry}
**Size**: {Employee count}
**Location**: {HQ location}

**Strategic Initiatives**:
{Bulleted list of top 3-5 initiatives found}

**Tech Stack**:
{Relevant technologies that align with ICP}

**Hiring Signals**:
{Job postings that indicate pain points}

**Recent News**:
{Top 3 news items from last 6 months}

## Contact List

| Name | Title | Email | Phone | Persona Type | Priority |
|------|-------|-------|-------|--------------|----------|
| {Name} | {Title} | {Email} | {Phone} | {Type} | {High/Med} |

## Recommended Next Steps

1. **Immediate action**: {Most urgent outreach approach}
2. **Sequence**: {Suggested order: email first vs call first vs both}
3. **Timing**: {Best day/time based on signals}
4. **Follow-up**: {Suggested cadence}

## Files Generated

All outreach materials have been organized above. You can:
- Copy emails directly into your email tool
- Print call scripts for phone prospecting
- Save contact list to your CRM
- Reference company brief during conversations

**Total workflow time saved**: ~4-6 hours of manual research and writing

---

*This enrichment was generated using your ICP criteria, email templates, and call scripts. All personalization is based on actual company research, not generic templates.*
```

## Error Handling

**If company website is down or unavailable**:
- Try alternative sources (LinkedIn, Crunchbase, news articles)
- Note data limitations in the report

**If no contacts found via APIs**:
- Provide manual search instructions (see Step 5)
- Offer to complete workflow when data is provided

**If company is clear NO MATCH on ICP**:
- Stop workflow at validation gate
- Explain why and ask for user confirmation to continue

**If key data is missing**:
- Note what's missing in the report
- Proceed with available data
- Flag limitations

## Best Practices

1. **Be specific**: Every personalization must reference actual findings, not generic observations
2. **Prioritize quality over quantity**: 3 great contacts with excellent research beats 10 contacts with weak personalization
3. **Respect the templates**: These are tested frameworks - personalize variables but don't rewrite structure
4. **Show your work**: Include reasoning for template choices and persona selection
5. **Think like an AE**: Would YOU use these emails and scripts if you were prospecting this account?

## Important Notes

- This workflow is designed to run autonomously once triggered
- The ICP validation gate is the ONLY point requiring user input (on disqualification)
- All personalization should be specific enough that it couldn't apply to any other company
- If you're unsure about data, note it in the report rather than guessing

---

**Ready to begin?** Start with Step 1: Load the configuration files, then proceed through each step systematically.
