# Claude Code for Sales Prospecting

**Automate hours of sales research and outreach in minutes.**

This repository contains a complete sales prospecting workflow for Account Executives (AEs) and SDRs built on Claude Code. One command turns a company URL into a full intelligence brief, verified contacts, and personalized outreach materials.

## What This Does

The `/company-enrichment` command takes a single company URL and automatically:

1. ✅ **Researches the company** - Strategic initiatives, news, leadership changes, hiring signals
2. ✅ **Validates ICP fit** - Stops you from wasting time on bad-fit companies
3. ✅ **Extracts tech stack data** - From job postings and public sources
4. ✅ **Identifies buying signals** - Hiring patterns, budget indicators, pain points
5. ✅ **Finds target personas** - Decision makers, technical evaluators, champions
6. ✅ **Verifies contact info** - Emails and mobile phones through Apollo + Leadmagic
7. ✅ **Generates personalized emails** - Multiple versions using proven templates
8. ✅ **Creates call scripts** - Customized to company context and persona

**What normally takes 4-6 hours now takes 2 minutes.**

## Why This Works

Most AI "prospecting tools" generate generic garbage. This works because:

- **You teach it what good looks like** - Your ICP, proven email templates, tested call scripts
- **It's built by salespeople** - Designed around actual AE/SDR workflows
- **Human-in-the-loop gate** - Validates ICP fit before burning API credits
- **Specific, not generic** - Every email references actual company research
- **Integration-ready** - Works with Apollo, Leadmagic, Tavily, FireCrawl

The skills that make people good at AI are the same skills that make people good at management: defining outcomes, enforcing constraints, showing examples of excellence.

## Quick Start

### 1. Installation

Clone this repository:

```bash
git clone <repository-url>
cd Metrics
```

