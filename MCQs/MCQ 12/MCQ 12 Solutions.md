# MCQ 12 - Physical Limits of AI: Worked Solutions

**Main source:** [handout-12-physical-limits.pdf](<../../Lecture%20Slides/handout-12-physical-limits.pdf>)

## Questions

### Question 1

Why is the scale of modern AI data centres increasingly measured in megawatts (MW) and gigawatts (GW) rather than solely in FLOPS? (choose one)

- A. Because physical limits — especially electrical power supply and cooling — have become the primary binding constraints on deploying AI at scale.
- B. Because FLOPS cannot be measured on modern GPU architectures.
- C. Because data centres are legally classified as power stations rather than computing facilities.
- D. Because modern AI models no longer perform floating-point operations.

### Question 2

Hardware energy efficiency for a benchmark LLM inference workload improved by roughly five orders of magnitude between 2014 (Kepler) and 2025 (Blackwell Ultra), yet total AI electricity consumption has continued to surge. Which economic phenomenon best explains this? (choose one)

- A. Jevons' paradox: making computation cheaper and more efficient unlocks new applications and drives up overall demand.
- B. Moore's law: transistor density doubles every two years, forcing power consumption to double at the same rate.
- C. Amdahl's law: parallelisation overhead guarantees that faster GPUs always consume more energy per token.
- D. The law of diminishing returns: newer GPUs consume more joules per token than older GPUs.

### Question 3

Why has the rise of agentic AI caused total computation to grow much faster than the number of users? (choose one)

- A. A single user task triggers many model invocations, tool calls, intermediate critiques, and parallel subagents (e.g., ~4x tokens for a single agent and ~15x for multi-agent systems vs. standard chat).
- B. Agentic AI models cannot run on modern GPUs and must be executed on CPUs.
- C. Agentic AI requires re-training the underlying foundation model from scratch for every user query.
- D. Agentic AI disables quantisation and forces all inference to run in 64-bit floating point.

### Question 4

According to 2025 CSO figures for Ireland, approximately what share of Ireland's total metered electricity consumption was used by data centres? (choose one)

- A. Around 5%, roughly the same share as in 2015.
- B. Around 12%, well below the consumption of urban dwellings.
- C. Around 23%, exceeding all urban dwellings combined (18%) and approaching all Irish dwellings combined (28%).
- D. Around 55%, more than all other business, industry, and dwellings combined.

### Question 5

In 2025, data centres in Ireland consumed \(7.66\text{ TWh}\) of metered electricity over the year (\(8{,}760\) hours). What average continuous power load does this correspond to? (choose one)

- A. About \(8.75\text{ MW}\)
- B. About \(87.5\text{ MW}\)
- C. About \(875\text{ MW}\)
- D. About \(8.75\text{ GW}\)

### Question 6

Which of the following statements about Ireland's electricity grid, real-time power constraints, and the CRU's 2025 data-centre connection policy are true? (select all that apply)

- A. Matching annual energy totals (TWh) with renewables is not sufficient on its own; the grid must balance real-time power (MW) second by second to maintain a stable \(50\text{ Hz}\) frequency.
- B. Sudden disconnection of large data-centre loads during a transient grid fault (such as the \(387\text{ MW}\) drop reported on 8 May 2025) creates a system-wide stability risk.
- C. Under the CRU's 2025 connection policy, new data centres must bring 100% matching dispatchable generation or battery storage for their requested maximum import capacity and source at least 80% of annual demand from new, unsubsidised Irish renewables.
- D. Because wind provides around 40% of domestic electricity output, Ireland no longer requires natural gas or electricity imports to balance its grid.

Select up to 4 options.

### Question 7

Why is the argument that "data centres account for only ~1% of global \(\text{CO}_2\) emissions" misleading from a climate and decarbonisation perspective? (choose one)

