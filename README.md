
# Six Sigma Green Belt – Complete Revision Guide

[Site is here](define.html)

Think of Six Sigma as a detective story in a factory.

The factory is losing money, customers are complaining, and products have defects. Your job as a Green Belt is to investigate, find the culprit, fix the problem and make sure it never returns.

Let's understand the concepts in that order.

---

## 1. First, understand the big picture

### BPR vs Six Sigma vs Lean vs Kaizen

| Concept       | Meaning                                                              | Simple example                                    |
| ------------- | -------------------------------------------------------------------- | ------------------------------------------------- |
| **BPR**       | Radical process redesign                                             | Replace the entire manual process with automation |
| **Six Sigma** | Align and maintain a process while reducing variation and defects    | Improve the existing process to reduce errors     |
| **Lean**      | Eliminate waste                                                      | Remove unnecessary movement and waiting           |
| **Kaizen**    | Continuous small improvements                                        | Improve one small activity every day              |

**Funny example:**

Your factory has a person whose full-time job is turning a machine ON and OFF.

- **BPR:** Remove the person and completely redesign the machine.
- **Six Sigma:** Ensure the machine operates consistently.
- **Lean:** Remove unnecessary steps in operating it.
- **Kaizen:** Improve the ON/OFF switch so it's easier to use.

### Requirements before implementing Six Sigma

- **Hygiene:** Clean and safe workplace.
- **Discipline on floor:** Employees follow basic rules.
- **Operational process for 6 months:** Enough operating history.
- **Stable process:** Process should be reasonably consistent before improvement.

> **Remember:** Don't try to improve a process that doesn't even know how to behave!

### What is Six Sigma?

A disciplined, data-driven business methodology to increase customer satisfaction and profitability by streamlining operations, improving quality and eliminating defects.

### Six Sigma hierarchy – Role players

| Role                        | Responsibility                                     |
| --------------------------- | -------------------------------------------------- |
| **Champion**                | Business sponsor; provides direction and resources |
| **MBB** (Master Black Belt) | Six Sigma expert and mentor                        |
| **BB** (Black Belt)         | Leads major improvement projects                   |
| **GB** (Green Belt)         | Leads smaller projects or supports BB projects     |
| **YB** (Yellow Belt)        | Basic knowledge; supports projects                 |
| **WB** (White Belt)         | Awareness and basic understanding                  |

> **Green Belt:** Usually spends around 25% of working time on Six Sigma projects.

---

## 2. DMAIC – The complete journey

| Phase           | Question                                                          |
| --------------- | ----------------------------------------------------------------- |
| **D** – DEFINE  | What is the problem? Who is the customer? What do they need?      |
| **M** – MEASURE | How bad is the problem? Collect data and establish the baseline.  |
| **A** – ANALYZE | Why is the problem happening? Identify and validate root causes.  |
| **I** – IMPROVE | What is the best solution? Test and implement it.                 |
| **C** – CONTROL | How do we ensure the problem never comes back?                    |

**One-line memory trick:**

> Define the problem → Measure the pain → Analyze the culprit → Improve the situation → Control the comeback.

### DEFINE Phase – Steps 1, 2 and 3

Think of the pizza factory story.

Customers are complaining that pizzas are cold, delivered late and missing toppings.

Before jumping in and fixing machines, you must understand **WHAT** is the problem, **WHO** is affected, **WHAT** they expect, and **WHICH** process you are going to improve.

That's the Define phase.

#### Step 1: Understand customer and business requirements

**Objective:** Understand what customers want and translate their expectations into measurable requirements.

##### 1.1 Voice of Customer (VOC)

Collect what customers are saying, expecting and complaining about.

- **Example:** Customers say, "My pizza arrives cold and late."
- **Sources:** Surveys, interviews, complaints, feedback and reviews.

> **Remember:** VOC = Customer's voice, not management's assumption.

##### 1.2 Affinity Diagram

Organize a large number of ideas or complaints into logical groups.

**Example:** You collect 100 customer complaints.

| Group          | Complaints                   |
| -------------- | ---------------------------- |
| Delivery       | Late delivery, wrong address |
| Quality        | Cold pizza, burnt pizza      |
| Order accuracy | Missing toppings, wrong size |

> **Remember:** Affinity = Group similar things together.

##### 1.3 Translating Needs to Requirements

Convert vague customer expectations into measurable specifications.

