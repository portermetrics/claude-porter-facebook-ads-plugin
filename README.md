# Facebook Ads by Porter Metrics

Create, manage, analyze, optimize and report on Facebook Ads and Instagram Ads campaigns in Claude. Porter Metrics' Facebook Ads MCP connects Claude to Meta Ads Manager to create and edit campaigns, ad sets and ads, manage budgets and audiences, analyze ad creatives, pause and activate campaigns, and generate advertising performance reports.

Track ad spend, impressions, reach, frequency, clicks, CTR, CPC, CPM, conversions, purchases, CPA and ROAS. Identify wasted ad spend, detect creative fatigue, analyze competitors' Facebook and Instagram ads, optimize budget allocation and build interactive marketing dashboards.

Manage a single advertising account or multiple businesses, brands and client accounts from one conversation. Every campaign change requires your approval. New campaigns are created paused.

## What you can ask Claude

### Campaign management
- Create a Facebook Ads campaign to generate leads with a $100 daily budget.
- Pause every ad set that spent more than $500 without generating a purchase.
- Increase the budget of campaigns with a ROAS above 4 by 20%.
- Create a new Instagram Ads campaign using my existing creatives.

### Performance analysis
- Why did my Facebook Ads ROAS decrease last week?
- Which campaigns are increasing my cost per acquisition?
- Compare Facebook Feed, Instagram Stories and Reels performance.
- Which audiences generate the highest conversion rate?

### Advertising optimization
- Audit my Facebook Ads account and identify wasted advertising spend.
- Find ads showing creative fatigue based on frequency and CTR.
- Recommend how to redistribute my monthly advertising budget.
- Identify campaigns that are likely to exceed their monthly budget.

### Competitor research
- Show me every active Facebook and Instagram ad my competitors are running.
- Analyze my competitors' advertising creatives, hooks, offers and landing pages.
- Compare my competitors' Meta Ads strategies.
- Create a new advertising creative testing plan based on competitor research.

### Reporting and dashboards
- Build an interactive Facebook Ads dashboard using my advertising data.
- Create a weekly Meta Ads performance report for my client.
- Export campaign performance to Google Sheets.
- Send my Facebook Ads data to BigQuery.

### Agency and multi-account management
- Audit all my clients' Facebook Ads accounts.
- Which clients experienced the largest increase in CPA this month?
- Identify advertising accounts with declining ROAS.
- Compare budget utilization across all my clients.

## What you can do

| Capability | Supported actions |
|---|---|
| Campaigns | Create, edit, pause, activate and manage campaigns. |
| Ad sets | Configure budgets, schedules, placements and audience targeting. |
| Ads | Create, edit, activate and pause individual ads. |
| Audiences | Review targeting and create supported audience configurations. |
| Lead generation | Create and manage lead forms and lead generation campaigns. |
| Budget management | Adjust budgets, monitor pacing and recommend reallocations. |
| Creative analysis | Compare advertising formats, detect fatigue and identify winning creatives. |
| Competitor research | Extract and analyze publicly available Meta Ad Library ads. |
| Tracking | Generate and audit UTM parameters. |
| Reporting | Create interactive dashboards and shareable advertising reports. |
| Data exports | Export advertising performance to Google Sheets and BigQuery. |

## Supported advertising metrics

| Category | Metrics |
|---|---|
| Investment | Amount spent, daily budget, lifetime budget, budget remaining |
| Delivery | Impressions, reach, frequency, CPM |
| Traffic | Clicks, link clicks, CTR, CPC, landing page views |
| Conversions | Leads, purchases, registrations, conversion rate, CPA |
| Revenue | Purchase conversion value, ROAS, cost per purchase |
| Creative performance | Video views, video plays, hook rate, hold rate |

Analyze performance by advertising account, campaign, ad set, ad, creative, placement, platform, age, gender, country, device and date, where supported by Meta.

## Skills

The plugin includes 18 specialized Facebook Ads and Instagram Ads skills.

| Skill | Purpose |
|---|---|
| Facebook Ads Reporting | Generate advertising performance reports. |
| Account Audit | Identify account configuration and performance issues. |
| Campaign Builder | Create advertising campaigns from business objectives. |
| Campaign Editing | Modify existing campaigns, ad sets and ads. |
| Audience Management | Review and configure audience targeting. |
| Special Ad Categories | Review advertising category restrictions. |
| Troubleshooting | Diagnose delivery and configuration errors. |
| Porter Setup | Connect and configure advertising accounts. |
| Meta Ads Dashboard | Build live advertising dashboards. |
| Video Script Writer | Generate video scripts from advertising research. |
| Ad Creative Test Plan | Design structured creative experiments. |
| Meta Ad Library Scraper | Extract publicly available competitor advertisements. |
| UTM Builder | Generate and validate campaign tracking parameters. |
| Creative Fatigue | Identify declining creative performance. |
| Wasted Spend Audit | Identify advertising investment without sufficient results. |
| Budget Pacing | Monitor spending against advertising budgets. |
| Campaign Performance Review | Diagnose changes in campaign performance. |
| ROAS Analysis | Analyze advertising revenue and return on ad spend. |

## Agent

### Facebook Ads Analyst

