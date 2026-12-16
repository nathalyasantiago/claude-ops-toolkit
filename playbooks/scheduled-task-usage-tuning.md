# Tuning scheduled AI tasks to fit a usage limit

**Type:** playbook

## Situation
Seven recurring Claude tasks ran on one person's seat. One week the seat hit its usage limit, and everything stopped together.

## What we did
1. **Paused everything except the one task the team reads every morning**, to stop the bleeding without breaking the main ritual.
2. **Listed every task with its runs per week** and asked of each: does it need to run this often? Does it need the biggest model?
3. **Changes applied:**
   - The thread sync went from hourly every day to every 2 hours on weekdays only.
   - The blocked-request nudge was **merged into the daily digest run** (same data, one read instead of two).
   - The usage log went from daily to weekly.
   - Simple filtering-and-template tasks moved to a smaller model.
   - The pre-triage kept its twice-daily schedule (high value, short runs).
4. **Result:** roughly 199 runs per week down to about 46, with no feature removed.
5. Measured usage for a week before asking for a bigger seat. It was enough.

## Principles
- Merge tasks that read the same data.
- Match the schedule to how fast the data changes and how fast someone acts on it.
- Use the smallest model that does the job; keep the large one for reading and judgment.
- Keep ownership in one place rather than spreading tasks across other people's seats to dodge limits.
- Recurring tasks must run with automatic approval. If a task needs a human click every run, either give it standing approval or do not build it.