| Customer says (VOC)     | Measurable requirement          |
| ----------------------- | ------------------------------- |
| Pizza should be hot     | Temperature at delivery ≥ 60 °C |
| Delivery should be fast | Delivery within 30 minutes      |
| Pizza should be correct | 99.5% order accuracy            |

> **Remember:** Customer speaks in feelings; Six Sigma converts them into numbers.

##### 1.4 Kano Analysis

Classifies customer requirements based on their impact on satisfaction.

Three important categories:

| Category                   | Meaning                                    | Pizza example           |
| -------------------------- | ------------------------------------------ | ----------------------- |
| **Basic** (Must-be)        | Expected. Absence causes dissatisfaction   | Pizza is not burnt      |
| **Performance**            | Better performance means more satisfaction | Faster delivery         |
| **Excitement** (Delighter) | Unexpected feature that delights customers | Free dessert with pizza |

**Memory trick:**

- **Basic** = Must have.
- **Performance** = More is better.
- **Excitement** = Wow factor!

##### 1.5 Critical To Quality (CTQ) Drilldown Tree

Break a broad customer requirement into measurable parameters.

**Example:**

| Customer need             | Driver        | Measurable CTQ |
| ------------------------- | ------------- | -------------- |
| Happy with pizza delivery | Hot pizza     | ≥ 60 °C        |
|                           | Fast delivery | ≤ 30 min       |

> Customer need → Drivers → Measurable CTQs

> **Remember:** CTQ = Convert customer happiness into measurable numbers.

#### Step 2: Complete the Project Charter

**Objective:** Formally define the project, assign responsibilities and align everyone.

##### 2.1 Project Charter

A formal document that defines what the project will achieve.

Typically contains:

- **Business case:** Why is this project important?
- **Problem statement:** What is going wrong?
- **Goal statement:** What improvement is expected?
- **Scope:** What is included and excluded?
- **Timeline:** When will it be completed?
- **Team:** Who is involved?
- **Expected benefits:** What savings or improvements are expected?

**Example:**

| Element  | Pizza factory example              |
| -------- | ---------------------------------- |
| Problem  | 25% of pizzas delivered late       |
| Goal     | Reduce late deliveries to below 5% |
| Scope    | Delivery process in Pune branch    |
| Timeline | 3 months                           |
| Benefit  | Higher customer satisfaction       |

> **Remember:** Project Charter = Project's birth certificate.

##### 2.2 ARMI

Defines the roles of people involved in project decisions.

| Role                | Meaning                     | Example               |
| ------------------- | --------------------------- | --------------------- |
| **A** – Approver    | Gives final approval        | Factory Manager       |
| **R** – Recommender | Recommends decisions        | Green Belt            |
| **M** – Member      | Participates in the project | Production Supervisor |
| **I** – Informed    | Kept updated                | HR Manager            |

> **Memory trick:** Approver decides, Recommender suggests, Member works, Informed knows.

##### 2.3 RACI

Defines responsibility for individual activities.

| Role                | Meaning               | Example                |
| ------------------- | --------------------- | ---------------------- |
| **R** – Responsible | Does the actual work  | Engineer collects data |
| **A** – Accountable | Owns the final result | Project Manager        |
| **C** – Consulted   | Gives inputs          | Quality Manager        |
| **I** – Informed    | Receives updates      | Factory Head           |

**ARMI vs RACI – Important exam distinction**

- **ARMI** = Who participates in project decisions?
- **RACI** = Who does what in each activity?

##### 2.4 Stakeholder Analysis

Identify people affected by the project and understand their influence and interest.

**Example:**

| Stakeholder     | Interest | Influence |
| --------------- | -------- | --------- |
| Factory Manager | High     | High      |
| Delivery Staff  | High     | Medium    |
| Customers       | High     | Medium    |
| Finance Team    | Medium   | High      |

A common technique is the **Power-Interest Matrix**:

- High power, high interest → Manage closely.
- High power, low interest → Keep satisfied.
- Low power, high interest → Keep informed.
- Low power, low interest → Monitor.

> **Remember:** Stakeholder Analysis = Who can help, who can block, and who needs updates?

##### 2.5 Elevator Speech

Explain your entire project in 30–60 seconds.

Imagine you're in an elevator with the CEO. You have only 30 seconds to explain why your project matters.

**Example:**

> "Our Pune pizza branch has 25% late deliveries, resulting in customer dissatisfaction and lost revenue. Our project aims to reduce late deliveries below 5% within three months by identifying and eliminating delivery process inefficiencies."