- A. Unlike EVs and heat pumps — which displace fossil fuels — data centres add purely additional 24/7 electricity load, crowding out clean electricity needed to decarbonise transport and heating (and the 1% figure also omits embodied carbon).
- B. Because data centres actually account for more than 25% of global \(\text{CO}_2\) emissions today.
- C. Because global aviation emits less \(\text{CO}_2\) than data centres.
- D. Because data centres only consume electricity during off-peak night-time hours when wind energy would otherwise be wasted.

### Question 8

On relatively clean electricity grids, embodied carbon (Scope 3 emissions from hardware manufacturing and facility construction) is negligible compared to operational electricity emissions (Scope 2).

- A. True
- B. False

### Question 9

Which metal dominates the functional power, cooling, and IT core of an AI data centre (requiring roughly 30--40 tonnes per MW), and why does it represent a major physical bottleneck? (choose one)

- A. Copper: global ore grades have fallen to ~0.5% Cu (~200 tonnes of rock per tonne of copper), increasing mining energy nonlinearly, and new mines take ~17 years from discovery to output.
- B. Aluminium: global bauxite reserves are expected to be completely exhausted within 5 years.
- C. Iron: structural steel cannot be recycled once used in a data-centre shell.
- D. Gold: modern GPUs require several tonnes of gold per megawatt for cooling pipes.

### Question 10

Which of the following are single-point or highly concentrated mineral supply-chain bottlenecks for AI semiconductor manufacturing? (select all that apply)

- A. Ultra-pure quartz (\(\ge 99.999\%\)) for silicon wafer crucibles, where Spruce Pine, North Carolina supplies 70--90% of global semiconductor-grade output.
- B. Refining of critical minor metals such as gallium and germanium (needed for optical interconnects and power electronics), where China controls over 50--60% of global refining.
- C. Concrete aggregates for the building shell, which can only be quarried in a single country.
- D. Liquid nitrogen, which is only available as a by-product of copper mining.

Select up to 4 options.

### Question 11

Why does switching a data centre to closed-loop liquid cooling (using dry coolers) fail to eliminate its total water footprint? (choose one)

- A. It reduces on-site evaporation (~25% direct water), but increases electricity use and still leaves ~70--75% indirect water consumed by power plants and semiconductor fabs.
- B. Closed-loop liquid coolers still evaporate the exact same volume of freshwater on site as open cooling towers.
- C. Closed-loop liquid cooling can only operate in arid desert climates.
- D. Data centres use freshwater primarily to wash silicon chips after deployment rather than for cooling.

### Question 12

Why is AI compute hardware described as a "short-lived consumable" compared to traditional infrastructure such as railways, bridges, or power plants? (choose one)

- A. Practical GPU lifespans are only 3--5 years (due to 24/7 wear and rapid generational J/token gains), meaning over half of a 1 GW campus's capital cost must be repeatedly repurchased, re-paying both CapEx and embodied carbon.
- B. GPUs physically melt after 6 months of training and must be replaced twice a year.
- C. The concrete building shell of a data centre degrades after 3--5 years and must be demolished.
- D. Electricity tariffs expire every 3 years, forcing operators to abandon their campuses.

### Question 13

What is the core "time-scale mismatch" that underpins the physical limits of AI growth? (choose one)

- A. Software iterations (months) and GPU replacement cycles (3--5 years) run far faster than the physical buildout of power grids (5--10 years), nuclear/SMR capacity (10--15 years), and copper mines (10--18 years).
- B. GPU manufacturing takes 15--20 years per generation, whereas power grids can be upgraded in a few months.
- C. AI models take decades to train, whereas new copper mines can be opened within a single year.
- D. Data-centre buildings last 5 years, whereas GPUs last 30--50 years.

### Question 14

Which of the following statements accurately reflect the chapter's analysis of common "won't innovation solve this?" objections? (select all that apply)

