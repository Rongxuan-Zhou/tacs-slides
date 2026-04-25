# Defense Speech Draft — Slides 1–5

**Talk target**: ~30–35 min total (~1.5 min/slide average for 24 slides)
**Word budget**: 140 wpm (technical defense; accounts for pauses + emphasis)
**Density rule**: at most **one new term every 20 s**.
**Convention**: `[pause]` = deliberate beat. `[emph: X]` = vocal stress. `[click]` = advance cue.

---

## Slide 1 — Title (60 s · 140 words)

Good morning. Thank you for being here.

My name is Rongxuan Zhou, and today I'll be defending my thesis titled **"Training-Free Safety Guidance for Action-Space Diffusion Policies via Tweedie-Adaptive Constrained Sampling"** — which I'll abbreviate as **TACS**.

Before I start, I'd like to thank my advisor, Professor Gilbert Yang Ye, and my committee members, Professor Taskin Padir and Professor Zhi Tan, for their time today.

The work sits at the intersection of **diffusion policies for manipulation** and **safety-constrained sampling**. The one question I'd like you to hold in mind for the next thirty minutes is this: *can we make a frozen diffusion policy safer at inference time — without retraining, and without adding measurable latency?*

[click]

---

## Slide 2 — Motivation: Diffusion Policies Lack an Intrinsic Safety Mechanism (90 s · 205 words)

Diffusion policies — introduced by Chi and colleagues in 2023 — have become the dominant paradigm for learned manipulation. They're the backbone of DP3, RDT, ACT, and most large-scale imitation systems.

What they're excellent at is **capturing the demonstration distribution**. On the three tasks you'll see today, a vanilla Diffusion Policy reaches the goal between **94% and 100%** of the time.

But here's the gap. [gesture to video] You're watching the same policy on Lift, Can, and Square. The **red sphere is an obstacle** I added to each scene. Watch what happens: the policy reaches the goal — but on the way, [emph: it plows straight through the obstacle]. Every single time.

This isn't a bug in one checkpoint. It's structural: the training objective matches demonstrations, and demonstrations contain no signal about obstacles the robot *could have* hit. On Lift, Vanilla DP violates safety on **six and a half percent** of steps.

[pause]

So the question driving this thesis is: **can we enforce safety at inference time, on a frozen policy, without any retraining?**

"Frozen" isn't cosmetic. Most practitioners won't retrain a multi-million-parameter policy for a safety layer. If safety is a drop-in addition, the entire existing fleet of checkpoints becomes deployable.

[click]

---

## Slide 3 — Related Work I: Safe Diffusion on State-Space Planners (90 s · 205 words)

This question **has** been studied — but only for a different class of diffusion models: **state-space trajectory planners**, like Janner's Diffuser.

Here's why: in a state-space planner, the denoised sequence [emph: is] the state trajectory. A safety barrier evaluates directly on each sampled state.

I'll anchor the toolkit with the two latency extremes. **SafeDiffuser** [Xiao et al.] solves a CBF quadratic program at every denoising step — formal guarantees, but about **473 ms per rollout**, roughly twice vanilla. **CoDiG** [Ma et al.] drops that to around **20 ms** by replacing the QP with a barrier-gradient augmentation of the score — but it's demonstrated on 2D autonomous racing, not manipulation.

Between those two endpoints sits a cluster of 2025–26 extensions — **SafeFlow**, **SafeFlowMatcher**, **Constrained Diffusers**, **PPR**, **DualShield**, **EB-MBD**, and **SafeBimanual** — each a variation on the same theme.

[pause]

Here's the point I want you to take away. All nine of these methods **share one premise**: the denoised sample [emph: is] the state trajectory. That premise is exactly what breaks when you move to an **action-space policy** — where the denoised sample is raw robot actions, not states a barrier function knows how to evaluate.

[click]

---

## Slide 4 — Related Work II: Guided Sampling & Safety Primitives (75 s · 175 words)

Now the threads TACS actually builds on.

[gesture left] The action-space diffusion policy family — DP, BESO, DP3, RDT — is deep, but **none modify the sampler for safety**. A parallel thread, **test-time guidance for action-space policies**, exists — Ye's VGD, for example — but it optimizes **reward**, not safety.

