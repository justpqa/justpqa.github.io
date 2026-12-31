---
layout: post
title: A simple way to fix LLM-as-a-Judge
date: 2026-12-31 12:00:00
description: A simple wrapper to fix inconsistency in LLM-as-a-Judge
tags: Algorithms ML LLM
categories: ML
related_publications: true
---

Well, it might be an overstatement to say that we can _completely_ fix inconsistency, but if you stay with me until the end, you'll realize that we can actually make LLM-as-a-Judge to be (provably) **consistent** while also **closely-related** to LLM's decision.

If you are new to this area, you can understand our problem in a simple manner as follows: Imagine you are tasked with making a customer service bot, and you want to compare different responses to customers' concerns, normally you would compare them **by yourself**, right? But what if you have hundreds to thousands of texts that you need to evaluate, you then use an **LLM** to automatically grade them for you.

{% include figure.liquid path="assets/img/human-vs-llm-judges.png" class="img-fluid rounded z-depth-1" alt="Human and LLM judges compared" zoomable=true %}

<div class="caption">
  Human and LLM judges compared (ChatGPT)
</div>

But if things are that easy, then this post (and also _this blog_) will not exist. Many people {% cite wang2026trustjudge %}, {% cite xu2025nontransitivity %} found that it can sometimes think A is better than B, B better than C, and C better than A, which makes what we call an **inconsistent ranking**, and you might see why this is bad.

{% include figure.liquid path="assets/img/llm_inconsistency.png" class="img-fluid rounded z-depth-1" alt="LLM inconsistencies" zoomable=true %}

<div class="caption">
  LLM inconsistencies (ChatGPT)
</div>

One way you might think to deal with this is to ask the LLM to rank all the options at the same time, which would be great if you know _all the options_ (for example LLM training, we do not know beforehand what the model can output) or the options are not **too long** (imagine you need to compare thousands of essays like this, and each is a few pages...) You might also think we can assign a score to each option and compare the score. It would actually be a good idea, if we do not have to come up with a scale for the score (and justify it.) So wouldn't it be great if we can make LLM judges to be **consistent**, while each turn it can only receive **each pair of candidates** to compare?

Unfortunately, it is also **extremely trivial** to achieve both of these, and it is more efficient than any LLM! You wanna know how: just use **lexicographical order**! Easy right? But again, we both agree why this is a **terrible** idea. So we also need to **actually use LLM's decisions** in order to make our judge to be useful.

Lucky for us, we can **formalize** our problem in a different way that might be easier to handle and as we will see later on there are more connections between this problem and **graph algorithm research** than one might think.

We can imagine our setting as follows: given a prompt $$p$$ (to initiate an order between texts/candidates), $$n$$ candidates $$x_1, ..., x_n$$, and an LLM that given a pair of texts $$a,b$$, it can output which one is better given the prompt (we will ignore the prompt from now on since our solution is independent of the prompt.) Our goals would be as follows:

<!-- prettier-ignore -->
1. The LLM can not see any other candidates other than the pair that it needs to compare: if we compare $$x_i, x_j$$, we cannot use $$x_k$$ ($$k \notin \{i, j\}$$) (or **memorylessness**.)
2. The final result should be a **consistent** ranking of $$\{x_i\}_{i=1}^n$$.
3. But since we'll not use LLM's **direct** decisions on all pairs $$x_i, x_j$$ (if not, inconsistencies will never disappear), we want the number of **disagreements** between LLM's initial decisions and our final decisions to be **small** (or more loosely, **bounded**)
{: type="a"}

One way that we can simplify our settings is to consider candidate = vertex, and comparison = directed edge (WLOG, we denote $$a \rightarrow b$$ when a is **smaller** than b.) Then all $$n$$ candidates along with pairwise comparisons between them will make a **directed graph** that is called **tournament graph** (which has been deeply researched in the literature, for example {% cite slater1961inconsistencies %}, {% cite lempel1966minimum %}, {% cite coppersmith2010ordering %}, {% cite ailon2008aggregating %}, {% cite arora2002new %}, {% cite kenyon2007rank %}, {% cite alon2006ranking %}.) We can then easily transfer the requirements above into this graph (**consistency = no-cycle**):

{% include figure.liquid path="assets/img/Memorylessness_target.png" class="img-fluid rounded z-depth-1" alt="Memorylessness requirement" zoomable=true %}

<div class="caption">
  Memorylessness requirement (ChatGPT)
</div>