> **Remember:** Elevator Speech = Project story in 30 seconds.

#### Step 3: Complete high-level As-Is Process Map

##### 3.1 SIPOC

SIPOC gives a high-level overview of the process, from supplier to customer.

It stands for:

- **S** – Suppliers
- **I** – Inputs
- **P** – Process
- **O** – Outputs
- **C** – Customers

**Pizza factory SIPOC**

| Letter | Meaning   | Pizza factory example      |
| ------ | --------- | -------------------------- |
| **S**  | Suppliers | Farmers, vendors           |
| **I**  | Inputs    | Flour, cheese, ingredients |
| **P**  | Process   | Prepare, bake, pack        |
| **O**  | Outputs   | Ready pizza                |
| **C**  | Customers | Pizza buyers               |

High-level view of the entire process.

> **Remember:** SIPOC = Where things come from, what goes in, what happens, what comes out and who receives it.

### Define Phase – Final revision cheat sheet

| Step | Topic           | One-line memory                       |
| ---- | --------------- | ------------------------------------- |
| 1.1  | VOC             | Listen to customers                   |
| 1.2  | Affinity        | Group similar complaints              |
| 1.3  | Requirements    | Convert words into numbers            |
| 1.4  | Kano            | Basic, Performance, Excitement        |
| 1.5  | CTQ             | Convert needs into measurable quality |
| 2.1  | Charter         | Define the project                    |
| 2.2  | ARMI            | Define decision-making roles          |
| 2.3  | RACI            | Define activity responsibilities      |
| 2.4  | Stakeholder     | Identify influential people           |
| 2.5  | Elevator Speech | Explain project briefly               |
| 3.1  | SIPOC           | Map the big picture                   |

#### The funny memory story

Imagine the CEO asks you to fix his pizza factory.

- **VOC:** Customers are shouting, "Your pizza is terrible!"
- **Affinity:** You group their shouting into delivery, quality and accuracy.
- **Requirements:** You convert hot pizza into 60 °C.
- **Kano:** You discover free dessert makes customers happy.
- **CTQ:** You define measurable pizza-quality requirements.
- **Charter:** You officially announce the project.
- **ARMI:** Decide who approves, recommends, participates and gets informed.
- **RACI:** Assign who actually does the work.
- **Stakeholder Analysis:** Identify who can support or block you.
- **Elevator Speech:** Explain everything before the CEO exits the elevator.
- **SIPOC:** Map the entire pizza journey.

**The ultimate Define mantra:**

> Customer → Requirements → Project → People → Process.

And now your entire DMAIC sequence is complete: Define (1–3), Measure (4–6), Analyze (7–9), Improve (10–12), Control (13–15).

### Key Differences between ARMI and RACI

- **Primary focus:** RACI centers on tasks and activities; ARMI centers on stakeholders and their support/involvement across phases.
- **Role shifts:** RACI assignments usually stay fairly steady per task, while ARMI roles often shift as a project moves from phase to phase (such as a Resource becoming a Member).
- **Origin:** RACI is widely used across general project management, while ARMI is closely tied to Lean Six Sigma and DMAIC workflows.
---

## 3. MEASURE – Steps 4, 5 and 6

**Story:** You discover that your factory delivers 100 defective products every day. Before blaming anyone, you need evidence.

What to measure, collect data and determine baseline performance.

### Step 4: Identify what to measure

| Concept     | Simple meaning and example                                                                    |
| ----------- | --------------------------------------------------------------------------------------------- |
| Process Map | Shows every process step. Example: Order → Production → Inspection → Dispatch                 |
| COPQ        | Cost of Poor Quality. Example: ₹50,000 spent on rework and scrap                              |
| 8 Wastes    | Activities that don't add customer value                                                      |
| VSM         | Value Stream Map: Visualizes material and information flow, including delays                  |
| Takt Time   | Production pace required to meet customer demand                                              |

#### 8 Wastes – DOWNTIME

| Waste                       | Example                             |
| --------------------------- | ----------------------------------- |
| **D** – Defects             | Defective products                  |
| **O** – Overproduction      | Making more than needed             |
| **W** – Waiting             | Machine waiting for material        |
| **N** – Non-utilized talent | Not using employee skills           |
| **T** – Transportation      | Unnecessary material movement       |
| **I** – Inventory           | Excess stock                        |
| **M** – Motion              | Worker walking unnecessarily        |
| **E** – Extra Processing    | Unnecessary inspection or polishing |