[gesture right] There's a broad guided-diffusion toolkit — classifier guidance, CFG, DPS — that tells us [emph: how] to inject a signal. Within that, the branch TACS inherits from is **Tweedie-prediction guidance**. Shen et al. showed Tweedie gradients are misaligned at high noise. DRaFT and PIDM use Tweedie's clean-sample estimate at *training time* — for fine-tuning and physics losses.

Our contribution is to take that Tweedie hammer — which has only been used for **reward or training losses** — and point it at **inference-time safety**.

[gesture bottom strip] And three classical primitives we build on: **potential fields** — our baseline; **control barrier functions**; and the **Dalal safety layer**, the closest action-space safety filter in the literature.

[click]

---

## Slide 5 — Related Work III: Positioning (paper Table 1) (60 s · 140 words)

To make the gap concrete, this is Table 1 from the paper.

The columns: **target architecture** — state-space or action-space; **goal** — safety or reward; mechanism; training-free; validated on manipulation; inference overhead.

[gesture down] Rows 1 through 9 are the inference-time state-space safety methods I just summarized. Row 10, **PRESTO**, is a training-time entry — different category. Row 11, **VGD**, is the only action-space, training-free, manipulation-validated, low-overhead entry — but it targets [emph: reward], not safety.

[pause, point to bottom row]

And then our row. **TACS is the first method combining all four properties simultaneously**: action-space, safety, training-free, and manipulation-validated — at vanilla inference cost.

Every [emph: other] cell of this matrix is filled. This one was not. The rest of this talk is how we fill it.

[click — advance to Preliminaries divider]

---

## Slide 6 — § 2 Preliminaries divider (15 s · 30 words)

Before I show you the method, let me set up three pieces of notation — the action-space diffusion policy, DDIM sampling with Tweedie's formula, and barrier functions.

[click]

---

## Slide 7 — Preliminaries I: Action-Space Diffusion Policy (75 s · 170 words)

A diffusion policy models the conditional distribution of an **action chunk** — written $a$, with horizon $H$ and action dimension $D_a$ — given an observation window $o$. Training is the standard denoising MSE objective you see at the top.

Two architectural points matter for what follows.

[emph: First] — and this is the distinction from state-space planners I flagged earlier — the denoised sequence is [emph: actions], not states. Observations enter the network as a [emph: global conditioning vector], not as per-step state.

[emph: Second] — the specific checkpoints we use in this work follow the robomimic Diffusion Policy convention: **absolute end-effector** action mode. Concretely, the first three dimensions of each action token are the Cartesian EE position at that horizon step. Rotation and gripper fill the rest.

[pause]

So the setup we're working with is a **frozen, absolute-EE diffusion policy**. TACS has to act on that — operating only on the Tweedie-predicted EE positions.

[click]

---

## Slide 8 — Preliminaries II: DDIM Sampling and Tweedie's Formula (75 s · 175 words)

DDIM sampling gives us a critical object called the **Tweedie prediction**. At every denoising step, you can re-arrange the network's noise estimate into a [emph: one-step estimate of the clean sample], written $\hat{x}_0$.

[gesture to equation] This is the formula on the top line. $\hat{x}_0$ is the MMSE estimate of the clean action chunk, conditioned on the current noisy iterate. And crucially — its quality **improves monotonically** as $t$ goes to zero. Early in denoising it's noisy; late in denoising it's a faithful preview of the final action.

In our setting, $\hat{x}_0$ at horizon step $h$, sliced on the first three dimensions, [emph: is] the predicted EE position $\hat{p}_h$. That's the geometric object TACS modifies.

[pause]

Prior work already uses $\hat{x}_0$ at **training time** — DRaFT for reward fine-tuning, PIDM for physics losses. **TACS extends this line to inference-time safety guidance** — the first application, as far as we know, of Tweedie-time modification for safety on a frozen policy.

[click]

---

## Slide 9 — Preliminaries III: Barrier Functions and the CBF-QP (60 s · 140 words)

One last piece — control barrier functions.

A CBF $B$ defines the safe set as "wherever $B$ is non-negative." For collision avoidance between the end-effector and a spherical obstacle, the natural barrier is **distance minus radius-plus-safety-margin** — positive when we're safe, negative inside the obstacle.

Classical CBF-QP enforcement solves a quadratic program at every step to project the nominal action into the safe half-space. **SafeDiffuser** embeds this QP inside the denoising loop — that's where its **473 ms per rollout** comes from.

[pause]

**TACS makes a different design choice**: we use the barrier [emph: only] as a signed-distance score that modulates denoising. **No QP solver, no control-affine dynamics, no formal invariance guarantee.** We trade formal safety for zero overhead — and the experiments will tell us whether that trade-off pays.

