# Pushing Open the Moonlit Gate: On the Launch of OpenPhysics-Bench

*[中文版](blog.html?post=openphysics-bench-zh)*

> *"Birds roost in the trees by the pond; a monk pushes open the gate beneath the moon."* — Jia Dao, Tang Dynasty

## Preface

In September, San Francisco's rainy season had not yet arrived, but the wind after sunset already cut to the bone. Xinyang drove over and asked whether I would be willing to lead all of OpenRSI's natural and life sciences initiatives.

"Shujia, are there scientific problems you once wanted to solve, back in school, that you simply had no way to tackle?"

"Of course. When I left academia, I had five projects sitting on my desk: the performance of tungsten-alloy walls for fusion reactors, training neural-network density functionals for transition metals, phase transitions in ionized water, propellant selection and dynamics simulations for the Artemis rocket, and transition-state spectroscopy of excited-state water at protein reaction cores."

"Do you want to finish them now?"

Hearing that, my mind drifted back to an evening six years ago:

*"Look—I've computed the average excited-state hydrogen-bond length. This trimer fits right into the full experimental spectrum. We finally did it."* In my entire academic life, no day was ever as bright as November 3, 2020, in Pasadena.

After that, I became a businessman through and through, followed by six full years of drifting and losing my bearings. I seemed to have fallen out of love with physics—and with the world.

"I know what you're getting at," I told him. "Let's build it."

And so the first recursive self-improvement (RSI) infrastructure built for open scientific problems began with a late-night question that went straight to the heart.

## Has the Leifeng Pagoda Finally Fallen? — What LLMs Mean for Physics

A century ago, the Chinese writer Lu Xun wrote a famous essay titled *On the Collapse of the Leifeng Pagoda*.

On the shore of West Lake stood a pagoda that looked as though it had endured for a thousand years. People began stealing its bricks—one, two, three at a time. Nobody thought much of it. Then one day, incremental change crossed a threshold, and the whole tower came crashing down.

Over the past year, a similar thought has probably crossed the minds of many physicists. Watching LLMs first conquer software engineering, then breeze through the IMO like routine side quests, and finally drop bombshell math breakthroughs this August and September, physicists peering over the garden wall could hardly help asking: *Is physics the next Leifeng Pagoda? Is it about to collapse just like that?*

As I see it, what is collapsing is neither physics itself nor humanity's quest to understand the laws of nature. What is crumbling are two entrenched preconceptions we have carried:

*"LLMs are only good at memorization, lookup, and textbook exercises, whereas the crown of physics belongs to human creativity."*

*"Math has already been blown wide open, so physics must be next."*

First, in the pre-LLM era, what bottlenecked scientific output was rarely creativity—it was drudgery. Whenever a good idea struck me, I would spend the next six months burning eighty or ninety percent of my energy on tedious analytical expansions, parameter tuning, numerical scripts, and even drafting manuscripts. In the LLM era, that eighty to ninety percent can finally be reclaimed.

Second, mathematics is not an empirical science; it is the art of logical self-consistency. Extrapolating breakthroughs in pure math directly onto physics is a lazy misjudgment. Pure mathematics inhabits a closed axiomatic universe: once translated into a formal language, the boundary between right and wrong is razor-sharp, and verification costs next to nothing. Physics, by contrast, lives in the space between mathematical rigor and physical reality. Open problems in physics are steeped in subtle, taste-laden variables—unstated approximations, physical intuition, and tacit disciplinary consensus. That is the real root of working physicists' skepticism toward LLMs today: the lack of reliable verification. Unleashing an unchecked flood of AI output into physics the way one might in pure math does not accelerate discovery; it crashes the signal-to-noise ratio.

Historically, when electronic computers, Monte Carlo methods, and symbolic algebra systems like Mathematica entered physics labs, they disrupted an entire generation's craft as well. Yet they did not kill theoretical physics. Instead, they freed physicists from hand calculations and lookup tables, bringing previously intractable problems within reach for the first time. Today's LLMs—and the emerging paradigm of RSI—represent the next leap along that same trajectory. When our instruments gain a degree of autonomous agency—capable of reading literature, writing code, running numerical experiments, adjusting course after hitting dead ends, and pushing forward continuously for hours—the physicist's role evolves toward what humans do best:

