# Trace the impact of a change

1. Build the model before editing. On an unfamiliar path, explore read-only: entry points, runtime flow, the owner of each piece of state and the layer the change belongs in. Write the model in a few lines. Use a read-only subagent when exploration would flood the main context.
2. Read the change, including what it now does differently that the diff does not spell out. List the symbols it adds, changes and deletes.
3. Find the one fact the change is safe because of, such as "this call only drops cache entries that are already dead". If it holds, most risky cases clear at once. Spend time here, not on a long list of possibilities.
4. Look where a symbol search stops: the source and pinned version of each called library and any local patch, execution timing such as microtasks, teardown and retries, serialized forms such as API responses, database columns and wire formats read by other code or languages, feature flags and consumers several hops downstream.
5. Push each load-bearing fact as far down this ladder as is cheap, and record where it stopped:
   1. Asserted.
   2. Cited at a real `file:line` or in the library source.
   3. Walked: the failure path, traced step by step, does not reach.
   4. Ran: a script or test calls the real code and fails loudly if the fact is wrong.
   5. Reproduced in the running application.
6. For a critical change, prove the safety fact at step 4 or 5. Usually this is one small script that imports the shipped library and calls the exact function in question.

Report what the change does, the safety fact with its step and proof or the word unproven, each confirmed risk with its mechanism, `file:line`, likelihood, cost and check, the risks cleared and why, and the cheapest test that would catch the real bug before merge. Never invent a caller or an API. A search that finds nothing is still a result. Strip private details before posting anywhere public.

Adapted from pstack's **how** and **blast-radius** skills. See the [notice](../NOTICE.md).