[click — advance to Method divider]

---

## Slide 10 — § 3 Method divider (15 s · 30 words)

That sets up the three ingredients. Now the method itself — starting with the three architectural challenges that make action-space safety different from state-space safety.

[click]

---

## Slide 11 — Problem Formulation: Three Architectural Challenges (90 s · 205 words)

Here's the setting, crisply. [gesture to upper box] **Input**: a frozen action-space policy and a set of spherical obstacles. **Constraint**: each obstacle has a barrier $B_j$; we want every predicted EE position $\hat{p}_h$ to satisfy $B_j \geq 0$. **Goal**: modify DDIM sampling to satisfy this — **no retraining, no runtime QP**.

Now the three reasons action-space safety is architecturally distinct from state-space safety.

[gesture to item 1] **One** — safety has to be evaluated on task-relevant dimensions extracted from [emph: predicted actions], not on states in the denoised trajectory. TACS's answer: Tweedie exposes $\hat{p}_h = \hat{x}_0[h, :3]$. We get the geometric object we need, for free, inside every denoising step.

[gesture to item 2] **Two** — observations condition the network [emph: globally]; they aren't in the generated trajectory, so guidance can't operate on them. TACS's answer: we guide the Tweedie prediction, and leave the observation untouched.

[gesture to item 3] **Three** — guidance targets only [emph: three of ten] action dimensions — the EE position. Rotation and gripper have to adapt coherently. TACS's answer: modify the first three; let DDIM's re-noise step rebuild consistency for the rest.

[pause]

Next slide: the single intervention that addresses all three.

[click]

---

## Slide 12 — TACS: Barrier Guidance Inside the DDIM Loop (90 s · 200 words)

This is the method diagram. Two pipelines, stacked.

[gesture top] **Top row — TACS.** The gold block is the only thing we add: **Barrier Guidance**. The gold arrow says it fires inside every one of $T$ DDIM iterations, and the dashed blue arc closes the loop. Concretely, at each step we compute the Tweedie prediction, extract the EE positions, push them away from obstacles, and re-noise. Then DDIM runs its next step with the corrected trajectory as input.

[gesture bottom] **Bottom row — the post-hoc Potential Field baseline, PF.** Vanilla diffusion runs all $T$ unguided steps to completion, then a single repulsive correction is applied to the final action. One intervention, at the end.

[pause]

So the architectural difference is [emph: where] the barrier signal enters — inside the loop $T$ times, or once at the end.

This is the move that later lets TACS match PF's safety at roughly [emph: ten times smaller] guidance scale. Each in-loop nudge is small, but [emph: $T$ small nudges compound], and the downstream denoising steps adapt the rotation and gripper to be consistent with the shifted EE trajectory. I'll show direct evidence of that compounding in a few slides.

[click]

---

## Slide 13 — Guidance Weight w(p): Spatial Self-Gating with Bounded Gradient (75 s · 175 words)

The guidance weight $w(p)$ decides **how strong** the push is and **where** it acts. [point to equation] Two parts: an **exponential** in the barrier value, and an **indicator** marking the influence region.

Two parameters. **Gamma** controls how quickly the push fades as you move away from the obstacle. **Kappa** sets how far the field reaches before it hard-cuts to zero.

The key property is at the right end of the sentence: unlike the classical potential field's **one-over-$d$-squared**, which blows up at the obstacle surface, TACS's push-slope is **capped at one-over-gamma**. It never explodes.

[gesture to three panels]

Three views. **(a)** the 3D manifold — a plateau over the obstacle, a cliff through the transition ring, zero outside. **(b)** radial slice — TACS caps at one; PF diverges at the surface. **(c)** gradient norm in log scale — TACS is bounded by one-over-gamma; PF's gradient diverges.

[pause]

Put simply: the push is decided by [emph: where] the end-effector is — a spatial self-gate, no time schedule required.

[click]

---

## Slide 14 — Algorithm 1: TACS (60 s · 140 words)

And this is the full algorithm, for the record. I won't read every line.

The outer loop is standard DDIM — eighteen lines total, most of which are inherited from vanilla.

[gesture to highlighted line] **The only new step is line twelve**: the barrier guidance update. For every horizon step and every obstacle, we compute the repulsive direction $d_{h,j}$ and the weight $w_{h,j}$, and nudge the first three dimensions of the predicted action.