**Takt Time formula:**

$$
\text{Takt Time} = \frac{\text{Available production time}}{\text{Customer demand}}
$$

**Example:** 480 minutes available / 240 units demand = 2 minutes per unit.

### Step 5: Plan and collect data

| Concept                | Simple explanation                                                                           |
| ---------------------- | -------------------------------------------------------------------------------------------- |
| XY Matrix              | Prioritizes input variables (X) based on their impact on output (Y)                          |
| Data Collection Plan   | What data, from where, who collects it and when                                              |
| Operational Definition | Exact definition of what is being measured                                                   |
| Sampling               | Measure a representative subset instead of everything                                        |
| MSA                    | Measurement System Analysis: Checks whether measurement equipment and methods are reliable   |

**Examples:**

- **XY Matrix:** Does machine temperature, operator skill or material quality affect defects?
- **Operational Definition:** Define a defect as a scratch longer than 2 mm.
- **Sampling:** Inspect 50 products from a batch of 1,000.
- **MSA:** Two inspectors measure the same product. Do they get similar results?

> **Important:** Garbage in = Garbage out. Bad measurement gives bad decisions.

### Step 6: Determine baseline performance

| Concept                         | Simple explanation                                |
| ------------------------------- | ------------------------------------------------- |
| Run Chart                       | Data plotted over time                            |
| Normality Test                  | Checks whether data follows a normal distribution |
| Yield                           | Percentage of acceptable output                   |
| Process Capability – Discrete   | Checks capability for count/category data         |
| Process Capability – Continuous | Checks capability for measurable data             |

**Examples:**

- **Run Chart:** Daily defect count over 30 days.
- **Normality Test:** Are product weights normally distributed?
- **Yield:** 950 good products out of 1,000 = 95%.
- **Discrete:** Number of defective products.
- **Continuous:** Product diameter, weight or temperature.

> **Memory trick:** Step 4 = What to measure; Step 5 = How to measure; Step 6 = How are we performing?

---

## 4. ANALYZE – Steps 7, 8 and 9

**Story:** You discover that 70% of defects come from one production machine. Now you need to prove why.

### Step 7: Identify performance gaps

| Concept           | Meaning                                   | Example                                                    |
| ----------------- | ----------------------------------------- | ---------------------------------------------------------- |
| Brainstorming     | Generate possible causes                  | Ask operators why defects occur                            |
| Fishbone Analysis | Organize possible causes into categories  | Man, Machine, Method, Material, Measurement, Mother Nature |
| 5 Why Analysis    | Repeatedly ask WHY to find the root cause | Why defective? Wrong temperature. Why? Faulty sensor.      |

> Fishbone is also called the Ishikawa or Cause-and-Effect diagram.

### Step 8: Ascertain critical root causes

| Concept               | Meaning                                        | Example                                       |
| --------------------- | ---------------------------------------------- | --------------------------------------------- |
| Pareto Chart          | Identifies the biggest contributors            | 80% defects from 20% causes                   |
| Box Plot              | Shows median, spread and outliers              | Compare machine A vs B                        |
| Scatter Plot          | Shows relationship between two variables       | Temperature vs defects                        |
| Multi-voting          | Group votes to shortlist causes                | 10 people vote for top 3 causes               |
| Control Impact Matrix | Prioritizes causes based on control and impact | High-impact, controllable cause gets priority |

**Remember:**

- **Fishbone** = List possible causes.
- **Pareto** = Find the biggest contributors.
- **Box Plot** = Compare distributions.
- **Scatter** = Check relationships.
- **Multi-voting** = Ask the team.
- **Control Impact** = Decide what is worth tackling.

### Step 9: Validate root causes – Statistical tests

This is probably the most intimidating section, but there's a simple way to understand it.

Every statistical test is basically asking a question:

- Is the average different?
- Is the variation different?
- Are proportions different?
- Are two variables related?

#### A. Tests comparing averages

| Test          | When to use                                | Example                                        |
| ------------- | ------------------------------------------ | ---------------------------------------------- |
| 1-Sample t    | Compare one sample mean against a target   | Is average weight different from 500 g?        |
| 2-Sample t    | Compare means of two independent groups    | Is machine A faster than B?                    |
| Paired t      | Compare the same subjects before and after | Employee productivity before vs after training |
| One-Way ANOVA | Compare means of 3 or more groups          | Compare output of machines A, B and C          |

