# Binary Search on Answer Pattern: How to Spot It, the One Template You Need, and 8 Problems That Use It (With the Bugs That Break Most Solutions)

If a problem asks you to minimize the maximum or maximize the minimum of something, and you can quickly check whether one specific value works, you have a binary search on the answer pattern. Instead of searching a sorted array, you binary search over the candidate answers themselves: a speed, a capacity, a number of days. The classic example is LeetCode 410 (Split Array Largest Sum), which looks like a dynamic programming problem with a tedious `dp[i][j]` and O(n²·k) runtime, but collapses to a simple greedy check plus O(log range) probes.

This article covers how the pattern works, the exact template for both "find minimum feasible" and "find maximum feasible" directions, a table of eight problems that share the same skeleton, and the specific bugs (including one real counterexample) that silently produce wrong answers.

**Quick pick if you're here to decide where to practice:** AlgoMonster teaches this as one of its ~48 reusable patterns with a free plan to start; Pro is **$99/year** or **$189 one-time lifetime**, both shown at 50% off on the pricing page, with no monthly option. 👉 [Check AlgoMonster's current plans and prices](https://algo.monster/subscribe?fpr=li69)

## AlgoMonster plans at a glance

| Plan | Price | Billing | What's included | Link |
| --- | --- | --- | --- | --- |
| Free | $0 | — | Free lessons, limited AI Assistant usage, community support | [Start free](https://algo.monster/subscribe?fpr=li69) |
| Pro Yearly | $99/year (shown at 50% off) | Annual | All Pro content: Core Patterns, Company Question Banks, AI Coding Interviews, Low-Level Design, Foundation, LLM Fundamentals, Agentic Workflows, free updates | [Get Pro Yearly](https://algo.monster/subscribe?fpr=li69) |
| Pro Lifetime | $189 one-time (shown at 50% off) | One-time | Same content as Yearly plus free updates, no renewals | [Get Pro Lifetime](https://algo.monster/subscribe?fpr=li69) |

Two billing facts worth knowing before you click: there is no monthly plan, and AlgoMonster's Terms and Conditions page had no refund or cancellation section when checked in October 2026. Users on its own forum report that cancelling stops only the next billing period and does not refund a charge already taken. If you buy yearly, set a calendar reminder before the renewal date. Also note the pricing page shows $99/year while AlgoMonster's own comparison blog post has listed $119 in places, so treat the checkout price as the final number. Partner courses like Quant SWE Interview Prep are sold separately either way.

## Why monotonicity is the whole game

The pattern rests on one property: feasibility is monotonic. If a capacity of X works, X + 1 also works, since a bigger budget can only make things easier. If X is too small, X − 1 is also too small. That means there's a sharp boundary between "too small" and "feasible," and binary search can find that boundary in O(log range) probes.

The smallest useful example makes this concrete. Given X = 101, find the largest n such that n² < X. The answer space is 0 to 101. Check n = 50: fails, so everything above 50 also fails. Check n = 25: passes. Check 12 (fails), 5 (passes), 8 (passes), 10 (passes), 11 (fails). Seven probes later you land on n = 10, instead of testing all 101 values linearly.

The same logic scales to interview problems. The feasibility check is usually an O(n) greedy scan, which is what turns a hard optimization problem into a series of trivial yes/no questions.

## The template: find the minimum feasible value

Use this version when the problem asks for the smallest value that still works (minimum speed, minimum capacity, smallest divisor):

python
lo, hi = smallest_possible_answer, largest_possible_answer
while lo < hi:
    mid = (lo + hi) // 2
    if feasible(mid):
        hi = mid          # mid might be the answer, keep it
    else:
        lo = mid + 1
return lo


The line `hi = mid` (not `mid - 1`) is where people lose answers. If mid happens to be exactly the boundary value and you discard it with `hi = mid - 1`, the answer is gone from the search space permanently, and the loop converges to something one off. This is one of the most common binary search bugs in general, and it applies here too.

For the opposite direction, when you want the **maximum feasible** value (maximize the minimum gap, maximize tastiness), flip everything:

python
while lo < hi:
    mid = (lo + hi + 1) // 2   # round UP
    if feasible(mid):
        lo = mid
    else:
        hi = mid - 1
return lo


The `+ 1` in the mid calculation is not cosmetic. Without it, when `hi = lo + 1`, `mid` equals `lo`. A feasible mid sets `lo = mid`, nothing moves, and the loop never terminates.

There's an equally valid second style using `l <= r` with an `ans` variable: on a valid mid, record `ans = mid` and shrink toward the side you want. Pick one style and stick with it; mixing the two in your head mid-interview is how off-by-one bugs happen.

## Real-number answers change three things

For continuous versions like minimizing the maximum distance between gas stations after adding k new ones (`lo = 0`, `hi = largest gap between consecutive stations`):

1. **`lo = mid` instead of `lo = mid + 1`**, because mid is a real number and you can't step past it.
2. **Loop a fixed number of times** rather than checking `lo < hi`, since floating-point equality is unreliable. After 100 iterations the range has shrunk by a factor of 2¹⁰⁰, which is more precision than any judge will ever check.
3. **Return `hi`, not `lo`.** In this setup hi stays on the feasible side; lo may end up in infeasible territory.

The feasibility check per candidate gap d: for each existing gap g, you need `ceil(g / d) - 1` new stations to break it into pieces no larger than d. If the total is within k, d is feasible.

## The problem family: one skeleton, different checks

Every problem in this table uses the identical loop above. Only the feasibility check changes.

| Problem | Binary search on | Feasibility check | Bounds |
| --- | --- | --- | --- |
| LC 410 Split Array Largest Sum | Max subarray sum cap | Greedy packing, count groups ≤ k | `[max(nums), sum(nums)]` |
| LC 875 Koko Eating Bananas | Eating speed | Sum of `ceil(pile / speed)` hours ≤ h | `[1, max(piles)]` |
| LC 1011 Capacity to Ship Packages | Ship capacity | Greedy loading, days used ≤ d | `[max(weights), sum(weights)]` |
| LC 1283 Smallest Divisor | Divisor | Sum of `ceil(x / div)` ≤ threshold | `[1, max(nums)]` |
| LC 1552 Magnetic Force Between Two Balls | Minimum gap | Sort, greedily place balls with gap ≥ mid, count ≥ k | `[1, 1e9]` |
| LC 2517 Maximum Tastiness of Candy Basket | Minimum gap | Identical to 1552 | `[1, max(stalls) − min(stalls)]` |
| LC 378 Kth Smallest in Sorted Matrix | The value itself | Count elements ≤ mid | `[min, max of matrix]` |
| LC 1482 Min Days to Make m Bouquets | Day (time) | Count adjacent bloomed streaks of k, bouquets ≥ m | `[min, max of bloomDay]` |

If you want to go beyond LeetCode, the pattern's oldest appearances are on SPOJ: Aggressive Cows, Painter Partition, EKO, and Prata and roti. Google Kickstart 2020 Round A Q3 is another classic. These predate the LeetCode versions and are good practice once the template feels automatic.

## The bugs that actually cost people submissions

**Starting `lo` too low.** For Split Array Largest Sum, setting `lo = 0` or `lo = min(nums)` produces a genuinely wrong answer, not just slow code. The greedy check opens a new group whenever adding an element would exceed the cap, but an element bigger than the cap simply opens its own over-full group and the count still looks fine. Take `nums = [10]`, `k = 2`, capacity 5: the check returns True for an impossible capacity. Either start `lo` at `max(nums)`, or make `feasible` return False whenever any element exceeds the cap.

**Counting groups from zero.** In the same greedy, initialize `groups = 1`, not 0, because you're already inside the first group. Starting at 0 shifts the answer by one, silently, with no error message.

**Overflow when computing mid.** In C++, `mid = (l + h) / 2` is the worst form: when low and high both sit near 10⁹, `low + high` overflows a 32-bit int. `l + (r - l) / 2` is the safe habit. Some published solutions use `(l + r) >> 1`, which is compact but still computes `l + r` first, so it carries the same overflow risk.

**Integer sums that don't fit.** In Koko's check, the accumulated hour count needs `long long` in C++ (or `long` in Java/C#). Same for Minimum Time to Complete Trips, where the answer's upper bound is 10¹⁴. That number isn't a guess: with constraints of up to 10⁵ tasks, `time[i]` up to 10⁷, and `totalTrips` up to 10⁷, the worst case is one vehicle making 10⁷ trips at 10⁷ time units each.

## Complexity, and why this beats DP

The full cost is O(log R) binary search iterations times the O(n) feasibility check, for **O(n log R)** total, where R is the size of the candidate range. Trying every candidate linearly costs O(n × R). For Split Array Largest Sum specifically, the range is `sum − max`, which is at most n · max_val, so total time is O(n · log(n · max_val)). The iterative version uses O(1) extra space; a recursive binary search adds an O(log n) call stack.

Compare that to the dynamic programming solution for the same problem: `dp[i][j]` over the first i elements split into j groups runs in O(n²·k) and the code is fiddly. The binary search version is shorter, faster, and the same code you'll reuse on six other problems.

## How to recognize it in an interview

Four signals, any two of which should make you reach for this pattern:

- The problem asks to **minimize the maximum** or **maximize the minimum** of something.
- You can phrase it as "Can we achieve X with budget Y?", and the yes/no answer is monotonic in X.
- Brute-forcing the optimum is hard, but checking one fixed candidate is an easy greedy or simulation.
- The answer is a number bounded by an obvious range (max element to total sum, 1 to max coordinate), and the constraints allow roughly O(n log range). Watch for the tell-tale constraint of n ≤ 10⁵, which rules out O(n²) and points at something logarithmic.

Interviewers also respond well when you say the brute force baseline out loud, state your invariant before writing code, and dry-run a single-element range and an excluded boundary before claiming you're done.

## Where to practice it systematically

AlgoMonster treats binary search on the answer as one of its ~48 reusable patterns, taught in notebook-style written lessons with illustrations (its FAQ explains the team found videos suboptimal for learning algorithms), plus an inline AI-assisted IDE and "speedrun" drills that check whether a pattern stuck. The free plan gives you free lessons and limited AI usage, so you can verify the teaching style fits before paying anything. 👉 [Browse the pattern library and plan options](https://algo.monster/subscribe?fpr=li69)

## FAQ

**Why not just use DP?** For problems like Split Array Largest Sum, DP works but costs O(n²·k) time and considerable code. The binary search solution needs only a greedy feasibility check and the same loop every time. When both approaches apply, binary search on the answer is almost always the one you should write under time pressure.

**When does this pattern fail?** When feasibility isn't monotonic. If some mid-size value works but a larger one doesn't, there's no boundary to binary search to, and the template will converge to a wrong answer. Proving the monotonic property before coding is part of the solution, not an optional step.

**What if the answer is a real number?** Three adjustments: use `lo = mid` on the feasible side instead of `lo = mid + 1`, loop a fixed number of iterations (100 is plenty) instead of `lo < hi`, and return `hi` since it stays on the feasible side.

## If you only do one thing after this article

Work through the eight problems in the table in order (410, 875, 1011, 1283, 1482 for the minimize direction, then 1552 and 2517 for maximize-the-minimum, then 378). Write each from memory using the `lo < hi` template, and force yourself to justify the bounds before you run the code. If you'd rather have all of these pre-organized by pattern with templates and drills attached, AlgoMonster's Pro yearly at $99 or the $189 lifetime plan covers it; the lifetime option makes sense if you expect interview prep to stretch beyond a year, since the yearly plan auto-renews and cancelling stops only future billing. 👉 [Compare AlgoMonster's Pro plans on the subscribe page](https://algo.monster/subscribe?fpr=li69)