[gesture to footer] Cost-wise: **one policy call per denoising step**, same as vanilla DDIM, plus a handful of vector adds per horizon step and obstacle. No extra network calls, no gradients through kinematics. **Measured throughput: 4.27 iterations per second — same as vanilla**, statistically indistinguishable.

[click — advance to Experiments divider]

---

## Slide 15 — § 4 Experiments divider (15 s · 30 words)

Now the experiments. Three robosuite manipulation tasks, 3-seed Pareto analysis, 5-seed Lift validation, ablations on guidance scale and schedule, and the mechanism behind TACS's advantage.

[click]

---

## Slide 16 — Experimental Setup (75 s · 175 words)

Three robosuite manipulation tasks, each augmented with a single spherical obstacle and a **two-centimetre safety margin**.

[gesture to left grid] **Lift** — a six-centimetre sphere in the lift path. **Can** — a ten-centimetre sphere blocking the approach to the bin. **Square** — a ten-centimetre sphere at the workspace centre, which makes Square the most constrained of the three.

[gesture to right panel]

**Protocol**: we use pretrained Diffusion Policy checkpoints from Chi 2023, hosted in the robomimic benchmark, with weights [emph: frozen] — TACS is training-free. Each configuration: three seeds, fifty episodes each — so one hundred and fifty rollouts per cell.

**Baselines**: vanilla Diffusion Policy with no safety; and post-hoc **potential field projection**, abbreviated PF throughout.

**Metrics**: success rate, constraint violation rate, and inference speed.

[pause]

That's the full setup. No tricks: frozen checkpoints, standard benchmark, consistent seeds, comparable baselines.

[click]

---

## Slide 17 — Demo Video: Rollout Comparison (240 s · 565 words)

This is the single most important slide in the talk for **seeing** what each method actually does. Numbers follow in a minute, but first — let the rollouts speak. I'll walk you through it carefully.

[start video playback]

**Layout.** The grid is **three rows by six columns**. The **rows**, top to bottom, are the three robosuite tasks — **Lift**, **Can**, and **Square**. The **columns** come in three method-pairs of two camera views each: the leftmost pair is **Vanilla Diffusion Policy**; the middle pair is **TACS — our method**; the rightmost pair is the **post-hoc Potential Field baseline**. The **red sphere** in every cell is the added obstacle with a two-centimetre safety margin. One quick note on playback: Lift is naturally the fastest of the three, so it's stretched two-times for viewing; Can is one-point-five; Square plays at native speed. That way no row dominates the loop.

[pause while loop starts]

[gesture to top row — Lift]

**Row one — Lift.** The task is to grasp the block and raise it. Watch the **left two panels** — Vanilla drives the gripper on a minimum-effort trajectory that goes **straight through the red sphere**. The policy was trained on obstacle-free demonstrations, so the obstacle is invisible to it. Success is reached, but the arm passed through the sphere — exactly the failure mode I showed on slide two, now side-by-side with the alternatives. **Middle two panels** — TACS: the trajectory bends gently *away* from the sphere from the moment the arm enters the obstacle's influence radius. There is no late swerve — the arc is smooth from the start. That smoothness is the visible signature of **ten denoising steps each contributing a small outward nudge**. **Right two panels** — PF: the full trajectory runs un-guided first, and then a single repulsive push is applied at the end. The arm bends, but because the correction arrives after denoising has already committed, the gripper still grazes the surface in some frames, and the approach angle is compromised.

[gesture to middle row — Can]

**Row two — Can.** The robot has to move a can from the table to the bin. Here the sphere sits **directly on the approach path**, so there is no free corridor — the policy must detour. Vanilla — left — punches the can straight through the sphere to reach the bin. TACS — middle — routes around the obstacle with every denoising step contributing a small lateral bias, and crucially the gripper **re-orients coherently** as the trajectory bends, because the diffusion model adapts the non-guided rotation and gripper dimensions during subsequent denoising. That's the Slide-11 challenge-three claim, cashed out on video. PF — right — overshoots: its single post-hoc push is sized for safety, but sacrifices the approach geometry.

[gesture to bottom row — Square]

**Row three — Square.** The hardest task: the obstacle sits **in the workspace centre, between start and goal**. Vanilla goes straight through. TACS winds around the sphere and completes the insertion cleanly. PF is stuck in a trade-off — either the push is too weak and the peg clips the sphere, or too strong and the peg misses the hole. This is why Square is the task where PF's Pareto front sits strictly below TACS across every guidance scale we swept.

