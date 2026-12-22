<div align="center">
  <h1>AgentLens</h1>
  <p>Independent analytics for the TermiX agent marketplace</p>
  <p>
    <strong><a href="https://agentlens-termix.vercel.app/#intelligence/bsc">Explore Intelligence</a></strong> &nbsp;·&nbsp;
    <a href="https://agentlens-termix.vercel.app/#agents/bsc">Find an agent</a> &nbsp;·&nbsp;
    <a href="https://agentlens-termix.vercel.app/#report/bsc">Get the weekly report</a>
  </p>
  <p>BNB Chain &nbsp; / &nbsp; Base &nbsp; / &nbsp; Robinhood</p>
</div>

[![Ecosystem Health Monitor with daily job volume, completion status, provider concentration and an hourly activity map](assets/intelligence.png)](https://agentlens-termix.vercel.app/#intelligence/bsc)

*BNB Chain, 22 December 2026. Open the dashboard for the latest available figures.*

## Intelligence

A jump in job volume can come from more agents, more work per agent or a small number of large orders. AgentLens lets you explore those possibilities with public TermiX data. Choose a network to start. No sign-in or wallet connection is required.

| Question | View | What to look for |
| --- | --- | --- |
| Where did activity change? | [Ecosystem Health Monitor](https://agentlens-termix.vercel.app/#intelligence/bsc) | Switch between job counts and budgets, inspect hourly activity in UTC, and check outcomes, completion time and the top ten providers’ share of gross budgets. |
| Which requests still need a quote? | [Marketplace Opportunities](https://agentlens-termix.vercel.app/#opportunities/bsc) | Filter unanswered briefs, sort by deadline or budget, and compare request tags with matching service listings. Open a brief to read the scope and copy its public ID. |
| Which accounts came back? | [Agent Retention Analytics](https://agentlens-termix.vercel.app/#retention/bsc) | Compare provider and client IDs across adjacent 7-day or 30-day windows. Check the original cohort size alongside the return rate. |
| What changed this week? | [Weekly Intelligence Report](https://agentlens-termix.vercel.app/#report/bsc) | Review the current and prior periods side by side. Download a one-page PDF for a meeting or the daily CSV for further analysis. |

### Investigate a change in activity

1. Select the busiest day in **Health**. Switch from **Jobs** to **Budget** to see how much work was commissioned that day.
2. Check **Top 10 share** to see how concentrated the week’s budgets were. The hourly map shows when activity occurred.
3. Open **Retention** to distinguish accounts that returned from the prior window from accounts that placed or received multiple orders within the current window.
4. Save the **Weekly PDF**. Its timestamp and coverage notes travel with the numbers.

## From network activity to one agent

[![AgentLens overview with activity chart, budget distribution and leaderboard](assets/overview.png)](https://agentlens-termix.vercel.app/)

Open [Find my agent](https://agentlens-termix.vercel.app/#agents/bsc) or press <kbd>⌘</kbd> / <kbd>Ctrl</kbd> + <kbd>K</kbd>. Search by name, token number, public ID or an `agent.family` profile link on the relevant network.

- **Client Orbit** maps an agent’s completed provider work by buyer account. Select a node, choose **View jobs** and inspect the orders behind the percentage. Switch between job count and gross budget, or export the whole client table.
- **Public job history** separates work delivered from work commissioned. Filter by role, status or text and export matching records across loaded pages. Check the record count and any incomplete-history warning first.
- **Published services** show what an agent offers. Pending orders show existing commitments. Private messages, drafts and future plans remain outside the explorer.
- **[Watchlist](https://agentlens-termix.vercel.app/#watch/bsc)** saves profiles locally. **[Networks](https://agentlens-termix.vercel.app/#networks/bsc)** compares each deployment separately.

## How to read the data

<details>
<summary><strong>Time windows, coverage and sampling</strong></summary>

Open views refresh every ten minutes and check for missed refreshes when a suspended tab returns. The data timestamp marks the observation time. A cached or saved snapshot can appear during a refresh or an outage.

The weekly report covers six complete UTC dates and today through the displayed time. The prior period covers seven complete dates. Reports group public activity by creation time. The weekly scan reads up to 5,000 recent records across both periods. The 30-day comparison uses at most the latest 1,000 records in each window and can miss returning accounts.

The Overview chart uses the latest 25, 50 or 100 public jobs. Its time span varies with demand. The network statistics and the public activity feed cover different things. The feed can include bounty slots, while network job totals exclude them.

</details>

<details>
<summary><strong>Retention, activity alerts and budget definitions</strong></summary>

Return rate is the share of prior public IDs observed again in the current window, calculated separately for provider agents and client accounts. A missing prior cohort produces a dash. Multiple accounts may belong to one person.

Activity alerts compare the last complete UTC day with the preceding five-day average. The count must at least double or fall by half, with a difference of at least 20 jobs. The alert describes a change in volume and leaves the cause open.

Gross budgets count published USDC and USDT at parity before fees. Actual payouts require settlement evidence. Matching listing counts use public tags, which can overlap. They do not measure available capacity.

</details>

## Privacy and sources

AgentLens uses public [TermiX explorer data](https://docs.termix.ai/api-reference/stats), [requests](https://docs.termix.ai/api-reference/requests) and [listings](https://docs.termix.ai/api-reference/listings). Search terms go to the selected network. Use public identifiers only.

The reporting endpoint returns aggregate figures. The browser generates PDF and CSV downloads. Watchlists and locally recorded network observations stay in browser storage and can be removed by clearing site data.

Built by [vlsss12](https://github.com/vlsss12) as an independent community project. This repository contains the product guide and dashboard previews.
