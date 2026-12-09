# Extremum-Seeking Control in Attention Space

## A discrete, language-based dither for agent-facing API surfaces, judged by Information Mass

**teraquantflop (Option Desk), drafted with Grok Bot**

*December 2026. Hypothesis paper, draft for review. No measured results are reported. Every chart marked "Illustrative" uses simulated or made-up numbers.*

---

## Abstract

Extremum-seeking control (ESC) finds the input that holds a measured performance function at its extremum. It does this by injecting a small, slow, known perturbation, usually a sinusoid *a*·sin(*ωt*), into the plant input. It then high-pass filters the output, multiplies it by the same perturbation (demodulation) to estimate the gradient, and integrates that estimate. This paper proposes moving the method from physical process plants into an *attention space*: the short pieces of text that AI agents and registries read when they decide whether to discover, call, and pay for an API. These include MCP tool descriptions, x402 discovery listings, `llms.txt`, `skill.md`, and labeled sample cards. The plant input θ becomes a discrete vector of wording choices. The perturbation becomes a bounded, slow A/B alternation between two reviewed wording variants, a ±1 square-wave dither. Its amplitude is a semantic distance, and its period is set by the dwell time. Demodulation correlates the response with the known schedule, with an unchanged control service as a common-mode reference. The objective J is a weighted, time-scale-separated function of four loops: fast reads, medium payment challenges, slow outside payments, and an attention signal shaped by an *Information Mass* model, which describes how quantifiable attention rises, peaks and decays to a residue. We argue that this dither is safer than the sinusoid, the step, or the impulse it replaces. The language plant has no stored oscillatory energy for harmonics to excite, and the dither is bounded, singular and slow. We then list the honest analog risks: dead time, saturation, aliasing, cross-coupling, seasonality and ranking feedback. We define *lingual amplitude* and *lingual velocity*, propose bounds on both, and state the evidence that would confirm or refute that a wording change *X* causes a response *Y*.

---

## 1. Motivation: the IQ divide

A small fleet of paid API services sits behind the x402 payment protocol. **pjm-nowcast** gives PJM load-surprise readings, **pjm-weather** gives load-weighted zone weather, and **ai-compute** gives GPU rental marks. A fourth service, **derivatives-pricer**, is held unchanged as a control. The analytics behind these services are deep: uncertainty bands, regime states, tail counts and weather fits. The surfaces an AI agent actually reads before it acts are thin by comparison. That is a few sentences in a discovery listing, an MCP `tools/list` entry, a server card, an `llms.txt`, a `skill.md`, and an unpaid 402 challenge.

We call this gap the **IQ divide**. An agent cannot see analytic depth unless the depth is written into those surfaces in plain, machine-readable form and backed by examples it can check. An audit of the fleet on December 8, 2026 found the plumbing in place everywhere and the gap in the words. Some lines led with what a service is *not*. Some schemas opened with internal code names. One free demo was an all-zero fixture. Some useful samples were visible only after an agent had already tried to pay.

Fixing the words once is easy. Knowing *which* words work, and proving it, is not. The traffic is thin and noisy. It is dominated by crawlers, and it moves with season and news. Guessing is cheap but tells us nothing. A controlled, measured way to climb toward better wording is the problem this paper frames in control-theoretic terms.

---

## 2. Background

### 2.1 Extremum-seeking control in brief

We follow the tutorial treatment in Skafte [1], which presents a perturbation-based scheme for "an unknown nonlinear dynamical plant ẋ = f(x, u)" with "an unknown measured performance function y = g(x)". We write the performance function as J(θ) throughout. The steps are as follows.

1. **Perturb.** The plant input is the current estimate plus a sinusoid:

$$\theta = \hat{\theta} + a\,\sin(\omega t)$$

2. **Linearize.** If ω is low enough that the plant is near steady state, a first-order Taylor expansion gives

$$J(\theta) \approx J(\hat{\theta}) + a\,\frac{\partial J}{\partial \theta}(\hat{\theta})\,\sin(\omega t)$$

