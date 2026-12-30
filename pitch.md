# SubnetPulse — pitch

**Track:** Tools and Infrastructure (monitoring & analytics)
**Live demo:** https://qinglongghw.github.io/subnetpulse/
**Repo:** https://github.com/qinglongghw/subnetpulse
**Demo video:** `demo.mp4` in repo root (36s)

## Problem
Subnet operators, miners and validators get raw metagraph tables, not answers:
Is this subnet healthy? Are emissions concentrating into a few miners? Which
validators disagree with consensus? Which miners are about to be deregistered?

## Solution
Paste/import a metagraph JSON export (Taostats shape or generic aliases) and
SubnetPulse computes, fully client-side with zero dependencies:

- **Health score 0–100** with a transparent breakdown (validator trust 25%,
  consensus 20%, incentive spread 20%, active miners 15%, stake spread 10%,
  safety 10%)
- **Concentration metrics**: miner-incentive HHI, stake HHI, top-miner share
- **Anomaly detection**: low validator trust/consensus, zero-reward miners,
  incentive/stake concentration, deregistration risk (`in_danger`)
- **Deregistration watchlist**: lowest-incentive non-immune miners, ranked
- **Snapshot diff**: joined/left UIDs and biggest incentive/emission moves
- **Markdown report export** for sharing in subnet channels

Sample subnet result: health 72/100, top miner share 34.0%, stake HHI 0.413,
10 anomalies flagged.

## Why it fits
Monitoring & analytics is exactly this track. No API key, no wallet, no cost;
data never leaves the browser/CLI, so any subnet team can use it today.

## Roadmap
Direct Taostats/Subtensor fetch by netuid, alert webhooks on new anomalies,
historical health-score charts across tempos.