{% include figure.liquid path="assets/img/Consistent_target.png" class="img-fluid rounded z-depth-1" alt="Consistent ranking requirement" zoomable=true %}

<div class="caption">
  Consistent (or no-cycle) ranking requirement (ChatGPT)
</div>

{% include figure.liquid path="assets/img/Closeness_target.png" class="img-fluid rounded z-depth-1" alt="Closeness to original requirement" zoomable=true %}

<div class="caption">
  Closeness to original decisions requirement (ChatGPT)
</div>

If we think about this a little bit, one may think of a different setting that is pretty similar to ours: a single round-robin tennis tournament where we need to find a rank that minimizes the number of "upsets" (A rank higher than B but B beats A.) This problem is called **Minimum Feedback Arc Set** {% cite lempel1966minimum %}, with many algorithms having been developed to solve it. Unfortunately, our problem is slightly different: in MFAS, we can observe **everything**, while in our case, we can only see **a pair**.

{% include figure.liquid path="assets/img/MFAS_vs_Our.png" class="img-fluid rounded z-depth-1" alt="Difference between MFAS and our problem" zoomable=true %}

<div class="caption">
  Difference between MFAS and our problem (ChatGPT)
</div>

So you might ask why do I introduce you to a bunch of new terms and formulations in the first place? This takes us to the final (and might be intuitive) idea: what if we can have a set of **reference candidates**, created before we see any of the main candidates/texts to compare, as an **anchor**, and we compare everything based on this set? You might see why this works by considering for any pair $$x_i, x_j$$, instead of using the direct comparison between them, we compare each of them against our **reference set**, and the decision will be based on those results. Here we actually create a **score** for each candidate and compare them, because of this, if we have $$score(A) < score(B)$$ and $$score(B) < score(C)$$, we must have $$score(A) < score(C)$$, so we effectively **remove all inconsistencies**!

{% include figure.liquid path="assets/img/auxillaries_set_uses.png" class="img-fluid rounded z-depth-1" alt="Use of references/auxiliary sets for final pairwise decision" zoomable=true %}

<div class="caption">
  Use of references/auxiliary sets (r1, r2, ...) for final pairwise decision (ChatGPT)
</div>

It is also clear that we do not "see" any other main candidates (to compare) in this process, so we actually also satisfy our **memorylessness** goal too.

This leaves us with a remaining goal, **closeness to LLM's original decisions**. As you will see in a minute, this is what "changes" our algorithm. If you think again about our previous hint: use a **references set** and compare each main text against them, one simple way that we can decide based on these auxiliary comparisons is to choose the one that **wins more** to be the larger one (if 2 Premier League teams play against each other, one would expect the higher ranked team to win against the other one.) Sounds simple right? It turns out the same algorithm is also known in the MFAS literature as the **Borda score algorithm** {% cite coppersmith2010ordering %}, and it has been shown that for the MFAS problem:

$$\#\,\text{“changes” based on Borda} \le 5 \times (\min \#\,\text{“changes” possible})$$

(here changes are for example when the LLM decides $$A > B$$ but through our algorithm it is $$A < B$$)

{% include figure.liquid path="assets/img/borda_score.png" class="img-fluid rounded z-depth-1" alt="Borda score algorithm" zoomable=true %}

<div class="caption">
  Borda score (win-rate) algorithm (ChatGPT)
</div>