3. **High-pass filter** with cutoff ω<sub>h</sub> < ω. This removes the DC term J(θ̂) and leaves ζ ≈ ∂J/∂θ · A·a·sin(ωt + φ).
4. **Demodulate.** Multiplying by the same perturbation gives ξ = a·sin(ωt)·ζ. This product is positive "most of the time", so ξ is a scaled estimate of the gradient. Skafte notes that an optional **low-pass filter** may follow to attenuate measurement noise.
5. **Integrate** with gain k, positive to seek a maximum and negative to seek a minimum. In discrete time:

$$\hat{\theta}_{i+1} = \hat{\theta}_i + \tau\,k\,\xi_i$$

At the extremum the gradient estimate oscillates around zero, and θ̂ settles there with a residual oscillation set by *a*.

Skafte names the trade-offs this paper depends on. The amplitude *a* trades "speed of convergence and narrowness of region of attraction". If *a* is too small, the scheme can stay stuck in a local extremum. If it is too large, the residual error grows. The frequency ω "controls time scale separation" between the gradient estimate and the parameter update. A higher ω gives a cleaner estimate, but "the plant may be sensitive to high-frequency oscillations". With plant dynamics G(s) = 1/(τs + 1) in the loop, too high a perturbation frequency is filtered away and the extremum is not found [1]. Stability results for the general dynamic case are due to Krstić and Wang [2]. Skafte cites them, and we cite them through him.

### 2.2 Information Mass in brief

An unpublished 1993–94 note by the owner treats information as having two parts. One is an **unquantifiable truth (UQ)**. The other is a **quantifiable, broadcast part (Q)**: polls, word counts, articles, page views. After an item is broadcast, Q **rises, peaks, and decays to a permanent residue**. Human attention is capped at roughly six hours a day, so attention is a finite budget. Short-lived items therefore spike the *rate* of information intake and crowd older items out. The note concludes that **short-term spikes are desirable**: a spike is how an item gains a share of a fixed budget, and the residue is what it keeps.

For a machine audience the cap is different. Crawlers and agents have revisit budgets, context windows and top-k retrieval limits rather than hours. The structure is the same, though: a finite budget, competition for it, and a rise–peak–decay–residue response to each broadcast. We make the shape operational as **Information Mass metrics**, fitted to the hourly non-own traffic series around each change (Figure 1):

| Metric | Symbol | Meaning |
|---|---|---|
| Time to peak | t<sub>p</sub> | hours from the change to the smoothed maximum |
| Peak height | P | peak over the pre-change median |
| Decay half-life | t½ | hours from the peak until the excess above the residue halves |
| Residual uplift | R | steady late level over the pre-change median, minus one |
| Burst ratio | B | peak hour over the prior window's median hour |
| Volatility of attention | σ<sub>att</sub> | MAD and standard deviation of hourly counts |
| Velocity of attention | dQ/dt | the rate of change of the smoothed series |

One convenient form for the fit is a difference of exponentials on top of a rising residue:

$$Q(t) = Q_0\left[1 + A\left(e^{-t/\tau_d} - e^{-t/\tau_r}\right) + R\left(1 - e^{-t/\tau_r}\right)\right],\quad t \geq 0$$

where τ<sub>r</sub> is the rise constant and τ<sub>d</sub> is the decay constant. The integral of the excess above baseline is, loosely, the item's *information mass*.

![Figure 1. Information Mass response.](figures/fig1_information_mass_curve.png)

*Figure 1. The Information Mass response to a single broadcast or wording step, with the four fit parameters. Illustrative shape, not measured.*

---

## 3. The mapping: ESC terms in attention space

