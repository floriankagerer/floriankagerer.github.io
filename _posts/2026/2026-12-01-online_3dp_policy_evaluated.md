---
title: "Evaluation result: `online-3dbp-policy` ranks 2 on the BED-BPP leaderboard"
permalink: /posts/evaluation_result/online-3dbp-policy_o3dbp
# categories:
#   - Posts
# tags:
#   - 
---

<!-- Definition of variables -->
{% capture algorithm %}<tt>online-3dbp-policy</tt>{% endcapture %} <!-- use with {{algorithm}} -->
{% capture score %}0.563673556976847{% endcapture %} <!-- use with {{score}} -->

<!-- -->
The packing plans that *D. Gupta* [submitted](/posts/submission_received/online-3dbp-policy_o3dbp)
for the algorithm {{algorithm}} have been evaluated.

| Task | Score | Rank (as of December 1, 2026) |
|---|---|---|
| **O3DBP** | {{ score | round: 4 }} | 2 of 7 |

**How should the score be read?**
The score is the percentage of stably palletized items within a defined height level. A score of {{ score | round: 4 }} therefore
corresponds to 56.367 %. Packing plans that fail the stability check in the physics simulation contribute zero 
to the score.

When comparing solvers, the task type should be taken into account: in the offline task, all items are known in advance
and may be reordered, whereas in the online task they must be packed in a fixed sequence.

I congratulate D. Gupta on this result. All details are available on the 
[leaderboard](/leaderboard/#online-3dbp-policy).

**The approach.**
D. Gupta describes the algorithm as follows:

> An online placement policy, all 10,003 orders. Items are placed one by one in arrival order. Strict online: 
> no look-ahead, 1 s per item, 60 s per order, orientation about z only.
> The policy was developed on 60 training orders, using only the task, the interface, the rules and the score. 
> The policy does not call the stability check while it builds the plan.
> It places each case at the lowest well-supported position it finds, with a height limit of 2 m (bottom of the case).
> If no position passes its support rules, it ends the order. So it can end an order while a geometrically 
> feasible position still exists, because that position fails its own support rules.

<iframe width="560" 
        height="315" 
        src="https://www.youtube.com/embed/P0MTuKEaSPQ?si=n33mlxR1zfKoy9UE"
        title="YouTube video player" 
        frameborder="0" 
        allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" 
        allowfullscreen>
</iframe>
