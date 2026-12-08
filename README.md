# Root cause analysis: three marketplace problems

Three root cause analyses (RCAs) of real operations problems on a marketplace of customers, vendors, and riders. The first two led to shipped fixes. The third is still being solved, so it shows how I analyse a problem before a fix exists.

**Live page:** https://cindyashley-ke.github.io/root-cause-analysis/

## The three analyses

| # | Problem | Root cause | Status |
|---|---|---|---|
| 1 | Orders marked delivered but never received | Payout depended on a status only the rider could set, with no customer confirmation | Fixed with a delivery code and a withdrawal threshold |
| 2 | Cancelled orders never refunded | The refund depended on a person remembering, because the system did not trigger it on cancellation | Fixed with automatic refunds |
| 3 | Slow order acceptance by vendors and riders | Orders arrive unevenly, so vendors and riders do not keep their apps open, and nothing times out or reroutes an unanswered request | Working analysis, with an evidence plan and options to test |

## How each analysis is structured

1. Problem statement and impact
2. Evidence, with no invented numbers
3. The 5 Whys, asked until the cause is something a process or system change can fix
4. One root cause
5. Fix and prevention, or options to test
6. How I know it worked, or how I would measure it
7. A one-line lesson

## What they have in common

All three came from a process that trusted one person to act, with no check and no fallback. The fixes follow one pattern: verify with the other party, trigger from the event, or add a time limit and a fallback.

## About the page

A single `index.html` with no frameworks. It has tabs to switch between the three analyses, and works in light and dark mode and on phones. No customer, vendor, or rider data appears anywhere.

## Author

Cindy Ashley, IT Support and Operations Officer. Part of my product operations portfolio: https://cindyashley-ke.github.io/