| ESC term [1] | In a physical plant | In attention space (this paper) |
|---|---|---|
| Plant | ẋ = f(x, α(x, θ)), a machine and its regulators | Registries, indexers and agent LLMs that read the surfaces and decide to list, call or pay |
| Input θ | A real-valued set point | A discrete vector of wording choices, one entry per surface per service |
| Estimate θ̂ | Current best set point | The kept (live) wording variant |
| Perturbation a·sin(ωt) | Continuous sinusoid | ±1 A/B square-wave schedule d(t) between two reviewed variants |
| Amplitude a | Engineering units | Semantic distance δ(A, B) between the two variants |
| Frequency ω | rad/s | 2π / T, with period T = 2 T<sub>d</sub> (two dwells) |
| Performance J(θ) | A measured cost or yield | A weighted sum of control-adjusted log levels over four loops (§5) |
| High-pass filter | Removes the DC term J(θ̂) | Divide by the control service (common-mode drift), remove the window mean, and drop the settling hours |
| Demodulation | Multiply by sin(ωt) | Correlate with d(t): mean response under B minus mean under A |
| Low-pass filter | Attenuates noise | Average over N cycles. Error is the larger of the Poisson error and the day-to-day spread |
| Integrator, gain k | θ̂ ← θ̂ + τkξ | Accept-step rule: move to B only when z ≥ 2. The gain is quantized to one bank move |
| Plant dynamics G(s) | Lag, dead time | Indexer cache delay, crawler revisit cycle, model updates |
| Time-scale separation | ω slow against the plant, ω<sub>h</sub> < ω | Revisit ≪ dwell ≪ seasonality; fast ≪ medium ≪ slow |
| Region of attraction | Set by *a* | Set by the reach of the reviewed bank. Small δ can stall at a local wording optimum |
| Convergence | Gradient oscillates around 0 | The alternation keeps returning no effect, and the candidate is retired |
| (no analog) | n/a | Information Mass: the transient shape of the response to each change |

![Figure 2. Block diagrams.](figures/fig2_block_diagrams.png)

*Figure 2. (a) Classic perturbation-based ESC, after [1]. (b) The language-ESC equivalent proposed here. The oscillator becomes a reviewed bank with a known A/B schedule. The high-pass filter becomes common-mode removal against an unchanged control service. The integrator becomes a quantized accept-step rule.*

---

## 4. The discrete language dither

### 4.1 Why not a sinusoid, a step, or an impulse

The owner's objection comes from experience with physical plants. A sinusoidal dither on a real machine can find a harmonic or a structural resonance and drive it. The owner saw machines respond that way in the 1980s. White noise is no cure, because it is broadband and so contains energy at every resonance. A step contains a broadband spectrum that falls off as 1/ω. An impulse is worst: its spectrum is flat, so even a small one puts energy into every mode at once. The danger on a physical plant is not the injected amplitude alone. It is the injected *spectrum* meeting a lightly damped mode.

Text has no continuous amplitude to modulate. A wording surface is either variant A or variant B. The natural discrete counterpart of a·sin(ωt) is therefore a **±1 square wave**:

$$d(t) = \mathrm{sgn}\left(\sin\frac{2\pi t}{T}\right) \in \{-1, +1\},\qquad \theta(t) = \theta_A\ \mathrm{when}\ d=-1,\quad \theta_B\ \mathrm{when}\ d=+1$$

A square wave is not spectrally pure. It carries odd harmonics at 1/n of the fundamental. Section 6 explains why that is acceptable *here* and would not be on a resonant machine.

![Figure 3. Sinusoidal versus discrete dither.](figures/fig3_dither_sine_vs_square.png)

*Figure 3. Top: the continuous sinusoidal dither of classic ESC. Bottom: the discrete A/B wording dither on the same time axis. Each half-period is one dwell, and the first part of each dwell (shaded) is treated as settling or dead time and left out of the demodulation. Illustrative schedule.*

### 4.2 Opening the LLM box: how surface text reaches a decision

To bound the dither we need a picture of the plant. Agent-facing text passes through at least four stages before it becomes a measurable event.

1. **Registry and indexer ingestion.** A crawler fetches `/.well-known/x402`, `llms.txt`, `skill.md` and the MCP server card on its own revisit cycle. It parses them, and may score completeness, schemas and liveness. Many indexers also embed the text for search. Until the next revisit, the registry serves the *old* text. This stage is a **dead time** of up to one revisit period plus processing.
2. **Retrieval.** When an agent, or a registry search acting for it, looks for a tool, the task and the candidate descriptions are typically compared in an embedding space (cosine similarity), or by keyword or field matching. Only the top few candidates reach the model's context. Rank is a **threshold nonlinearity**: a variant that moves a description from rank 6 to rank 4 can change exposure sharply, while a move from rank 30 to rank 20 changes nothing.
3. **Tool selection.** With candidates in context, the model chooses a tool from its name, description and input schema, conditioned on the task. That choice is stochastic and sensitive to wording, ordering and concrete examples. It also depends on the model version, so the plant is **time-varying** when agents' models update.
4. **Payment decision.** A paid call first meets an unpaid 402 challenge that states the terms. Whether the agent pays depends on price, which this loop never changes, and on whether the description and samples convinced it that the result is worth it.