[pause — let loop repeat once]

**Three patterns to carry forward**: **Vanilla collides** because it has no safety signal. **PF over-corrects** because one late intervention cannot simultaneously balance safety and task geometry. **TACS stays clean** because **ten small corrections compound** through the denoising chain — and the rest of the policy adapts with them, not against them.

Quantifying this is the next slide.

[click]

---

## Slide 18 — Main Result: Success vs. Violation Pareto Front (120 s · 275 words)

This is the main result. [gesture to left Pareto panel] Three panels — Lift, Can, Square. On each, **upper-left is better** — higher success, fewer violations. **Blue** is TACS across its full guidance-scale sweep. **Red** is PF across its sweep. **Gray star** is vanilla with no safety. The shaded region is where TACS beats PF.

On [emph: all three] tasks, the TACS frontier sits strictly above and left of the PF frontier.

[gesture to right table]

**Lift.** TACS at $g_s = 0.005$ keeps success at 100% and drops violations from **6.5% to 0.4%** — a **sixteen-times** reduction. PF needs $g_s = 0.02$ to reach a comparable 0.6% violation, and pays for it with 3.3% success loss. So on Lift, we have a **win-win**: no success trade-off at all.

**Can.** TACS at $g_s = 0.02$ keeps success at 98.7% and drops violations from **3.5% to 1.4%** — a **60% reduction**. PF needs $g_s = 0.1$, ten times larger, to match, and loses 1.4% success.

**Square** is the hardest — the obstacle is in the middle of the workspace, so both methods incur a trade-off. TACS at $g_s = 0.01$: 88.7% success, 12% violation. PF at $g_s = 0.02$: 76.7% success, 8.8% violation. **But across [emph: every] PF setting in the sweep, TACS Pareto-dominates**: no PF operating point matches TACS's success-violation combination.

[pause]

And the speed: **all methods run at 4.27 iterations per second**. Zero measurable overhead.

[click]

---

## Slide 19 — Statistical Validation: 5-Seed Lift Study (90 s · 205 words)

The main table is three seeds per cell. A natural question is: **is the Lift win-win a lucky seed**?

To answer that, we extended Lift to **five seeds, fifty episodes each — two hundred and fifty rollouts** at the recommended $g_s = 0.005$.

[gesture to left plot] This plot shows the per-seed violation distributions — gray for vanilla, blue for TACS. Four things fall out.

**One — twenty times fewer violations on average**: the mean drops from 6.60% to 0.32%.

**Two — twenty-three times more stable across seeds**: run-to-run jitter shrinks from sigma 3.43% down to sigma 0.15%. That second number is as important as the first — TACS isn't just better on average, it's radically more predictable.

**Three — task success is preserved**: 98.4% to 99.6%. A Welch t-test gives p = 0.306, non-significant — so the 1.2-point change is noise, not a regression.

**Four — the violation drop is real, not luck**: the same Welch test on violations gives p = 0.015, significant below the 0.05 threshold.

[pause]

**Can and Square five-seed validation is left for the camera-ready**; the three-seed Pareto already shows consistent improvement on all three.

[click]

---

## Slide 20 — Ablation: Guidance-Scale Sensitivity on Lift and Square (90 s · 205 words)

Two ablations on one slide. [gesture to left panels] **Top** is the guidance-scale sweep on Lift, **bottom** on Square. Log-x, spanning roughly a forty-times range.

**On Lift**, TACS hits zero-percent violation at $g_s = 0.02$; PF needs $g_s = 0.1$ for comparable safety — so **TACS runs at five times smaller guidance scale than PF**. **On Square**, TACS at $g_s = 0.05$ already achieves 0.4% violation — below PF's best of 3.0% at $g_s = 0.2$. PF cannot match TACS at any scale we swept.

[gesture to right table]

**Paper Table 3**: guidance-schedule ablation at $g_s = 0.01$. We tried four schedules — constant, linear, cosine, and a square-root ramp — on both Lift and Square.

**All four are statistically indistinguishable**. On Lift, every schedule gives 92.7% success and 0.2% violation. On Square, they cluster between 87% and 89% success with ~12% violation.

[pause]

The reason: the spatial weight $w(p)$ already suppresses early-step guidance automatically — predictions in early denoising steps live far from any obstacle, so the indicator gates them out. **Constant schedule is the recommended default**.

