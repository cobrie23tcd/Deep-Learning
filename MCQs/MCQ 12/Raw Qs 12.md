Raw Qs 12

5C16 DEEP LEARNING AND ITS APPLICATIONS,MCQ 12 - Physical Limits of AI
14 of 14 questions remaining
Test Content
Page 1 of 14
Question 1
Question 1
1
 Point
Question 1
Why is the scale of modern AI data centres increasingly measured in megawatts (MW) and gigawatts (GW) rather than solely in FLOPS? (choose one)

Option A
Because physical limits — especially electrical power supply and cooling — have become the primary binding constraints on deploying AI at scale.

Option B
Because FLOPS cannot be measured on modern GPU architectures.

Option C
Because data centres are legally classified as power stations rather than computing facilities.

Option D
Because modern AI models no longer perform floating-point operations.

Continue

Question 2
1
 Point
Question 2
Hardware energy efficiency for a benchmark LLM inference workload improved by roughly five orders of magnitude between 2014 (Kepler) and 2025 (Blackwell Ultra), yet total AI electricity consumption has continued to surge. Which economic phenomenon best explains this? (choose one)

Option A
Jevons' paradox: making computation cheaper and more efficient unlocks new applications and drives up overall demand.

Option B
Moore's law: transistor density doubles every two years, forcing power consumption to double at the same rate.

Option C
Amdahl's law: parallelisation overhead guarantees that faster GPUs always consume more energy per token.

Option D
The law of diminishing returns: newer GPUs consume more joules per token than older GPUs.

Continue

Question 3
Question 3
1
 Point
Question 3
Why has the rise of agentic AI caused total computation to grow much faster than the number of users? (choose one)

Option A
A single user task triggers many model invocations, tool calls, intermediate critiques, and parallel subagents (e.g., ~4x tokens for a single agent and ~15x for multi-agent systems vs. standard chat).

Option B
Agentic AI models cannot run on modern GPUs and must be executed on CPUs.

Option C
Agentic AI requires re-training the underlying foundation model from scratch for every user query.

Option D
Agentic AI disables quantisation and forces all inference to run in 64-bit floating point.

Continue

Question 4
Question 4
1
 Point
Question 4
According to 2025 CSO figures for Ireland, approximately what share of Ireland's total metered electricity consumption was used by data centres? (choose one)

Option A
Around 5%, roughly the same share as in 2015.

Option B
Around 12%, well below the consumption of urban dwellings.

Option C
Around 23%, exceeding all urban dwellings combined (18%) and approaching all Irish dwellings combined (28%).

Option D
Around 55%, more than all other business, industry, and dwellings combined.

Continue

Question 5
Question 5
1
 Point
Question 5
In 2025, data centres in Ireland consumed \(7.66\text{ TWh}\) of metered electricity over the year (\(8{,}760\) hours). What average continuous power load does this correspond to? (choose one)

Option A
About \(8.75\text{ MW}\)

Option B
About \(87.5\text{ MW}\)

Option C
About \(875\text{ MW}\)

Option D
About \(8.75\text{ GW}\)

Continue

Question 6
Question 6
1
 Point
Question 6
Which of the following statements about Ireland's electricity grid, real-time power constraints, and the CRU's 2025 data-centre connection policy are true? (select all that apply)

Option A
Matching annual energy totals (TWh) with renewables is not sufficient on its own; the grid must balance real-time power (MW) second by second to maintain a stable \(50\text{ Hz}\) frequency.

Option B
Sudden disconnection of large data-centre loads during a transient grid fault (such as the \(387\text{ MW}\) drop reported on 8 May 2025) creates a system-wide stability risk.

Option C
Under the CRU's 2025 connection policy, new data centres must bring 100% matching dispatchable generation or battery storage for their requested maximum import capacity and source at least 80% of annual demand from new, unsubsidised Irish renewables.

Option D
Because wind provides around 40% of domestic electricity output, Ireland no longer requires natural gas or electricity imports to balance its grid.

Select up to 4 options
Continue

Question 7
Question 7
1
 Point
Question 7
Why is the argument that "data centres account for only ~1% of global \(\text{CO}_2\) emissions" misleading from a climate and decarbonisation perspective? (choose one)

Option A
Unlike EVs and heat pumps — which displace fossil fuels — data centres add purely additional 24/7 electricity load, crowding out clean electricity needed to decarbonise transport and heating (and the 1% figure also omits embodied carbon).

Option B
Because data centres actually account for more than 25% of global \(\text{CO}_2\) emissions today.