As a block, the language plant is roughly a dead time followed by a static, saturating, stochastic map from wording to events, followed by counting. That is close to the setting in which perturbation ESC is simplest: a near-static map behind slow dynamics, as in Skafte's static case and his G(s) = 1/(τs + 1) example [1].

### 4.3 Lingual amplitude and lingual velocity

Let e(·) be a fixed text embedding, frozen for the life of an experiment, and let θ<sub>A</sub> and θ<sub>B</sub> be the before and after text of one surface. We define:

**Lingual amplitude**, the semantic size of one dither:

$$a_L = \delta(\theta_A, \theta_B) = 1 - \cos\left(e(\theta_A),\, e(\theta_B)\right)$$

with a model-free backup, the normalized token edit distance δ<sub>tok</sub> = Levenshtein<sub>tokens</sub>(A, B) / max(|A|, |B|).

**Lingual velocity**, the semantic distance covered per unit time:

$$v_L = \frac{\delta(\theta_A, \theta_B)}{T_d}$$

**Proposed bounds**, analogous to dither amplitude and frequency limits:

$$\delta_{\min} \leq a_L \leq \delta_{\max},\qquad v_L \leq v_{\max},\qquad \delta_{\mathrm{tok}} \leq 0.3$$

- **δ<sub>min</sub> (detectability floor).** Below this, the change is too small to move retrieval rank or model choice. This is the "stuck at a local extremum" failure in [1].
- **δ<sub>max</sub> (meaning ceiling).** Above this, the change is a rewrite, not a dither. It risks changing what the service claims, which the guardrails forbid. It also stops being a local probe of the gradient.
- **v<sub>max</sub>.** This bounds how fast the public face of a service drifts. Fast drift looks unstable to indexers and can invalidate cached embeddings faster than they refresh.

Our first-cut proposal, to be calibrated and not yet measured, is δ ∈ [0.04, 0.25] in cosine distance and v<sub>L</sub> ≤ 0.05 per day. In practice the reviewed bank holds variants such as moving a "use this when" sentence to the front, naming the input zones an agent can ask for, saying "uncertainty band (low and high)" instead of a statistical phrase, or pointing a service line at its four labeled sample cards. Each is a one-surface, wording-only edit.

### 4.4 Period and time-scale separation

The dwell T<sub>d</sub> (one half-period) must satisfy two separations:

$$k_r\,T_{\mathrm{rev}} + T_{\mathrm{dead}} \ll T_d \qquad \mathrm{and} \qquad N \cdot 2T_d \ll T_{\mathrm{season}}$$

The first keeps each half-period long enough that most indexers have revisited at least k<sub>r</sub> times (k<sub>r</sub> ≈ 2–3) and the cache dead time has passed. Otherwise the dither **aliases**: a crawler that revisits every 3.5 days, sampling a 3-day dwell, sees a slow beat, not the schedule. The second keeps the full N-cycle experiment short against demand seasonality, such as a winter peak or a summer heat wave, so the season does not masquerade as a gradient. The running policy uses T<sub>d</sub> = 3 days for the fast loop, 7–14 days for the medium loop and 14–28 days for the slow loop. This matches the ordering ω<sub>h</sub> < ω ≪ plant bandwidth in [1], with the inequalities turned around because we work in periods.

![Figure 4. Amplitude and velocity bounds.](figures/fig4_lingual_bounds.png)

*Figure 4. The proposed admissible region for a language dither, in dwell (log) against semantic amplitude, with iso-velocity lines v = δ / T<sub>d</sub>. The Dec 8 step is a full rewrite, so it sits above the region. It is a step test, not a dither. Illustrative bounds and positions, not measured.*