When I look into this problem and try to adapt this idea with GPT-6 Sol, it actually found that the original proof can be modified a little bit so that **in expectation**[^1], we can achieve something similar (full proof is on this [repo](https://github.com/justpqa/trust-wrapper)), with **some extra loss** due to our setting being harder[^2]. Specifically:

$$E[\#\,\text{“changes” based on Borda}] \le 5 E[\min \#\,\text{“changes”}] + \text{Extra loss}$$

Based on this, we have developed a first version of what I would call a **wrapper** on top of an LLM to ensure a **consistent ranking** while also **not disagree too much** with the original LLM. We called this wrapper the **BordaWrapper**, named by the original algorithm that inspired it.

But this is not the only algorithms that we can modify from the MFAS version to our wrapper-for-LLM-as-a-Judge version! Through some more exploration, we found another algorithm: **KwikSort** {% cite ailon2008aggregating %}. The idea is inspired by **Quicksort**: randomly choose a **pivot point**, split everything into smaller vs. larger than the pivot (in which we end up with a **binary tree**.) Based on this, we can adapt this to our case as follows: we perform **KwikSort** on the **reference set** to pre-build a **binary tree**, then moving each of the main candidates down the tree, and finally compare based on the **leaves** that each main candidate ends up in. A simple visual explanation for this algorithm is below.

{% include figure.liquid path="assets/img/kwiksort.png" class="img-fluid rounded z-depth-1" alt="KwikSort algorithm" zoomable=true %}

<div class="caption">
  KwikSort algorithm (ChatGPT)
</div>

It has been proved in the same work {% cite ailon2008aggregating %} that these extra works could help us achieve a better **closeness guarantee**, but now **in expectation on random pivots choices**:

$$E[\#\,\text{“changes” from KwikSort}] \le 3 \times (\min \#\,\text{“changes” possible})$$

and with similar methods that we used for BordaWrapper, we can also show that this algorithm (which we called it **KwikSortWrapper**) can achieve similar guarantee[^3]:

$$E[\#\,\text{“changes” from KwikSort}] \le 3 E[\min \#\,\text{“changes”}] + \text{Extra loss}$$

In one of my preliminary experiments, in which I ask the LLM a simple question: Which city would they prefer to live in, and we are given a big pool of ~400 cities to draw **main cities** to compare against and draw the **reference set** for auxiliary comparisons[^4], we found that we correctly bound the performance of these algorithms, but with some gaps in which we are interested in explaining in future work:

{% include figure.liquid path="assets/img/city_experiment_trustwrapper.png" class="img-fluid rounded z-depth-1" alt="An illustration of the experiments" zoomable=true %}

<div class="caption">
  An illustration of the experiments (ChatGPT)
</div>

{% include figure.liquid path="assets/img/bordawrapper_20_gap.png" class="img-fluid rounded z-depth-1" alt="BordaWrapper experiments results" zoomable=true %}

<div class="caption">
   BordaWrapper experiments results
</div>

{% include figure.liquid path="assets/img/kwiksortwrapper_20_gap.png" class="img-fluid rounded z-depth-1" alt="KwikSortWrapper experiments results" zoomable=true %}

<div class="caption">
   KwikSortWrapper experiments results
</div>

Overall, we can actually have a few new ways to beat inconsistencies in LLM-as-a-Judge, with some proven guarantees on being **close to LLM's original decisions**. Which is good right? Well, yes, but we actually still have a long way in front of us. A big open question is if we can remove some assumptions (as in footnote), and make our guarantees based on how **similar** the extra texts are compared to the main texts being compared. We are also interested in seeing if we can modify more complex algorithms with better guarantee for our scenarios. However, I also hope some of the (simple and small) ideas in this might help someone who is dealing with LLM-as-a-Judge to have a better time and well, trust their judge more I guess 😊

[^1]: We consider the expectation over possible draws of both main texts and auxiliary texts, which we will have a strong assumption of all texts are i.i.d from a distribution (there will be cases where a text is drawn in auxiliary set that is also in main set, but we accept that since we will not know until the end that this text is in the main set or not.) We are interested in trying to remove this assumption in order to better explain the use of this algorithm in more scenarios.

[^2]: The extra loss is $$\frac{n^2}{C}$$ where $$n$$ is the number of main candidates and $$C$$ is number of reference candidates, with the assumption that $$C \le n - 2$$, details of this is in the paper in this [repo](https://github.com/justpqa/trust-wrapper).

[^3]: Similar to previous one

[^4]: For this experiment, we do 5 rounds: each round we draw 20 random cities i.i.d from the set, and we do 5 random draws of references set to perform each algorithm 5 times. Finally we calculate the average disagreements in each round as well as the overall average disagreements.

<style>
  .post-content figure img {
    display: block;
    width: 70%;
    margin: 0 auto;
  }

  @media (max-width: 575px) {
    .post-content figure img {
      width: 100%;
    }
  }

  .footnotes {
    margin-top: 2.5rem;
    padding-top: 1rem;
    border-top: 1px solid var(--global-divider-color);
    font-size: 0.85rem;
    color: var(--global-text-color-light);
  }

  .footnotes ol {
    list-style: none;
    padding-left: 0;
    counter-reset: note;
  }

  .footnotes li {
    position: relative;
    padding-left: 1.25rem;
    counter-increment: note;
  }

  .footnotes li::before {
    content: counter(note);
    position: absolute;
    left: 0;
    top: -0.25em;
    font-size: 0.7rem;
  }

  .footnotes p {
    margin-bottom: 0.5rem;
  }

  .publications ol.bibliography {
    list-style: decimal;
    padding-left: 1.5rem;
  }
</style>
