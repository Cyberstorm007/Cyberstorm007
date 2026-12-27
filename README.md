# Jesse Powers Injety · Cyberstorm007

I build tools for industrial automation and data quality. My focus is making operational data easier to check before it reaches a dashboard or an importer.

## Defensive security and resilience

| Project | Question it answers |
| --- | --- |
| [GrantWeave](https://github.com/Cyberstorm007/grantweave) | Which group gives someone a permission, and would removing that group actually revoke it? |
| [ClockBraid](https://github.com/Cyberstorm007/clockbraid) | Which events can we confidently put in order when device clocks disagree? |
| [SparePath](https://github.com/Cyberstorm007/sparepath) | Can the same spare cover two outages at once? |

All three run locally with synthetic examples and require no credentials.

## Community projects

These Python tools include runnable offline examples and tests. Each works with the standard library.

| Project | What you can try |
| --- | --- |
| [Spring Coordinator](https://github.com/Cyberstorm007/spring-coordinator) | Claim dependent tasks across local workers and recover expired assignments. |
| [TokenScope Community](https://github.com/Cyberstorm007/tokenscope-community) | Replay pool prices with delayed paper fills and inspect drawdown. |
| [SpringPool ERP Community](https://github.com/Cyberstorm007/springpool-erp-community) | Record stock, invoices and work shifts in a local SQLite register. |
| [ContactScout Community](https://github.com/Cyberstorm007/contactscout-community) | Extract role mailboxes and contact links from saved business pages. |

## Automation and data quality

- [SourceBadge](https://github.com/Cyberstorm007/sourcebadge) checks source files for missing attribution comments. My projects use the mark `Cyberstorm007 | github.com/Cyberstorm007`.
- [LoopScale](https://github.com/Cyberstorm007/loopscale) converts recorded sensor readings to engineering units and flags out-of-range values.
- [CycleLedger](https://github.com/Cyberstorm007/cycleledger) measures cycle times by machine and highlights unfinished cycles.
- [StepTrace](https://github.com/Cyberstorm007/steptrace) measures rise time, overshoot and settling time from recorded step responses.
- [StopLog](https://github.com/Cyberstorm007/stoplog) combines overlapping maintenance tickets to calculate equipment downtime.
- [Column Watch](https://github.com/Cyberstorm007/column-watch) compares CSV exports and flags changes that could break an import.
- [FieldKit CLI](https://github.com/Cyberstorm007/fieldkit-cli) checks time series, shift logs, ledger entries and contact lists, and plans tasks from their dependencies.
- [SpringPool backend](https://github.com/Cyberstorm007/springpool-backend) is a Node.js and Express service for ERP workflows.

## Collaborate

Found an export that breaks a tool? Open an issue in its repository with a small synthetic example, the command you ran and the output you expected. Please remove private records and credentials first.