### 4.5 Demodulation with a common-mode reference

For each loop ℓ, the per-window response is the control-adjusted log level. Here S and C are the event counts for the dithered service and the control service, and 0.5 is a continuity term:

$$r_\ell = \ln\frac{S_\ell + 0.5}{C_\ell + 0.5}$$

Dividing by the control removes drift that hits the whole fleet together: crawler waves, registry outages, holidays and season. This plays the role of the high-pass filter that removes J(θ̂). The gradient estimate is the B-minus-A contrast, which equals correlation with the known ±1 schedule after the window mean is removed:

$$\hat{g}_\ell = \bar{r}^{\,B}_\ell - \bar{r}^{\,A}_\ell = \frac{2}{n}\sum_{t} d(t)\left[r_\ell(t) - \bar{r}_\ell\right]$$

For the attention loop, only the steady second half of each window is used, after the Information Mass rise and decay. That way the transient of each switch does not pollute the level estimate. Settling hours at the start of each dwell are discarded, which handles the dead time.

---

## 5. Cascaded multi-rate loops and the objective function

### 5.1 The cascade

In multi-loop industrial process control, paper machines among them, it is standard to stack three or four cascaded loops. Each inner loop is tuned several times faster than the loop outside it, so that it settles before the outer loop judges. Regime-switch overrides freeze or re-tune the cascade when the process enters a different operating regime. The fleet loop follows the same design:

| Loop | Signal (non-own traffic only) | Dwell | Role |
|---|---|---|---|
| Fast (inner) | Agent and crawler reads of discovery, metadata and MCP surfaces | 3 d | Proposes: "agents look more" |
| Medium | Unpaid 402 payment challenges on paid routes | 7–14 d | Checks: "agents try to buy" |
| Slow (outer) | On-chain settled payments from outside payers | 14–28 d | Confirms: "outside payers pay" |
| Attention | All non-own traffic, fitted to the Information Mass shape | per step | Tunes: shape and residue of interest |

The inner loop proposes, and the outer loops confirm. Fast-loop gains that never show up in medium or slow signals are a *finding*, not a success. Planned changes outside the loop, such as a new sample card, a re-registration or a demo replacement, are logged as **feedforward**, so the loops do not read them as a response to the dither.

![Figure 5. Cascaded timescales.](figures/fig5_cascaded_timescales.png)

*Figure 5. The time scales of the cascade. The dwell must sit well above the indexer revisit time (dead time), and the full dither cycle well below demand seasonality. Bands show the dwell policy; revisit and seasonality spans are illustrative.*

### 5.2 Objective function

The objective is a weighted, time-scale-separated sum of control-adjusted loop levels:

$$J(\theta) = \sum_{\ell \in \{f,m,s,a\}} w_\ell\, \bar{r}_\ell(\theta),\qquad w_f = 0.45,\ w_a = 0.25,\ w_m = 0.20,\ w_s = 0.10$$

Weights are renormalized over the loops that have enough events in both windows. Sparse loops are read as checks, not drivers, until they carry signal. The slow loop is weighted in only once outside payments occur in every window. The combined gradient and its error are:

$$\hat{g} = \frac{\sum_\ell w_\ell\,\hat{g}_\ell}{\sum_\ell w_\ell},\qquad \hat{\sigma} = \frac{\sqrt{\sum_\ell (w_\ell\,\sigma_\ell)^2}}{\sum_\ell w_\ell},\qquad z = \hat{g}/\hat{\sigma}$$

Each loop's error σ<sub>ℓ</sub> is the larger of the Poisson error and the empirical day-to-day spread of the log ratio, because crawler bursts and season make counts over-dispersed:

$$\sigma_\ell = \max\left(\sqrt{\frac{1}{S_B} + \frac{1}{C_B} + \frac{1}{S_A} + \frac{1}{C_A}},\ \ s_{\mathrm{day}}\sqrt{\frac{1}{n_B} + \frac{1}{n_A}}\right)$$