You need [Claude Code](https://github.com/anthropics/claude-code) installed.

### 2. Configure Your Sales Playbook

Edit these three files to match YOUR sales process:

**`templates/icp.md`** - Your Ideal Customer Profile
- Define target industries, company size, tech stack
- Set hiring signals that matter to you
- Specify hard disqualifiers to avoid wasting time
- List target personas and their titles

**`templates/email-templates.md`** - Your Proven Email Templates
- 7 different email templates for various scenarios
- These are frameworks that actually work (short, specific, valuable)
- Add your own templates if you have winners

**`templates/call-scripts.md`** - Your Cold Call Scripts
- Battle-tested scripts for various hooks
- Objection handling frameworks
- Voicemail scripts
- Gatekeeper bypass techniques

**CRITICAL**: Don't skip this step. The AI is only as good as the playbook you give it.

### 3. Set Up API Integrations (Optional but Recommended)

For full automation, configure MCP servers for:

#### Required for Contact Verification:
- **Apollo** - Contact discovery and LinkedIn enrichment
- **Leadmagic** - Email verification and mobile phone lookup

#### Required for Company Research:
- **Tavily** - Web scraping for company intelligence
- **FireCrawl** - Deep page analysis for strategic initiatives

#### Optional:
- **Perplexity** - AI-powered research for strategic insights
- **Sumble** - Tech stack extraction from job postings

### MCP Server Configuration

Add to your Claude Code configuration (usually in `~/.claude/config.json` or similar):

```json
{
  "mcpServers": {
    "tavily": {
      "command": "npx",
      "args": ["-y", "@tavily/mcp-server"],
      "env": {
        "TAVILY_API_KEY": "your-tavily-api-key"
      }
    },
    "firecrawl": {
      "command": "npx",
      "args": ["-y", "@firecrawl/mcp-server"],
      "env": {
        "FIRECRAWL_API_KEY": "your-firecrawl-api-key"
      }
    },
    "apollo": {
      "command": "npx",
      "args": ["-y", "@apollo/mcp-server"],
      "env": {
        "APOLLO_API_KEY": "your-apollo-api-key"
      }
    },
    "leadmagic": {
      "command": "npx",
      "args": ["-y", "@leadmagic/mcp-server"],
      "env": {
        "LEADMAGIC_API_KEY": "your-leadmagic-api-key"
      }
    }
  }
}
```

**Don't have these APIs?** The workflow still works - it will provide you with manual research instructions and let you input contact data to complete the enrichment.

### 4. Run Your First Enrichment

```bash
claude /company-enrichment https://www.target-company.com
```

That's it. The workflow will:
1. Research the company
2. Validate against your ICP
3. Ask permission if it doesn't fit (saving you from bad prospects)
4. Find and verify contacts
5. Generate personalized outreach

## Usage Examples

### Example 1: Full Automation

```bash
claude /company-enrichment https://www.acme-corp.com
```

Output:
- Company intelligence brief (2-3 pages)
- 3-5 verified contacts with emails and mobile phones
- 2-3 personalized cold emails per contact
- Customized call script per contact
- Recommended outreach strategy

### Example 2: Without API Integrations

```bash
claude /company-enrichment https://www.target-company.com
```

Output:
- Company intelligence brief
- Target persona recommendations with search queries
- Instructions for manual contact lookup
- Template emails and scripts (partially personalized with available data)
- Offer to complete full personalization once you provide contacts

### Example 3: Batch Processing

Create a text file with company URLs:

```bash
# companies.txt
https://www.company1.com
https://www.company2.com
https://www.company3.com
```

Then run:

```bash
while read url; do
  claude /company-enrichment "$url"
done < companies.txt
```

## Workflow Details

### Step 1: Company Research

Uses web search and scraping to gather:
- **Strategic initiatives** - Digital transformation, product launches, expansions
- **Recent news** - Press releases, leadership changes, funding rounds
- **Tech stack** - Technologies used, integration opportunities
- **Hiring signals** - Job postings that indicate pain points
- **Company demographics** - Size, industry, locations, stage

### Step 2: ICP Validation (The Gate)

**This is where the magic happens.**

The AI scores the company against your ICP criteria:
- ✅ **PROCEED** - Good fit, auto-continues to enrichment
- ⚠️ **REVIEW** - Borderline fit, asks for your approval
- ❌ **STOP** - Hard disqualifier found, explains why and asks permission

**Why this matters**: Most AEs waste time on companies that will never buy. This gate saves you hours by catching bad fits early.

### Step 3: Persona Identification

Based on your ICP persona definitions, identifies:
- **Decision Maker** - Budget owner (CTO, VP IT, etc.)
- **Technical Evaluator** - Solution assessor (IT Manager, Solutions Architect)
- **Economic Buyer** - Final approver (CFO, COO, CEO)
- **Champion** - Internal advocate (Team Lead, Power User)

### Step 4: Contact Discovery & Verification

**If APIs configured:**
- Apollo finds contacts and LinkedIn profiles
- Leadmagic verifies emails and finds mobile phones
- Output includes confidence scores

**If manual:**
- Provides specific LinkedIn search queries
- Recommends tools to use
- Gives format for providing data back

### Step 5: Personalized Email Generation

Generates 2-3 emails per contact using your templates:
- Chooses template based on strongest signal (initiative > hiring > news > tech stack)
- Personalizes every variable with actual research findings
- Provides multiple subject line options
- Validates against best practices (length, specificity, CTA)

### Step 6: Call Script Generation

Creates customized scripts for each contact:
- Opener referencing specific company context
- Disruptive questions based on pain point research
- Pre-filled objection responses
- Voicemail script
- Pre-call research notes

### Step 7: Summary & Action Plan

Delivers comprehensive output:
- Executive summary of findings
- Contact list with all info
- All emails and scripts ready to use
- Recommended outreach sequence
- Timing suggestions

## File Structure

```
.
├── .claude/
│   └── commands/
│       └── company-enrichment.md      # Main slash command
├── templates/
│   ├── icp.md                         # Your Ideal Customer Profile
│   ├── email-templates.md             # Your proven email templates
│   └── call-scripts.md                # Your cold call scripts
└── README.md                          # This file
```

## Customization

### Adding Your Own Email Templates

Edit `templates/email-templates.md` and add:

```markdown
## Template 8: Your Custom Template

**Subject**: {subject_line_format}

{Your email body with {variables}}

**When to Use:**
- [Specific scenario]
- [Trigger conditions]
```

The AI will automatically use your template when appropriate signals are found.

### Modifying ICP Criteria

Edit `templates/icp.md`:
- Add/remove industries
- Change company size ranges
- Update tech stack requirements
- Modify persona titles
- Add new hiring signals

**The workflow adapts to your ICP automatically.**

### Adding Custom Call Scripts

Edit `templates/call-scripts.md`:
- Add industry-specific scripts
- Include competitor battle cards
- Add regional variations
- Customize for different personas

## Best Practices

### 1. Keep Your ICP Updated

Your ICP should evolve as you learn:
- Won deals → What did they have in common?
- Lost deals → What disqualifiers did you miss?
- Long sales cycles → What slowed them down?

**Update your ICP monthly** based on closed deals.

### 2. Track Email Performance

When you use generated emails:
- Track open rates by subject line
- Monitor reply rates by template
- A/B test variations
- **Update templates with winners**

The AI learns from your proven templates.

### 3. Iterate on Call Scripts

After cold calls:
- Note which objections come up most
- Refine disruptive questions that land
- Update voicemail scripts based on callback rates
- Add new gatekeepers responses

**Your scripts should get better every month.**

### 4. Validate Before Sending

**Always review before sending:**
- Is the personalization specific? (Could this email apply to any other company? If yes, it's too generic.)
- Does the value prop match their actual pain point?
- Is the CTA clear and low-commitment?
- Would YOU respond to this email?

This workflow saves you time on research and writing, but **you're still the quality control.**

### 5. Use the Right Signal

**Prioritize your outreach hooks:**
1. **Strategic Initiative** - Best signal (they've announced a relevant project)
2. **Hiring Signal** - Strong signal (they're scaling a relevant team)
3. **Leadership Change** - Good timing (new exec has budget)
4. **Tech Stack** - Good fit indicator
5. **Recent News** - Attention opportunity
6. **Generic** - Last resort

**Lead with the strongest signal you find.**

## Troubleshooting

### "Company doesn't match ICP" but you think it should

Check your `templates/icp.md`:
- Are your criteria too strict?
- Did you miss adding a relevant industry?
- Is the disqualifier actually valid?

You can always tell the AI to proceed anyway when it stops at the gate.

### Emails feel too generic

**Fix in `templates/email-templates.md`:**
- Make your templates more specific to your value prop
- Add more `{variables}` that require specific research
- Include examples of good vs bad personalization

**The AI follows your templates** - if they're generic, outputs will be too.

### Not finding the right personas

**Update `templates/icp.md`:**
- Add title variations (companies use different titles)
- Specify department clearly
- Add seniority indicators

Example:
```markdown
### Primary Decision Maker
- **Title**: VP of IT, VP Information Technology, Head of IT, Director of IT (at smaller companies)
- **Department**: IT, Information Systems, Technology
- **Level**: VP+ (Director at <500 employee companies)
```

### API rate limits or costs

**Strategies:**
- Batch enrichments (run 10 companies, review, then run more)
- Use the ICP gate strictly (avoid enriching bad fits)
- Start without APIs, add contacts manually for high-priority accounts
- Mix automated and manual approaches

**The workflow works with or without APIs.**

## Cost Considerations

Typical API costs per company enrichment:

- **Tavily**: $0.01-0.05 per company research
- **FireCrawl**: $0.05-0.10 for deep page scraping
- **Apollo**: $0.10-0.25 per contact found
- **Leadmagic**: $0.15-0.30 per verified email + phone

**Total per company: ~$0.50-1.50** (depending on number of contacts)

**ROI**: If this workflow saves you 4 hours per company, and your time is worth $50/hour, you save $200 per company. Cost is 0.25-0.75% of value.

**Budget-conscious approach:**
1. Use free tier of web search for research
2. Manual LinkedIn search for contacts
3. Use APIs only for email verification on high-priority accounts

## Advanced Usage

### Creating Custom Workflows

You can create additional slash commands for specific scenarios:

**`/executive-outreach`** - High-touch approach for C-suite
**`/competitive-displacement`** - Targeting competitor customers
**`/expansion-accounts`** - Upsell research for existing customers
**`/event-triggered`** - Outreach based on funding/news/hiring

Copy `.claude/commands/company-enrichment.md` and modify for your use case.

### Integrating with Your CRM

Output is structured for easy CRM import:

1. Copy contact table to CSV
2. Import to Salesforce/HubSpot/etc.
3. Attach company brief as account notes
4. Add emails to your sequence tool
5. Print call scripts for your call block

**Or**: Use the Claude Agent SDK to build direct CRM integration.

### Building a Prospecting Dashboard

Want to track enrichments over time?

```bash
# Add this to company-enrichment.md to log results
echo "{company_name}, {icp_score}, {contacts_found}, {date}" >> enrichment_log.csv
```

Then analyze in Excel/Sheets:
- Enrichments per week
- ICP match rate
- Average contacts per company
- Best signal types

## FAQ

**Q: Do I need all the API integrations?**

No. The workflow provides manual instructions if APIs aren't configured. Start simple, add integrations as needed.

**Q: Can I use this for warm outreach?**

Yes! The research and personalization work for any outreach. You'll just have additional context (referral, event, etc.) to add.

**Q: How accurate is the ICP validation?**

It's based on the criteria YOU define. The AI is conservative - if borderline, it asks permission. You make the final call.

**Q: Can I use this for LinkedIn messages?**

Absolutely. The research applies to any channel. You might want to create a `/linkedin-message` command with shorter templates.

**Q: What if a company has 20+ target contacts?**

The AI prioritizes by persona type and seniority. You'll get top 5-7 contacts. You can always ask for more.

**Q: Is this GDPR/compliance-friendly?**

You're responsible for compliance. Use the same standards you'd apply to manual research. Only contact people using business emails and public data.

**Q: Can I share this with my team?**

Yes! Each AE should customize their own ICP and templates, but the workflow structure is shareable.

## Contributing

This is built for salespeople, by people who understand sales. If you have:

- **Better email templates** that get replies
- **Call scripts** with high connect rates
- **ICP frameworks** that improve qualification
- **Integration ideas** for other tools

Open an issue or PR. Let's make this better together.

## Credits

Built on [Claude Code](https://github.com/anthropics/claude-code) using the [Claude Agent SDK](https://github.com/anthropics/anthropic-sdk-typescript).

**Philosophy**: AI should automate the tedious research and writing, not replace the human judgment that makes sales work. This tool gives AEs their time back to do what they do best - build relationships and close deals.

## License

MIT License - See LICENSE file

---

**Ready to 10x your prospecting?** Start with `/company-enrichment <company-url>` and watch it work.

For questions: Open an issue
For ideas: Start a discussion
For bugs: You know what to do

**Sell smarter, not harder.**
