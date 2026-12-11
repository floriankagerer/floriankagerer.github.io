---
title: "Evaluation result: `reactive-grasp-offline-3dbp` ranks 1 on the BED-BPP leaderboard"
permalink: /posts/evaluation_result/reactive_grasp_offline_3dbp_offline_3dbp
# categories:
#   - Posts
# tags:
#   - 
---

<!-- Definition of variables -->
{% capture algorithm %}<tt>reactive-grasp-offline-3dbp</tt>{% endcapture %} <!-- use with {{algorithm}} -->
{% capture score %}0.963834035426551{% endcapture %} <!-- use with {{score}} -->

<!-- -->
The packing plans that *D. Gupta* [submitted](/posts/submission_received/reactive_grasp_offline_3dbp_offline_3dbp)
for the algorithm {{algorithm}} have been evaluated.

| Task | Score | Rank (as of December 4, 2026) |
|---|---|---|
| **Offline 3DBP** | {{ score | round: 4 }} | 1 of 8 |

**How should the score be read?**
The score is the percentage of stably palletized items within a defined height level. A score of {{ score | round: 4 }} therefore
corresponds to 96.383 %. Packing plans that fail the stability check in the physics simulation contribute zero 
to the score.

When comparing solvers, the task type should be taken into account: in the offline task, all items are known in advance
and may be reordered, whereas in the online task they must be packed in a fixed sequence.

I congratulate D. Gupta on this result. All details are available on the [leaderboard](/leaderboard/#reactive-grasp-offline-3dbp).

**The approach.**
D. Gupta describes the algorithm as follows:

> A literature-based reactive GRASP over maximal spaces (Parreno et al., INFORMS Journal on Computing, 2008), 
> with layer and column blocks of identical boxes, z-rotation only, a base support of at least 75% and a 
> centre-of-gravity test. A box is placed only if its bottom is at or below 2 m. GRASP runs at three support 
> thresholds (0.65, 0.75, 0.90).
> Plans are passed to the stability check of bed-bpp-env, at most 8 calls per order. If a plan is unstable, 
> the boxes that moved are removed together with everything resting on them, and the rest is re-dropped and re-checked.
> The output is the best plan the check accepted.

<iframe width="560" 
        height="315" 
        src="https://www.youtube.com/embed/UVOlSQukw38?si=O1IpWFRnJmCc7gdW"
        title="YouTube video player" 
        frameborder="0" 
        allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" 
        allowfullscreen>
</iframe>