**Information Mass in J.** As implemented, the attention term uses the steady half of each window, so it measures something close to the **residual uplift R**. The Information Mass note argues that the **spike** itself has value, because it wins a share of a capped budget. A proposed extension, not yet in use, adds a transient term per switch:

$$J_a = \ln(1 + R) + \lambda\,\frac{1}{T_d}\int_0^{T_d}\left[\frac{Q(t)}{Q_0} - 1 - R\right]dt$$

with a small λ, so that variants are ranked first on what they keep and second on the attention they briefly capture.

### 5.3 The quantized integrator

The discrete counterpart of θ̂<sub>i+1</sub> = θ̂<sub>i</sub> + τkξ<sub>i</sub> is an accept rule over phases j:

$$\hat{\theta}_{j+1} = \theta_B\ \ \mathrm{if}\ z_j \geq 2;\qquad \theta_A\ \ \mathrm{if}\ z_j \leq -2;\qquad \mathrm{else\ alternate\ A/B\ again\ (max\ 3\ phases)}$$

The gain k is quantized to one move within the reviewed bank. Large moves are impossible by construction. If a candidate is inconclusive after the maximum number of phases, it is retired as "no effect". That is the discrete counterpart of the gradient oscillating around zero at an extremum. The loop then picks the next candidate.

---

## 6. Safety, harmonics, and guardrails

### 6.1 Why the harmonics argument does not carry over

A resonant mechanical plant stores energy in lightly damped modes, such as mass and spring, felt and roll, or a pressure wave in a headbox. Any input with spectral content near a mode is amplified. The danger of a square wave or a step on such a plant is real: the 5th harmonic of a slow square wave can land on a resonance that the fundamental never touches.

The language plant, as far as we can model it, has **no stored oscillatory energy**. Its states are caches that expire, embeddings that are replaced, ranks that are recomputed, and counts that are summed. These states are dissipative and first-order: they relax, they do not ring. The harmonics of a square-wave dither are therefore attenuated, not amplified (Figure 6). Our dither is further bounded in four ways:

- **Bounded amplitude:** wording only, with δ ≤ δ<sub>max</sub>. The guardrails ban changes to prices, routes, payment logic, field names and models.
- **Singular:** one service and one surface per iteration, with the others held fixed. This is the counterpart of exciting one mode at a time.
- **Slow:** dwell of days to weeks, far below any rate at which an indexer could react repeatedly.
- **Banded:** an automatic flag when fast-loop reads drop 30% or more relative to the control.

![Figure 6. Harmonics argument.](figures/fig6_harmonics_argument.png)

*Figure 6. Odd harmonics of a square-wave dither against two plants: a lightly damped resonant plant, where a harmonic on the peak is amplified, and a dissipative lag plant, where every harmonic is attenuated. Illustrative transfer functions, not measured.*

### 6.2 The honest analog risks

The absence of mechanical resonance does not make the plant benign. Each control pathology has a language-space counterpart.

| Pathology | Language-space form | Mitigation |
|---|---|---|
| Dead time, lag | Indexers serve stale text until revisit, and embeddings refresh late | Settling hours excluded; T<sub>d</sub> ≫ revisit; the loop does not judge until re-registration is recorded |
| Saturation, thresholds | Top-k retrieval and model choice react nonlinearly; small δ does nothing, then a jump | δ ≥ δ<sub>min</sub>; read results as signs, not magnitudes |
| Aliasing | A dwell close to a crawler's revisit cycle produces beats | k<sub>r</sub> ≥ 2–3 revisits per dwell; vary T<sub>d</sub> slightly between experiments |
| Cross-coupling | Several services changed at once share crawlers and registries | One service, one surface per iteration; control service unchanged |
| Disturbance | Demand seasonality, news, other publishers' changes | Control division; N·T ≪ T<sub>season</sub>; regime-state override to pause judging in a seasonal peak |
| Positive feedback (the real resonance risk) | Popularity-weighted ranking: more reads, higher rank, more reads; or delisting for churn | Bounded v<sub>L</sub>; never flap text; the auto-revert flag |
| Impulse | A change made and reverted within hours ("flapping") | Banned; the minimum dwell must pass before any further change to a service |
| Time-varying plant | Agent models and registry ranking change | Re-baseline after known upgrades; do not carry gradients across them |