**Trick:**

- **1** = One group vs target.
- **2** = Two independent groups.
- **Paired** = Same group twice.
- **ANOVA** = Three or more group means.

#### B. Tests comparing variation (variance)

| Test                    | When to use                                       | Example                            |
| ----------------------- | ------------------------------------------------- | ---------------------------------- |
| 1-Variance              | Check one population's variance against a target  | Is weight variation within limits? |
| 2-Variance              | Compare variance of two populations               | Does machine A vary more than B?   |
| Test of Equal Variances | Check whether multiple groups have equal variance | Are three machines equally consistent? |

> **Remember:** Variance means spread or inconsistency.

#### C. Non-parametric tests

Used when assumptions of traditional parametric tests, particularly normality, aren't suitable.

| Test          | When to use                                  | Example                                                |
| ------------- | -------------------------------------------- | ------------------------------------------------------ |
| 1-Sample Sign | Compare a population median against a target | Is delivery time's median different from 3 days?       |
| Mann-Whitney  | Compare two independent groups               | Compare customer satisfaction scores from two branches |
| Mood's Median | Compare medians of two or more groups        | Compare median waiting times across branches           |

#### D. Relationship tests

| Test        | When to use                                     | Example                                  |
| ----------- | ----------------------------------------------- | ---------------------------------------- |
| Correlation | Measures strength and direction of relationship | Does temperature increase with pressure? |
| Regression  | Predicts an outcome using input variables       | Predict defects based on temperature     |

**Difference:** Correlation tells you whether two things move together. Regression helps predict one using the other.

> **Remember:** Correlation does not automatically mean causation.

#### E. Tests for categorical data and proportions

| Test         | When to use                                     | Example                                   |
| ------------ | ----------------------------------------------- | ----------------------------------------- |
| Chi-Square   | Tests association between categorical variables | Is defect type related to machine type?   |
| 1-Proportion | Compare one proportion against a target         | Is defect rate different from 5%?         |
| 2-Proportion | Compare two proportions                         | Is machine A's defect rate different from B's? |

#### The ultimate statistical test memory trick

Think of the question first:

- **Average?** → t-tests / ANOVA
- **Variation?** → Variance tests
- **Median / non-normal data?** → Sign / Mann-Whitney / Mood's
- **Relationship?** → Correlation / Regression
- **Categories?** → Chi-Square
- **Percentage?** → Proportion tests

> **One important exam point:** A test's exact selection also depends on sample independence, distribution, data type and assumptions. Don't select a test based only on the number of groups.
---

## 5. IMPROVE – Steps 10, 11 and 12

**Story:** You've proved the faulty temperature sensor is the root cause. Now you need to fix it.

### Step 10: Generate, prioritize and select solutions

#### A. Solution Generation Techniques

| Technique               | Meaning                                                             | Example                                          |
| ----------------------- | ------------------------------------------------------------------- | ------------------------------------------------ |
| Brainstorming           | Generate ideas freely                                               | Ask everyone for solutions                       |
| Benchmarking            | Learn from the best                                                 | Copy a competitor's proven practice              |
| Brainwriting            | Write ideas individually                                            | Everyone writes 3 solutions                      |
| Assumption Busting      | Challenge existing beliefs                                          | Why do we need manual inspection?                |
| Analogy Technique       | Learn from another industry                                         | Use airline checklists in manufacturing          |
| Channeling Technique    | Direct ideas towards a defined problem or challenge                 | Focus creativity on reducing setup time          |
| Anti-Solution Technique | Think about how to make the problem worse, then reverse those ideas | How can we increase defects? Reverse the answers |
| Solution Selection      | Choose the best solution                                            | Select based on cost, impact and feasibility     |

#### B. Lean Improvement Tools

| Tool         | Meaning                                                          | Example                                                  |
| ------------ | ---------------------------------------------------------------- | -------------------------------------------------------- |
| 5S           | Workplace organization                                           | Sort, Set, Shine, Standardize, Sustain                   |
| Heijunka     | Production leveling                                              | Produce a balanced mix instead of huge batches           |
| Generic Pull | Produce based on downstream demand                               | Refill stock only when consumed                          |
| Jidoka       | Automation with human intelligence; stop when abnormality occurs | Machine stops automatically when a defect is detected    |
| JIT          | Just-in-Time                                                     | Receive materials when needed, not months early          |