- A. Nuclear power and small modular reactors (SMRs) provide firm low-carbon power over the long term, but take 10--15+ years to permit and deploy — far slower than current AI growth.
- B. Smaller, distilled models and algorithmic improvements lower energy per query, but historically trigger Jevons' paradox by unlocking far more always-on and agentic workloads.
- C. Continued improvements in GPU joules-per-token efficiency guarantee that global data-centre electricity consumption will decline before 2030.
- D. The exponential growth typical of the tech industry is colliding with the hard, linear pace of physical infrastructure buildout.

Select up to 4 options.

## Answer summary

| Q | Answer |
|---|--------|
| 1 | A |
| 2 | A |
| 3 | A |
| 4 | C |
| 5 | C |
| 6 | A, B, C |
| 7 | A |
| 8 | B (False) |
| 9 | A |
| 10 | A, B |
| 11 | A |
| 12 | A |
| 13 | A |
| 14 | A, B, D |

## Question 1

**Final answer: A**

At scale, electricity supply and cooling impose the deployment limits; MW/GW describe those physical constraints directly.

Lecture source: pp. 3-5.

## Question 2

**Final answer: A**

Jevons’ paradox explains that greater efficiency lowers cost per computation and therefore encourages much larger total demand.

Lecture source: pp. 6-10.

## Question 3

**Final answer: A**

Agentic systems run repeated model calls, tool calls, critiques and subagents, causing token/computation use to scale beyond user count.

Lecture source: p. 10.

## Question 4

**Final answer: C**

Data centres used about 23% of Ireland's metered electricity in 2025, compared with 18% for urban dwellings and 28% for all dwellings.

Lecture source: pp. 13-14.

## Question 5

**Final answer: C**

\[
P=\frac{7.66\times10^6\ \mathrm{kWh}}{8760\ \mathrm{h}}
\approx875000\ \mathrm{kW}=875\ \mathrm{MW}.
\]

Lecture source: p. 15.

## Question 6

**Final answer: A, B, C**

Annual TWh alone is insufficient because real-time MW balance is essential. Sudden 387 MW load loss caused grid imbalance. The 2025 CRU policy requires matching dispatchable/storage capacity and 80% additional unsubsidised Irish renewable demand. D is false because Ireland still uses gas and imports.

Lecture source: pp. 17-22.

## Question 7

**Final answer: A**

The 1% figure omits embodied carbon and the opportunity cost of clean 24/7 electricity that could decarbonise transport and heating. Data-centre load is additional rather than replacing fossil-fuel demand.

Lecture source: pp. 20-22.

## Question 8

**Final answer: B (False)**

On clean grids, embodied carbon becomes a much larger fraction of lifetime emissions and can reach around 40% of the total.

Lecture source: p. 23.

## Question 9

**Final answer: A**

Copper dominates the power, cooling and IT core, and low ore grades increase extraction energy while new mines have long lead times.

Lecture source: pp. 25-26.

## Question 10

**Final answer: A, B**

Ultra-pure quartz and gallium/germanium refining are highly concentrated. The concrete and liquid-nitrogen alternatives have no evidence of such single-point AI supply bottlenecks.

Lecture source: p. 27.

## Question 11

**Final answer: A**

Closed-loop cooling removes much direct evaporative water use but indirect water in power and fabs remains. The slides give approximately 25% direct and 70-75% indirect water.

Lecture source: p. 28.

## Question 12

**Final answer: A**

GPU lifetimes are estimated at 3-5 years because of wear and rapid efficiency gains. This creates repeated CapEx and embodied-carbon repayment.

Lecture source: p. 29.

## Question 13

**Final answer: A**

Software improves quickly, GPUs are replaced every few years, while power grids, new nuclear or copper mines require much longer construction and permitting times.

Lecture source: p. 11 and pp. 26-34.

## Question 14

**Final answer: A, B, D**

Nuclear/SMRs are slow to deploy, efficiency gains can increase demand, and exponential technology growth clashes with linear physical infrastructure buildout. C is false because efficiency improvements do not guarantee declining total consumption.