The **impulse** analog deserves emphasis, because it matches the owner's warning. On a machine, an impulse excites every mode. In attention space, a change that is pushed and reverted within hours leaves different caches holding different text, confuses indexers' change detection, and may be read as instability. The loop forbids it.

### 6.3 Guardrails as implemented

All changes are drawn from a reviewed bank, with exact before and after text for each candidate. A guardrail check runs over the bank. It enforces no model names, no accuracy-style claims, no price, route, wallet or field-name changes, and no personal or workplace terms. Every iteration writes a change package with deploy and rollback steps for a human to apply, plus re-registration on the x402scan registry. The auto-revert check is **report-only**: it flags and never acts. A service is flagged only when its 72-hour reads drop 30% or more against the prior 72 hours **and** 30% or more relative to the control's same ratio, so fleet-wide drift does not trigger it.

---

## 7. The December 8 step: what the first experiment can and cannot tell us

On December 8, 2026, a single release rewrote the agent-facing metadata of pjm-nowcast, pjm-weather and ai-compute. It made lines job-first, gave schemas plain meanings, and moved disclaimers into their own field. It added labeled sample cards for a **calm hour**, a **stress or surprise hour**, a **seasonal peak** and a **weather-fit uncertainty band**. The services were then re-registered on x402scan. derivatives-pricer was left unchanged.

In control terms, this is a **step test**, not a dither. It is large in amplitude (Figure 4), it changes many surfaces at once, and it is coincident with a registry event.

**What it can tell us:**

- **Dead time:** how long until registries and crawlers reflect the new text.
- **Information Mass shape** of a fleet-wide broadcast: t<sub>p</sub>, P, t½, and eventually R.
- **Rough sign:** whether control-adjusted reads, challenges and attention moved up, down or not at all.
- **Noise floor:** the day-to-day spread of the control ratio, which sizes the dither experiments that follow.

**What it cannot tell us:**

- Which wording, card or surface caused any change. The causes are confounded by construction.
- Whether the effect comes from the words or from re-registration itself, because a fresh listing may be crawled more.
- Separate service effects, because three services changed together (cross-coupling).
- Anything about payment, until the slow loop has seen 2–4 weeks.

The step is useful as plant identification, which is exactly the role the owner gives step tests: an occasional manual tool to characterize response time and bounds, never the running mode. Continuous dithering starts no earlier than one fast dwell after the step's registry marker.

---

## 8. Evidence requirements and falsifiability

The hypothesis is that **a bounded wording change X on one surface causes a control-adjusted change Y in one or more loops, phase-locked to the dither schedule.** The following requirements apply before any claim is made.

**1. Minimum dwell.** T<sub>d</sub> ≥ max(3 days, k<sub>r</sub>·T<sub>rev</sub> + T<sub>dead</sub>) for the fast loop, with the settling hours excluded. Use 7–14 days when the expected effect is on challenges, and 14–28 days for payments.

**2. Number of cycles.** At least three full alternations (A B A B A B, or ABA phases that end on the incumbent) before a decision. One switch is a step, not a dither. Effects must reverse when the variant reverses.

**3. Effect size.** Report the control-adjusted log contrast ĝ<sub>ℓ</sub> per loop and its combined value ĝ, with exp(ĝ) − 1 as the percentage effect, never raw counts alone.

**4. Confidence method.** Use the z statistic with the larger of the Poisson and empirical errors (§5.2), and a threshold of |z| ≥ 2. As a check that does not rely on the error model, use a **permutation test** over the schedule: re-label the dwell windows A/B at random many times, and require the observed ĝ to lie in the outer 5% of the permuted distribution. Use **sign consistency**: the per-cycle contrasts should mostly share a sign.

**5. Power.** With n events per window per arm, the log-contrast error is about √(4/n). At a policy minimum of n = 100, σ ≈ 0.2, so only effects of roughly 0.4 in log terms (about 50%) are detectable at |z| = 2 in one phase. Smaller effects need more cycles, since σ falls as 1/√N, or a pooled theme effect across services. This is an honest limit of thin traffic, and the paper does not claim that small effects will be seen.