> **5S memory:** Sort → Set in order → Shine → Standardize → Sustain.

### Step 11: Pilot solutions

| Concept                 | Meaning                           | Example                                                  |
| ----------------------- | --------------------------------- | -------------------------------------------------------- |
| Pilot Plan              | Test solution on a small scale    | Try new sensor on one machine                            |
| Poka-Yoke               | Mistake-proofing                  | Connector that fits only in the correct direction        |
| FMEA                    | Failure Mode and Effects Analysis | Identify what can go wrong before implementation         |
| Implementation Planning | Plan full rollout                 | People, timeline, resources and responsibilities         |

> **FMEA memory:** Find what can fail before it fails.

### Step 12: Validate impact

| Concept               | Meaning                                                 | Example                                          |
| --------------------- | ------------------------------------------------------- | ------------------------------------------------ |
| Cost-Benefit Analysis | Compare investment with benefits                        | Spend ₹1 lakh, save ₹5 lakh                      |
| MSA Re-analysis       | Check measurement reliability again                     | Verify new measuring instrument                  |
| Process Capability    | Check whether the improved process meets specifications | Defects reduced and process capability improved  |

> **Important:** Don't declare victory just because the pilot worked. Prove the improvement using data.

---

## 6. CONTROL – Steps 13, 14 and 15

**Story:** Your factory is now producing excellent products. But what if the old habits return after two months?

Your final job is to make the improvement permanent.

### Step 13: Institutionalize the solution

#### A. Process Control and Standards

| Concept      | Meaning                                            | Example                                                  |
| ------------ | -------------------------------------------------- | -------------------------------------------------------- |
| VMBs         | Visual Management Boards                           | Display daily production and defect metrics              |
| Team Huddles | Short team meetings                                | Discuss yesterday's issues and today's targets           |
| Control Plan | Documents how process parameters will be monitored | Check temperature every hour                             |
| SOPs         | Standard Operating Procedures                      | Written instructions for machine operation               |
| Go Gemba     | Go to the actual workplace                         | Visit the production floor and observe the process       |

#### B. Control Charts

Control charts monitor whether a process remains statistically stable over time.

| Chart     | Used for                                                | Example                                                  |
| --------- | ------------------------------------------------------- | -------------------------------------------------------- |
| IMR Chart | Individual continuous observations                      | One measurement per shift                                |
| X-R Chart | Subgroup averages and ranges                            | 5 products measured every hour                           |
| X-S Chart | Subgroup averages and standard deviations               | Larger subgroups of product measurements                 |
| np Chart  | Number of defective units; constant sample size         | Defective products out of 100                            |
| p Chart   | Proportion defective; variable sample size allowed      | Defect percentage in daily batches                       |
| c Chart   | Number of defects; constant opportunity/inspection unit | Scratches per fixed-size sheet                           |
| u Chart   | Defects per unit; varying sample size/opportunity       | Scratches per sheet when sheet sizes vary                |

**Super-important memory trick:**

- **IMR** = Individual Measurements.
- **X-R** = Average + Range.
- **X-S** = Average + Standard Deviation.
- **np** = Number of defective Products (constant sample size).
- **p** = Proportion defective.
- **c** = Count of defects.
- **u** = Defects per Unit.

> Also remember: A defective product and a defect are not the same thing. One product can have multiple defects.

### Step 14: Replicate and share best practices

**Best Practice Transfer**

If Machine A has improved its process, replicate the successful method across Machines B, C and D.

**Example:** One factory reduces changeover time by 30%. Share the method with other factories.

### Step 15: Celebrate and recognize success

| Concept                    | Meaning                                                     |
| -------------------------- | ----------------------------------------------------------- |
| Post-Implementation Review | Review results, savings, sustainability and lessons learned |
| Celebrate                  | Recognize the team and reward achievements                  |

**Example:** Defects reduced by 50%, savings achieved, customer complaints reduced. Celebrate the team!

---

## 7. The funny story – Your entire Six Sigma project

Imagine you own a pizza factory.

**The problem:** Customers complain that pizzas arrive cold, late and with missing toppings.

Let's follow your Green Belt journey.

| DMAIC   | Your funny factory story                                                               |
| ------- | -------------------------------------------------------------------------------------- |
| Define  | Customers are angry. You create a charter and map the pizza process.                   |
| Measure | You measure delivery time, temperature, missing toppings and wastage.                  |
| Analyze | You discover the main culprit: the topping machine and delivery delays.                |
| Improve | You fix the machine, reorganize the kitchen using 5S and pilot a new delivery process. |
| Control | You create SOPs, dashboards, control charts and daily huddles.                         |