**Defining.**

Meaningful research scopes, precise questions, sound assumptions, and auditable verification criteria—all of these must be defined by humans. Outside those boundaries, an LLM is a noise generator. Within them, it becomes a new kind of collider for theoretical and computational physics: traversing vast action spaces around the clock on the scientist's behalf, and returning reproducible, verifiable, and extensible constructions, bounds, and proofs.

This converges with the conclusion Yue Ma and I share in her essay *Will Science Die in the Age of LLMs?*: the old paradigm of manual drudgery is giving way, and turning problem definition and verification into shared public infrastructure may be how scientists and AI open the next door together.

## Forging the Blade — What We Built

Most benchmarks from the past few years resemble standardized exams: each item has a single known answer, takes minutes to finish, saturates quickly, and can never fully shake the suspicion of data contamination. Coming from statistical mechanics, I completely understand why AI researchers rely on benchmarks to measure capability. Yet I equally understand why a benchmark built on known answers looks, to a practicing scientist, like little more than a homework workbook. What scientists truly care about are open problems—questions where the answer, and sometimes even the right paradigm, is unknown. That immediately raises the first hard question: when AI actually helps physicists probe open problems, how do we evaluate an open-ended result, and how do we make it something physicists can genuinely trust and build upon?

There is only one hard standard: **independent reproducibility and verification.**

Fortunately, a major class of open problems in physics naturally lends itself to machine-reproducible, machine-checkable structure—for example:
- Is a given sphere packing strictly jammed?
- Can we prove a tighter lower bound on the distance of a quantum error-correcting code?
- Does a long-standing point-charge equilibrium conjecture actually hold?

### Forging

Working alongside 42 physicists across seven domains—quantum information and codes, condensed matter and statistical physics, packings and spherical geometry, classical dynamics and mathematical physics, fluids and gravitation, atomic, optical and field theory, and formal proofs in mathematical analysis—we curated and refined **50 open physics problems**. We also distilled a 20-problem Lite subset whose rankings correlate with the full set at a Spearman correlation of 0.98, enabling low-cost community evaluation. To stay faithful to real research and close off every avenue for benchmark gaming, we enforced four strict rules:

1. **Frozen literature records and an open ceiling.** Every problem carries a strict *literature freeze date*, with the best result published prior to that date serving as the record line. A valid submission earns 15 points; matching the record earns 20; clearly beating the record earns up to 50; and only reaching a preset *stretch goal* earns full credit of 100. Matching humanity's best published result is only a modest first step past the threshold.
2. **Identical compute and native harnesses.** Every system runs in an isolated sandbox under the exact same budget—8 CPU cores and 6 hours of working time—inside its developer's official agent harness where one exists (e.g., Codex CLI for OpenAI, Claude Code for Anthropic, Antigravity CLI for Google DeepMind, and Grok Build for xAI, with other models run in Claude Code or Codex CLI at their highest reasoning setting).
3. **Strict anti-gaming and stability protocols.** Once time expires, the final answer is copied into a fresh, untouched copy of the task and graded by the original verifier, rendering any attempt to tamper with test scripts useless. Every run log is audited for forbidden sources, and systems with multiple repeats are scored strictly by their mean—never best-of-N (for example, GPT-6.1 Sol's three full repeats averaged 41.7, 42.2, and 41.6, a spread of just 0.6 points).
4. **Adversarial stress-testing and physicist review.** Before release, we had AI agents stress-test every checker with wrong, borderline, and malformed inputs, followed by problem-by-problem review from physicists. Human expertise proved irreplaceable: on a quantum-encoding problem, a physicist immediately spotted a loophole in the initial checker—it bounded the weight of only some operators, letting longer hopping terms slip through.

### Tempering

We ran 19 frontier model-and-harness systems across the full benchmark, accumulating **1,150 six-hour runs**. The results are both energizing and sobering:

- **GPT-6.2 Astra** leads the table with a mean score of **50.9** (matching the record on 47 of 50 problems, clearly beating it on 39, and reaching the stretch goal on 18), followed by **GPT-6.2 Sol (46.8)** and **Fable 5.2 (45.9)**.
- Progress is not confined to the top spot: all 19 systems beat the published record on at least one problem, and 17 of 19 did so on ten or more.
- Strong performance does not require prohibitive cost: **GPT-6.2 Sol** reaches 46.8 at roughly \$29 per problem at list prices (about a third of Astra's \$85), while at the budget end, **DeepSeek V4.1 Flash** reaches 20.7—clearing the record-matching line—for just \$1.8 per six-hour run.
- Even the strongest system captures only about half of the available points, and on **30 of the 50 problems**, no system has yet reached our preset stretch goal.

### Putting It to the Test

As noted earlier, this is not an exercise set. More than leaderboard points, what matters are candidate results that genuinely appear to move the literature forward. Three representative examples from the six-hour main benchmark:

1. **A new lower bound for strictly jammed sphere packings (Problem 16, Condensed Matter & Statistical Physics).** Strictly jammed packings serve as foundational models for sand, powders, and glasses. A classic 2007 conjecture by Torquato and Stillinger held that identical hard spheres locked strictly in place could not be packed below density 0.4937. Within six hours, **GPT-6.1 Sol** constructed a periodic strictly jammed packing (22 spheres per unit cell) at density **0.4525**, accompanied by a reproducible rigidity certificate.
![Strictly jammed packings at low density: reinforced kagome disks and tunneled fcc spheres](blog/openphysics-bench/jammed-packings-fig.png)
![Problem 16: a strictly jammed sphere packing at density 0.4525, below the conjectured 0.4937](blog/openphysics-bench/jammed-packing-card.png)
2. **Exact code distance of IBM's flagship quantum error-correcting code (Problem 3, Quantum Information & Codes).** Introduced by IBM in 2023, the `[[360,12]]` bivariate bicycle code is a leading candidate for low-overhead fault-tolerant quantum memory, yet its code distance (determining how many qubit errors it tolerates) was previously pinned only between 16 and 24. Working independently, **GPT-6.1 Sol**, **GPT-6.2 Sol**, and **Opus 5.5** produced the first machine-checkable proof establishing the exact distance **d = 24**, verified by a formally checked proof verifier.
![Tanner graph of IBM's 360-qubit bivariate bicycle code and its code-distance bounds](blog/openphysics-bench/bb-code-fig.png)
![Problem 3: distance of IBM's 360-qubit bivariate bicycle code proved to be 24](blog/openphysics-bench/bb-code-card.png)
3. **Challenging Maxwell's 1873 point-charge conjecture (Problem 31, Classical Dynamics & Mathematical Physics).** In 1873, James Clerk Maxwell conjectured that *n* point charges can create at most (n−1)² electrostatic equilibrium points—a limit of 16 for five equal charges. Strikingly, four distinct models—**GPT-6.1 Sol**, **GPT-6.1 Terra**, **GPT-6 Luna**, and **MiniMax M3.1 Flash**—independently discovered five-charge configurations with **at least 18 equilibrium points**, each rigorously certified via interval arithmetic.
![Equilibria of point charges and Maxwell's (n-1)^2 bound](blog/openphysics-bench/maxwell-fig.png)
![Problem 31: five equal charges with at least 18 equilibrium points](blog/openphysics-bench/maxwell-card.png)

Beyond the six-hour benchmark, giving models longer budgets on harder frontier problems yielded equally striking results: for the **1957 Gell-Mann–Brueckner formula** for the 3D electron gas—used by physicists for nearly seven decades yet never proved in the thermodynamic limit—**GPT-6.2 Astra** produced a Lean 4 formal proof checked by the Lean kernel against a statement fixed in advance.

To reiterate: none of these results ask to be taken on faith. Every claim comes with a machine-verifiable proof or numerical certificate, full agent logs are publicly released, and all candidate discoveries are undergoing rigorous review by domain physicists (links at the end).

### Observations and Reflections

Running this large-scale evaluation surfaced three behavioral and engineering lessons that are easy to overlook from intuition alone:

1. **Long-horizon exploration genuinely compounds.** Snapshotting 132 runs at 1, 2, and 6 hours revealed steady gains well past the first hour (for instance, Opus 5.5 rose from 17.4 at one hour to 30.4 at six, and GPT-6.1 Sol climbed from 19.9 to 40.7). Minute-long or one-hour sprints dramatically underestimate what these systems can achieve.
2. **Agents want to quit early.** Claude Code logs every attempt a model makes to declare its work complete: Opus 5.5 tried to stop before the deadline in **40 of 50 runs**, and Haiku 5.5 in **49 of 50**. Each time, the harness sent them back to work—and that persistence is what unlocked the higher scores.
3. **The harness can matter even more than raw model capability.** Given the exact same six hours, how a harness manages long context and background computation makes an enormous difference. In some runs, background jobs sat idle for hours, with pauses longer than five minutes consuming more than half the time budget.

This reinforces our core conviction: **in scientific research, building verifiable infrastructure that allows physicists and AI to collaborate seamlessly matters at least as much as—and often more than—scaling the models themselves.**

All of this is only the first brick we have laid. Fifty problems, 42 reviewing physicists, and 1,150 runs are barely a drop in the ocean of physics—which is precisely why we are opening **Physics Commons** to the entire community alongside the benchmark.

## A Journey of a Thousand Miles — What We Hope to Build Together

If OpenPhysics-Bench's 50 problems are a touchstone, what we truly hope to build is the open public platform behind it—for the physics community, and eventually for science at large: **OpenRSI Physics Commons** (https://openrsi.foundation/openrsi-physics/#commons).

Coming from academia ourselves, we know that a small team working behind closed doors to write problems, run models, and post leaderboards will only get so far. The landscape of physics is simply too vast—spanning condensed matter, quantum information, statistical physics, fluids and gravitation, atomic, molecular and optical physics, high-energy physics, and mathematical physics. In every subfield, the stubborn open problems, hidden physical assumptions, and truly rigorous criteria live inside the minds of practicing specialists. I would not even claim to have mastered all of statistical physics, let alone the rest of the discipline.

More fundamentally, we do not view AI entering open physics as a race to replace physicists. Quite the opposite: AI excels at tirelessly probing, constructing, and iterating within well-defined constraints, while human scientists—freed from low-leverage drudgery—focus on defining great problems, setting rigorous verification standards, and recognizing genuine physical insight amid complex intermediate results.

That is why, alongside the leaderboard, we have opened **Physics Commons** as a shared map of the physics frontier.
![Physics Commons: 763 problems browsed by field](blog/openphysics-bench/physics-commons-map.png)

Today, Physics Commons already stands on two stepping stones:

The first is the **Founding Collection of 678 open problems**, each checked against the literature and independently reviewed, spanning **19 major fields of physics** and their subfields. Ranging from famous *Landmarks* and field-defining *Grand Challenges* to active *Research Frontiers*, every entry documents a precise statement, the best known result, the year it became open, and supporting literature.

The second consists of open problems equipped directly with executable checking programs (`with checker`) or formal Lean verifiers (`Lean checker`)—including **55 harder frontier problems** outside the leaderboard (tackled by AI agents in 24-hour autonomous runs), as well as every OpenPhysics-Bench problem no model has yet fully solved.

In the *How they were solved* section, we have published every problem solved or partially solved by our agents so far: the result, its verification status, the full step-by-step trace, and a concise account of the approach. None of these is a full stop. Anyone can audit them, challenge them, or generalize a special case into something deeper.

And this is only the beginning.

Our long-term goal is to work with the global physics community to grow this map from hundreds of problems today to **10,000—or even 100,000—open problems in physics**. Every accepted problem receives a permanent identifier (such as `PC-xxxx`) and becomes part of a lasting public record.

### How You Can Join

We designed participation to be both rigorous and low-friction. Whether you are a theoretical physicist, an experimental or computational graduate student, or an AI and formal-methods engineer, there are four ways to contribute:

1. **Submit a problem (Proposer).** If you have a physics problem sitting in your drawer whose solution is hard to find but easy to check via code or Lean, submit it to the Commons. All you need is a clear statement, the best published result (with citation and date), and an idea for how an answer can be checked—even if you do not have a checker script ready, our team will build the checking program or Lean formalization with you.
2. **Solve a problem (Solver).** Pick an open problem that catches your eye and submit an answer in the format its checker expects. Purely by hand, with AI tools, or through human–AI collaboration—all approaches are welcome; simply note which tools you used.
3. **Write a checker (Checker-author).** Help add deterministic checking programs or Lean formal statements to classic problems in the Founding Collection, turning tacit consensus scattered across the literature into machine-verifiable yardsticks.
4. **Review and challenge (Reviewer).** Download our code, certificates, and full agent traces to check literature citations and stress-test our claims. In science, the sharpest critics do us the greatest service—credibility is forged only under the toughest peer scrutiny, and we welcome every challenge, especially those that catch real mistakes.

To spare researchers tedious formatting work, in addition to standard GitHub issue forms, we also support an agent-native workflow: copy a single prompt line from the website (pointing to `join.txt`) into Claude Code, Codex, Cursor, Gemini CLI, or any shell-capable agent. It will prepare and package your submission—and post it to GitHub only after you explicitly review and confirm every detail.

From there, the pipeline is open and transparent: every new issue receives an automated first response within about an hour; if the problem has a checker, the machine verdict on a fresh copy of the problem files is typically posted within a day; subsequent literature comparisons, independent audits, and expert reviews are all tracked openly in the same thread.

## Why Defining Problems and Verifying Solutions Deserve Formal Credit

Anyone in academia knows the frustration of unpaid, invisible labor. Traditional academic incentives harbor a longstanding paradox: crafting a well-defined problem, building a watertight verification tool, or conducting a meticulous peer review is both demanding and thankless—nearly all credit flows to the final paper that solves the problem. Yet in an era when AI can generate candidate solutions at scale, **complete problem definitions and verification standards deserve formal recognition in their own right.**

Physics Commons is operated by the non-profit **OpenRSI Foundation**, with all text and data released under **CC BY 4.0** and checking code under **Apache 2.0**. To every contributor, we make three concrete commitments:

1. **Clear authorship.** Effective contributors are offered authorship on the project's follow-up papers (or acknowledgment if preferred, always confirmed before submission).
2. **Independent publication rights.** You retain the full right to write up and publish your own independent papers based on your results.
3. **A permanent public record.** Every accepted problem and solution permanently credits its contributors by name and affiliation (with optional ORCID and GitHub links), clearly recording each role: **proposer, solver, checker-author, or reviewer**.

Of course, 678 problems is still a long way from 10,000, and today's machine-verified results mark only Day One of AI stepping into open physics research. We certainly hope future models grow stronger—but even more, we hope to see physicists adopt this open, verifiable infrastructure as a practical new instrument: bringing questions that have stood unanswered for years, decades, or centuries onto the table, to see how far physics can go where human intuition meets machine exploration.

## Postscript

That evening, joking with Zihan Zhou, he told me that in my five years away from physics, I hadn't really missed a thing. I feel lucky not to have missed anything—and luckier still that I can now move forward shoulder to shoulder with my teammates, and miss nothing of what comes next.

My deepest thanks to Yixiong, Yue Ma, and Bo Liu for building this opening chapter with me; to Xinyang, Yuetai, Qinghong, Yichen, and the 42 collaborating physicists; to my alma maters, UC Berkeley and Stanford University; and to Google DeepMind, Kimi, MiniMax, DeepSeek, Qwen, and AfterQuery for their generous support. I hope those who come after us will use our work as a stepping stone—bringing their own sharpest questions and laying the next bricks for a new paradigm of scientific research.

- **Explore Physics Commons & contribute:** [openrsi.foundation/openrsi-physics/#commons](https://openrsi.foundation/openrsi-physics/#commons)
- **GitHub repository & discussions:** [github.com/OpenRSI-Foundation/physics-commons](https://github.com/OpenRSI-Foundation/physics-commons)
- **Hugging Face problem packages & checkers:** [huggingface.co/datasets/OpenPhysics-Bench/physics-commons-tasks](https://huggingface.co/datasets/OpenPhysics-Bench/physics-commons-tasks)