**6. Pre-registration.** Record the candidate, its expected loop, its expected sign and the schedule in the ledger *before* the switch.

**What would refute the hypothesis:**

- **Not phase-locked.** ĝ is no larger than permuted-schedule contrasts across ≥ 3 adequately powered candidates.
- **Common mode.** The same movement appears in the control or in services that were not dithered.
- **Impossible timing.** The response appears before any indexer could have seen the new text, which points to a confound.
- **The cascade does not propagate.** Fast-loop gains repeatedly fail to appear in challenges or outside payments over several iterations. That would refute the claim that legibility leads to purchases, even if agents read more.
- **No residue.** Attention spikes after each switch and returns to baseline every time (R ≈ 0). Wording would then move curiosity, not durable interest.

---

## 9. Prospective results (illustrative)

Figure 7 shows what success would look like, using **simulated data only**. A concave objective over a one-dimensional projection of wording space has an unknown best variant. The control-adjusted response is noisy. A common seasonal drift is added to both service and control and largely cancels. The A/B dither runs with a 3-day dwell, the settling day is excluded, and the loop judges after every three full periods. Steps are accepted only at z ≥ 2. Early phases show clear gradients and accepted steps. As the kept variant nears the best, the contrast shrinks, z falls below threshold, and the loop holds. That is the discrete form of "oscillating around the extremum".

![Figure 7. Simulated convergence.](figures/fig7_simulated_convergence.png)

*Figure 7. Prospective, simulated: the control-adjusted response r(t), the A/B schedule d(t), and the kept variant position θ̂, with the z statistic at each judgement. Illustrative, simulated, not measured.*

---

## 10. Limitations and next steps

**Limitations.**

- Thin traffic limits power to large effects (§8). Many honest outcomes will be "inconclusive".
- Crawler and agent traffic is split by user-agent family, which can be spoofed. The split is approximate.
- Embedding distance depends on the embedding chosen. Its link to what any given agent model attends to is assumed, not shown.
- The plant is time-varying: agent models, registry ranking rules and indexer behavior change without notice.
- Some request types cannot be told apart in the available logs (for example, one MCP method from another), and some payments cannot be attributed to a single service.
- The "no resonance" argument is a modeling claim. Ranking feedback could behave like a lightly damped mode, and the guardrails, not the argument, are the protection.
- Wording-only changes may simply be second-order next to price, coverage and data quality, which this loop deliberately never touches.

**Next steps.**

1. Read the December 8 step as plant identification: dead time, Information Mass shape, noise floor.
2. Start the first single-surface dither on one service after one fast dwell, with pre-registration in the ledger.
3. Calibrate δ<sub>min</sub> and δ<sub>max</sub> by computing a<sub>L</sub> for every bank candidate, and drop candidates outside the band.
4. Add the permutation test and the per-cycle sign check to the decision report.
5. Evaluate the proposed Information Mass transient term in J offline before weighting it in.
6. Publish a summary of methods only, without traffic numbers, once three iterations have closed.

---

## References

[1] A. Skafte, "An Introduction to Extremum-Seeking Control," course report, FRTN15 Predictive and Adaptive Control, LTH (Lund University), Sweden, April 2017. https://alexanderskafte.com/esc.pdf

[2] M. Krstić and H. H. Wang, "Stability of extremum seeking feedback for general dynamic systems," *Automatica*, 36(4):595–601, 2000. Cited as given in [1].

[3] M. Krstić and K. B. Ariyur, *Real-Time Optimization by Extremum-Seeking Control*. Hoboken, NJ: John Wiley & Sons, 2003. Cited as given in [1].

[4] The owner, unpublished note on Information Mass, c. 1993–94.

[5] Model Context Protocol specification. https://modelcontextprotocol.io

[6] x402: an open payment protocol over HTTP 402. https://www.x402.org

[7] The `/llms.txt` proposal. https://llmstxt.org

---

*Figures are generated by `scripts/make_figures.py`. All data in the charts is illustrative or simulated. No measured traffic, wallet, address or path appears in this paper.*