**But wait!**

- **VOC** tells you customers want hot pizza.
- **Kano** tells you extra cheese might delight them.
- **CTQ** converts hot pizza into a measurable temperature requirement.
- **SIPOC** maps suppliers, inputs, process, outputs and customers.
- **COPQ** calculates money wasted on returned pizzas.
- **Pareto** shows missing toppings cause most complaints.
- **Fishbone** identifies possible causes.
- **5 Why** identifies the faulty topping dispenser.
- **1-Sample t** checks whether average delivery time meets the target.
- **2-Sample t** compares two delivery teams.
- **ANOVA** compares three kitchens.
- **FMEA** predicts what could go wrong with the new dispenser.
- **Poka-Yoke** makes it impossible to forget toppings.
- **Control Charts** monitor whether pizza quality stays consistent.
- **Best Practice Transfer** spreads the solution to all branches.
- **Celebration:** Free pizza for everyone!

> **The moral:** Six Sigma is basically making sure customers stop calling your pizza a frisbee.

---

## 8. Final memory tricks – Exam revision cheat sheet

### Remember the 15 steps

**DEFINE – 3 steps**

1. Understand customer and business requirements.
2. Complete project charter.
3. Complete high-level As-Is process map.

**MEASURE – 3 steps**

1. Identify what to measure.
2. Plan and collect data.
3. Determine baseline performance.

**ANALYZE – 3 steps**

1. Identify performance gaps.
2. Ascertain critical root causes.
3. Validate root causes.

**IMPROVE – 3 steps**

1. Generate and select solutions.
2. Pilot solutions.
3. Validate impact.

**CONTROL – 3 steps**

1. Institutionalize the solution.
2. Replicate and share best practices.
3. Celebrate and recognize success.

> **DMAIC step pattern:** 3–3–3–3–3. Five phases, three steps each!

### Remember confusing abbreviations

| Term  | Memory trick                                   |
| ----- | ---------------------------------------------- |
| VOC   | Voice Of Customer                              |
| CTQ   | Critical To Quality                            |
| SIPOC | Suppliers, Inputs, Process, Outputs, Customers |
| ARMI  | Approver, Recommender, Member, Informed        |
| RACI  | Responsible, Accountable, Consulted, Informed  |
| COPQ  | Cost Of Poor Quality                           |
| MSA   | Measurement System Analysis                    |
| FMEA  | Failure Modes and Effects Analysis             |
| VSM   | Value Stream Map                               |
| SOP   | Standard Operating Procedure                   |
| PDCA  | Plan, Do, Check, Act                           |

**ARMI vs RACI:**

- **ARMI** defines project decision-making and involvement roles.
- **RACI** clarifies responsibility for specific activities.

### Five golden exam shortcuts

1. **VOC → CTQ:** Customer voice gets translated into measurable requirements.
2. **SIPOC → Process Map → VSM:** Understand the process at increasingly detailed levels.
3. **Fishbone → Pareto → Statistical Tests:** Find possible causes, prioritize them, then prove them.
4. **Brainstorm → Pilot → Validate:** Generate solutions, test them, prove results.
5. **Control Plan → SOP → Control Chart:** Make improvements sustainable.

### Quick self-test

**Green Belt mini quiz** (0/6 answered)

1. Which tool identifies the biggest contributors to defects?
   - Fishbone
   - Pareto Chart
   - Scatter Plot
2. Which test compares the means of three machines?
   - 1-Sample t
   - Paired t
   - One-Way ANOVA
3. Which tool prevents mistakes from happening?
   - Poka-Yoke
   - Heijunka
   - VSM
4. Which chart is used for proportion defective?
   - np Chart
   - p Chart
   - c Chart
5. What is the main purpose of Control phase?
   - Find root causes
   - Generate ideas
   - Sustain improvements
6. Which tool compares the same group before and after?
   - 2-Sample t
   - Paired t
   - 1-Proportion

**Check my answers**

---

**My final advice:** Don't memorize all 15 steps as isolated definitions. Remember the pizza factory story:

> Customer complaint → Collect evidence → Find culprit → Fix the problem → Prevent its return → Celebrate.

That's Six Sigma DMAIC in one sentence.