Option C
Because global aviation emits less \(\text{CO}_2\) than data centres.

Option D
Because data centres only consume electricity during off-peak night-time hours when wind energy would otherwise be wasted.

Continue

Question 8
Question 8
1
 Point
Question 8
On relatively clean electricity grids, embodied carbon (Scope 3 emissions from hardware manufacturing and facility construction) is negligible compared to operational electricity emissions (Scope 2).

Option A
True

Option B
False

Continue

Question 9
Question 9
1
 Point
Question 9
Which metal dominates the functional power, cooling, and IT core of an AI data centre (requiring roughly 30--40 tonnes per MW), and why does it represent a major physical bottleneck? (choose one)

Option A
Copper: global ore grades have fallen to ~0.5% Cu (~200 tonnes of rock per tonne of copper), increasing mining energy nonlinearly, and new mines take ~17 years from discovery to output.

Option B
Aluminium: global bauxite reserves are expected to be completely exhausted within 5 years.

Option C
Iron: structural steel cannot be recycled once used in a data-centre shell.

Option D
Gold: modern GPUs require several tonnes of gold per megawatt for cooling pipes.

Continue

Question 10
Question 10
1
 Point
Question 10
Which of the following are single-point or highly concentrated mineral supply-chain bottlenecks for AI semiconductor manufacturing? (select all that apply)

Option A
Ultra-pure quartz (\(\ge 99.999\%\)) for silicon wafer crucibles, where Spruce Pine, North Carolina supplies 70--90% of global semiconductor-grade output.

Option B
Refining of critical minor metals such as gallium and germanium (needed for optical interconnects and power electronics), where China controls over 50--60% of global refining.

Option C
Concrete aggregates for the building shell, which can only be quarried in a single country.

Option D
Liquid nitrogen, which is only available as a by-product of copper mining.

Select up to 4 options
Continue

Question 11
Question 11
1
 Point
Question 11
Why does switching a data centre to closed-loop liquid cooling (using dry coolers) fail to eliminate its total water footprint? (choose one)

Option A
It reduces on-site evaporation (~25% direct water), but increases electricity use and still leaves ~70--75% indirect water consumed by power plants and semiconductor fabs.

Option B
Closed-loop liquid coolers still evaporate the exact same volume of freshwater on site as open cooling towers.

Option C
Closed-loop liquid cooling can only operate in arid desert climates.

Option D
Data centres use freshwater primarily to wash silicon chips after deployment rather than for cooling.

Continue

Question 12
Question 12
1
 Point
Question 12
Why is AI compute hardware described as a "short-lived consumable" compared to traditional infrastructure such as railways, bridges, or power plants? (choose one)

Option A
Practical GPU lifespans are only 3--5 years (due to 24/7 wear and rapid generational J/token gains), meaning over half of a 1 GW campus's capital cost must be repeatedly repurchased, re-paying both CapEx and embodied carbon.

Option B
GPUs physically melt after 6 months of training and must be replaced twice a year.

Option C
The concrete building shell of a data centre degrades after 3--5 years and must be demolished.

Option D
Electricity tariffs expire every 3 years, forcing operators to abandon their campuses.

Continue

Question 13
1
 Point
Question 13
What is the core "time-scale mismatch" that underpins the physical limits of AI growth? (choose one)

Option A
Software iterations (months) and GPU replacement cycles (3--5 years) run far faster than the physical buildout of power grids (5--10 years), nuclear/SMR capacity (10--15 years), and copper mines (10--18 years).

Option B
GPU manufacturing takes 15--20 years per generation, whereas power grids can be upgraded in a few months.

Option C
AI models take decades to train, whereas new copper mines can be opened within a single year.

Option D
Data-centre buildings last 5 years, whereas GPUs last 30--50 years.

Continue

Question 14
Question 14
1
 Point
Question 14
Which of the following statements accurately reflect the chapter's analysis of common "won't innovation solve this?" objections? (select all that apply)

Option A
Nuclear power and small modular reactors (SMRs) provide firm low-carbon power over the long term, but take 10--15+ years to permit and deploy — far slower than current AI growth.

Option B
Smaller, distilled models and algorithmic improvements lower energy per query, but historically trigger Jevons' paradox by unlocking far more always-on and agentic workloads.

Option C
Continued improvements in GPU joules-per-token efficiency guarantee that global data-centre electricity consumption will decline before 2030.

Option D
The exponential growth typical of the tech industry is colliding with the hard, linear pace of physical infrastructure buildout.

Select up to 4 options