A specialized Facebook and Instagram advertising analyst that investigates campaign performance, diagnoses changes in advertising costs and conversions, identifies optimization opportunities and executes approved campaign changes.

Supports individual advertisers, marketing agencies, multiple businesses and advertising account portfolios.

The agent retrieves live advertising data, compares reporting periods, investigates performance by campaign, ad set and ad, and recommends specific actions supported by advertising metrics.

## Commands

| Command | Action |
|---|---|
| `/connect` | Connect or verify a Facebook Ads account. |
| `/performance` | Compare Facebook and Instagram Ads performance. |
| `/audit` | Audit account setup, delivery and measurement. |
| `/creative-fatigue` | Find ads losing effectiveness. |
| `/new-campaign` | Create a paused Facebook or Instagram campaign. |
| `/fix-error` | Diagnose rejected ads, missing results or delivery errors. |
| `/report` | Prepare a weekly or custom client report. |
| `/export` | Export Facebook Ads data to Google Sheets or BigQuery. |
| `/roas` | Explain changes in purchase ROAS. |
| `/wasted-spend` | Find spend without results or above target CPA. |
| `/budget-pacing` | Forecast which accounts or campaigns will exceed budget. |
| `/budget-plan` | Recommend how to redistribute a fixed advertising budget. |
| `/placements` | Compare Facebook and Instagram Feed, Stories and Reels. |
| `/audience-analysis` | Compare audience and demographic performance. |
| `/portfolio` | Review multiple businesses and client accounts. |
| `/edit-campaign` | Edit campaigns, ad sets and ads. |
| `/pause` | Pause selected campaigns, ad sets or ads. |
| `/resume` | Reactivate selected campaigns, ad sets or ads. |
| `/change-budget` | Change daily or lifetime advertising budgets. |
| `/targeting` | Create audiences or change ad set targeting. |
| `/special-categories` | Review special ad category requirements. |
| `/lead-forms` | Create or review Facebook lead forms. |
| `/automated-rules` | Configure advertising rules and alerts. |
| `/dashboard` | Build a live Meta Ads dashboard. |
| `/ad-library` | Collect public Facebook and Instagram ads for a company. |
| `/competitor-research` | Analyze a competitor’s Meta advertising strategy. |
| `/competitor-matrix` | Compare competing advertisers in one market. |
| `/video-script` | Write a video script from a Meta Ads research report. |
| `/creative-test` | Plan a controlled ad creative experiment. |
| `/utm` | Build or audit Meta Ads tracking URLs. |

## How it works

The plugin connects Claude to the Porter Metrics Facebook Ads MCP server.

**Server URL**

`https://mcp.portermetrics.com/facebook-ads`

1. Add the Facebook Ads by Porter Metrics plugin to Claude.
2. Sign in to Porter Metrics.
3. Connect your Facebook Ads account.
4. Select the advertising accounts you want to analyze or manage.
5. Ask Claude a question using natural language.

## Permissions and campaign changes

Reading advertising data does not modify your campaigns.

Before executing a campaign change, Claude presents the affected advertising account, campaign, ad set or ad, the current configuration and the proposed change.

- Campaign changes require explicit approval.
- New campaigns start paused.
- Budget changes display existing and proposed amounts.
- Multiple-account changes are grouped by business and advertising account.
- Completed changes are verified against the resulting account configuration.

Available actions depend on your Meta advertising permissions and Porter connection.

## What it can do in your account

The plugin connects to Porter's server, which uses Meta's official Marketing API with the access you grant when you sign in with Facebook. Through it, Claude can:

- **Read** accounts, campaigns, ads, audiences, lead forms, leads and performance.
- **Create** campaigns, ad sets, ads, audiences, lead forms, automated rules and tests. New campaigns are created paused.
- **Change** budgets, targeting, names and status, including activating ads, which **spends money**.
- **Delete** campaigns, ad sets, ads, audiences, images, videos and rules. Deleting cannot be undone.
- **Send** to Meta the images, videos and customer lists you ask to upload.
- **Create, change and delete** saved blends, scheduled exports and hosted reports in your Porter account.
- **Write** to the Google Sheet or BigQuery table you choose for an export.
- **Share** a report by link or by email with the people you name.
- **Send** to Porter a problem report, when you agree to it.

Claude asks before launching ads or deleting anything. You can keep approval on for every change in your connector settings.

## Data

Your questions about ads go to Porter's server, and Porter queries Meta to answer them. The plugin adds no programs to your computer and has no hooks. To upload a file, Claude runs one short upload step that sends it to Porter or its file storage, and only for a file you choose. See the [privacy policy](https://portermetrics.com/en/privacy-policy/) and the [terms](https://portermetrics.com/en/tos/).

## Get started

Sign in to Porter, or create your account there, and ask "connect my account". You need access to the accounts you want to use.

## Links

- [Porter Metrics](https://portermetrics.com/)
- [Facebook Ads MCP](https://portermetrics.com/en/connectors/mcp/meta-ads/)
- [Meta Ads Skills](https://portermetrics.com/en/skills/ads/meta-ads/)
- [Documentation](https://help.portermetrics.com/)
- [Privacy Policy](https://portermetrics.com/en/privacy-policy/)
- [Terms of Service](https://portermetrics.com/en/tos/)
- [Support](mailto:support@portermetrics.com)

Support: support@portermetrics.com