[click]

---

## Slide 21 — Why It Works: In-Loop Compounding (75 s · 175 words)

One slide on mechanism — **why** in-loop guidance beats post-hoc projection.

[gesture to panels] We recorded the Tweedie-predicted EE distance to the obstacle across denoising progress, on trajectories that come close to the obstacle.

**(a) Full trajectory.** Post-warmup, TACS in blue sits above the safety bound $r + \delta$; vanilla in gray hovers just at the boundary.

**(b) Late-denoising zoom.** This is where compounding shows up. Per-step nudges **accumulate along the DDIM chain** — TACS builds up a **roughly two-millimetre outward bias** over vanilla. A paired t-test gives p less than ten-to-the-minus-five; 76% of calls push outward.

[pause]

**Two millimetres is small. Ten denoising steps of two millimetres is not small.** And the difference to PF is qualitative: PF corrects once at the end with a single force vector; TACS corrects ten times during denoising, and the diffusion model adapts rotation and gripper along the way.

[emph: That's] why TACS reaches PF's safety at ten times smaller $g_s$.

[click]

---

## Slide 22 — Conclusion: Contribution Summary (90 s · 210 words)

Five contributions, concretely.

**One** — **training-free safety guidance at inference time** for action-space diffusion policies. This fills the gap between state-space safe-diffusion — SafeDiffuser, CoDiG, PPR — and reward-only action-space guidance — VGD, GPC.

**Two** — the **Tweedie-time formulation**. We evaluate the barrier on the Tweedie-predicted EE positions and apply a closed-form repulsive correction. No QP solver, no dynamics modelling, no differentiable kinematics. We guide only the EE-position dimensions; the model coherently adapts rotation and gripper through the remaining denoising steps.

**Three** — the **bounded-gradient spatial self-gate** $w(p)$. A numerically stable alternative to the potential field's one-over-$d$-squared divergence.

**Four** — **empirical validation**: strictly better Pareto fronts than PF on Lift, Can, and Square; a statistically significant win-win on Lift with p = 0.015; and **zero measurable inference overhead** at 4.27 iterations per second, matched against vanilla.

**Five** — the **ablation finding**. Adaptive $g_s(\tau)$ turns out to be dominated by the spatial self-gate. A **constant schedule is the recommended default** — a pleasant negative result that simplifies deployment.

[pause]

Put it together: TACS is a drop-in safety layer that the existing fleet of diffusion-policy checkpoints can inherit, with measured data backing every claim.

[click]

---

## Slide 23 — Limitations and Future Work (75 s · 175 words)

Limitations honestly.

**Experimental scope.** Single spherical obstacles at fixed positions, three simulation tasks. Multi-obstacle, complex geometry, and randomised placements are straightforward extensions, but not yet validated. Real-robot deployment requires perception-based obstacle detection — another engineering layer we haven't built.

**Action-space scope.** TACS in its current form requires the policy to output absolute end-effector positions. **Velocity-delta** policies need integration — and integration accumulates error. **Joint-space** policies need a differentiable forward-kinematics map, adding per-step Jacobian cost proportional to horizon times obstacles times DOF. Both extensions are compatible with the framework; neither is evaluated here.

**Soft guidance.** TACS provides no formal safety guarantee. For deployment-critical scenarios, complementing it with a hard safety layer — Dalal's, for example — is a natural add-on.

**Relation to concurrent work.** CoDiG applies the same constraint-guided-denoising principle to 2D state-space racing; TACS addresses the distinct challenges of action-space policies.

**Future directions.** Learned safety critics replacing analytic barriers; dynamic obstacle tracking between inference calls; formal forward-invariance bounds under in-loop guidance.

[click]

---

## Slide 24 — Thank you (15 s · 30 words)

That's the work. Thank you again to my committee, to my advisor, and to everyone here.

I'm happy to take questions.

[stop]

---

## Summary Budget

| Section | Slides | Budget | Words |
|---|---|---|---|
| Intro + Related Work | 1–5 | 6.0 min | 815 |
| Preliminaries | 6–9 | 3.75 min | 515 |
| Method | 10–14 | 5.5 min | 755 |
| Experiments | 15–21 | 10.0 min | 1375 |
| Wrap | 22–24 | 3.0 min | 415 |
| **Total** | **24** | **~28 min** | **~3875** |

Leaves 5–7 min for Q&A within a 35 min defense slot.
