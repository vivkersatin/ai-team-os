---
name: simulation-economy-balance
description: Check income, spending, maintenance, growth brakes and construction pace of a simulation before adding features.
---

# Simulation Economy Balance

## Audit the loop before adding features

- List every income source with its rate per game period, every spending outlet with its price, and every recurring cost such as maintenance, wages or upkeep, using the current saved state rather than design intentions.

- Compare total income per period with total spending a player or the simulation itself can actually make per period, and treat a large persistent surplus as a design defect even when each feature looks fine alone.

- Project the currency balance across a realistic horizon at current rates, and name the point where saving stops mattering because the balance already covers every remaining purchase.

- Check what happens after the largest planned purchase is finished, and require a next sink, an upgrade path or a deliberate end state before calling the loop closed.

## Price new content against the loop

- Give every new building, unit or feature a build cost, a recurring cost, or a stated reason it is free, and do not add free income on top of an already surplus economy.

- Scale major purchases so reaching one takes a meaningful stretch of saving, and keep small recurring costs large enough in aggregate to matter against daily or seasonal income.

- Add growth brakes that stop expansion for a stated reason, such as housing, food, labour or service coverage, and surface that reason in plain language where the user can see it.

- Route surplus automatically into a long project, maintenance or another sink when the user is an observer rather than the manager, so the balance cannot simply pile up between visits.

## Keep the pace believable

- Compare how long major construction, growth and research take against the reference game or real process the user knows, and treat finishing a landmark project in a tiny fraction of that time as a defect even when the economy balances.

- Cap offline catch-up and per-period progress so returning after an absence advances the world by a believable amount rather than completing eras between visits.

- Check the time from a fresh start to the first major milestone and to the largest project in the fast-forward run, and slow production, construction or unlock rates when either arrives before the user has had time to observe the stages between.

- Surface what is currently being built, how long it will take and what it is waiting on, so a slow pace reads as real work in progress rather than a stalled simulation.

## Verify by simulating, not by inspecting

- Run the simulation forward through many periods with no intervention and read the resulting balance, population and stall reasons, rather than judging balance from the price list alone.

- Test the edges where the loop usually breaks, covering a rich late game, a poor early game, offline catch-up, and the period right after the biggest project completes.

- Report the income rate, the spending rate, the projected balance and the remaining sinks together whenever presenting new content, so a broken loop is visible before the user has to spot it.

- Fix a surplus by adding sinks, maintenance or brakes before adding more income features, and re-run the projection after the fix to show the balance behaving.
