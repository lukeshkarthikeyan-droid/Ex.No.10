# Ex.No.10

## Date:10/12/2026
## Reg. No.212225060143


# Aim

To develop, refine, assess, and document a unified Prompt Engineering solution in the **Agriculture Engineering** field (**AgroPulse AI — Intelligent Agriculture Advisor & Precision Agritech Business Case Study**) using seven organized prompt patterns: Query Decomposition, Decision Making, Answer Engineering, Fact Check List, Tail Generation, Menu Actions, and Semantic Filtering. The experiment demonstrates how step-by-step prompt improvement enhances technical accuracy, business feasibility, and practical reliability.

---

# Procedure

**1. Domain Selection and Problem Definition:**

Choose **Agriculture Engineering** as the application domain and identify a common problem that connects real-time agricultural field assistance (**Smart Agriculture Advisor**) with commercial feasibility (**Business Success Case Study**).

**2. Selection and Mapping of Prompt Patterns:**

Develop the prompt workflow using the following seven prompt engineering techniques:

- **Query Decomposition:** Divide the main problem into agricultural operations (soil nutrients, irrigation, and weather-based actions) and business evaluation factors (ROI, unit economics, and business expansion).
- **Decision Making:** Instruct the model to evaluate different agricultural and technical solutions and choose the most suitable option based on available budget and weather conditions.
- **Answer Engineering:** Require properly organized Markdown tables, separate sections, and understandable explanations for each decision.
- **Fact Check List:** Make the model list all measurable agricultural conditions and financial values used in its recommendations.
- **Tail Generation:** Expand the immediate solution into a 14-day post-rain management plan and a long-term seasonal development strategy.
- **Menu Actions:** Include interactive commands that farmers, agricultural experts, and business stakeholders can use for further assistance.
- **Semantic Filtering:** Ensure that the responses use simple, practical language and standard field-related units such as `kg/acre`, `liters/plant`, `₹/acre`, and `% ROI`.

**3. Progressive Prompt Development (V1 → V2 → V3):**

- **Initial Version (V1):** Use a basic zero-shot prompt to generate the initial response and evaluate its quality.
- **Improved Version (V2):** Introduce role-based instructions, Query Decomposition, and Answer Engineering with structured tables.
- **Final Version (V3):** Combine real-time sensor and weather information with Decision Making, Semantic Filtering, Tail Generation, Fact Check List, and Menu Actions.

**4. Output Assessment and Ethical Evaluation:**

Compare V1, V2, and V3 using four measurable evaluation criteria. Identify possible risks, including incorrect chemical dosage recommendations and geographical bias, and establish suitable preventive measures.

**5. Documentation and Presentation Preparation:**

Prepare the interactive demonstration record, presentation outline, final experimental result, and conclusion.

---

# Unified Capstone Solution: AgroPulse AI — Smart Agriculture Advisor

### 1. Problem Statement

Small and medium-sized horticulture farmers in semi-arid regions experience approximately 20–35% crop yield reduction and major financial losses because of unpredictable rainfall, improper fertilizer usage, and delayed responses to fungal diseases and pests. At the same time, existing precision agriculture solutions are often too expensive (above ₹1.2 lakh/acre), while general-purpose AI chatbots provide broad recommendations without considering local agricultural conditions.

**Combined Engineering and Business Objective:**

Develop a structured, multi-pattern prompt-based system called **AgroPulse AI** that performs two major functions:

1. Uses real-time agricultural sensor information and weather forecasts to generate practical crop management recommendations within a fixed budget and changing weather conditions.
2. Analyzes the financial and business feasibility of the solution by evaluating its scalability, small-farmer adoption, and expected return on investment (ROI).

---

### 2. Prompt Collection and Progressive Development (Initial Draft → Final Version)

#### Version 1: Basic Prompt (Initial Draft)

**Prompt Input:**

```
Act as an agriculture consultant and business analyst. Provide a tomato cultivation plan for Tamil Nadu and describe how a smart agriculture startup can become successful using this approach.
```

**AI Output (Initial Version):**

> Tomato cultivation in Tamil Nadu requires fertile, well-drained loamy soil and sufficient sunlight. The land should be prepared through ploughing and the addition of organic manure. Seedlings should be planted with a spacing of 45 cm and watered regularly, particularly during flowering and fruit development. Farmers should monitor pests such as fruit borers and diseases like leaf curl virus and apply suitable pesticides when necessary. Tomatoes can be harvested once they become red.
>
> A smart agriculture startup can achieve success by providing soil monitoring sensors and mobile applications that help farmers conserve water, minimize fertilizer usage, and improve crop production. These benefits can attract more customers and support business growth.

**Analysis of V1:**

- **Advantages:** Provides a short introduction to tomato cultivation and the basic benefits of an agricultural technology startup.
- **Limitations:** The response is too general, does not include NPK nutrient measurements, ignores weather and budget limitations, and provides no specific financial calculations or decision-making process.

---

#### Version 2: Intermediate Prompt (Improved Content — Query Decomposition & Answer Engineering)

**Prompt Input:**

```
Act as an Agricultural Systems Engineer and Agritech Business Strategist. Break down the AgroPulse AI solution for hybrid tomatoes (Arka Rakshak) cultivated in semi-arid Tamil Nadu (Soil pH: 6.8, total seasonal budget: ₹40,000/acre) into three clearly organized sections:

1. Growth-stage-based NPK Nutrient and Drip Irrigation Plan
2. Integrated Pest Management (IPM) Strategy
3. Agritech Startup Business Performance and Unit Economics

Apply Answer Engineering to present Sections 1 and 3 using properly formatted Markdown tables with specific numerical values.
```

**AI Output (Improved Version):**

> ### 1. Growth-stage-based NPK Nutrient and Drip Irrigation Plan (Soil pH: 6.8 — Optimal)
>
> | Growth Stage | Days After Transplanting (DAT) | N : P : K (kg/acre) | Drip Water (Liters/plant/day) |
> | ------------ | ------------------------------ | ------------------- | ----------------------------- |
> | Vegetative   | 1–20 DAT                       | 25 : 30 : 15        | 0.8 – 1.0 L (Once daily)      |
> | Flowering    | 21–45 DAT                      | 35 : 15 : 25        | 1.5 – 2.0 L (Twice daily)     |
> | Fruiting     | 46–80 DAT                      | 20 : 10 : 40        | 2.0 – 2.5 L (Twice daily)     |
>
> ### 2. Integrated Pest Management (IPM) Strategy
>
> - **Mechanical:** Install 12 yellow sticky traps per acre to monitor whitefly (*Bemisia tabaci*) activity.
> - **Botanical:** Apply Neem Oil (1500 ppm) at 3 ml/liter during the vegetative stage.
> - **Biological:** Use *Bacillus thuringiensis* (Bt) at 2 g/liter to manage fruit borers before considering chemical sprays.
>
> ### 3. Agritech Business Performance and Unit Economics (AgroPulse Pilot — 14,500 Farms)
>
> | Metric           | Traditional Farming Baseline | With AgroPulse AI System   | Overall Business & Farm Impact |
> | ---------------- | ---------------------------- | -------------------------- | ------------------------------ |
> | **Water Usage**  | 4.8 Million L/acre/cycle     | 2.7 Million L/acre/cycle   | **-43.7% Water Saved**         |
> | **System CapEx** | ₹1,20,000/acre (Imported)    | ₹24,500/acre (LoRaWAN Kit) | **-79.5% Cost Reduction**      |
> | **Tomato Yield** | 18.0 Tons/acre               | 23.4 Tons/acre             | **+30.0% Yield Increase**      |

**Analysis of V2:**

- **Advantages:** Presents agricultural recommendations in a well-organized tabular format and connects technical information with measurable startup performance indicators.
- **Limitations:** The solution follows a fixed plan and cannot automatically adjust to sudden rainfall. It also lacks automatic threshold verification and an interactive follow-up system.

---

#### Version 3: Production Prompt (Final Version — Complete 7-Pattern Architecture)

**Prompt Input:**

```
[SEMANTIC FILTER AND ROLE]

You are AgroPulse AI, an experienced Agricultural Systems Engineer and Agritech Product Lead. Provide clear and practical recommendations suitable for agricultural field operations and business applications. Avoid complicated academic terminology and express all values using specific measurements such as kg/acre, liters/plant, g/liter, ₹/acre, and % ROI.

[FIELD DATA AND BUSINESS LIMITATIONS]

- Crop & Stage: Hybrid Tomato (Arka Rakshak) at 48 DAT (Early Fruiting Stage), Semi-arid Tamil Nadu.
- Live Sensor & Weather Data: Volumetric Soil Moisture = 28%, Soil pH = 6.8, Ambient Temperature = 34°C, Forecast = Heavy rainfall (60mm) expected within 48 hours.
- Available Budget: Maximum remaining seasonal budget = ₹15,000/acre.
- Business Deployment: Commercial SaaS + LoRaWAN sensor package (₹24,500 CapEx, ₹499/month advisory subscription) deployed across 14,500 smallholder farms.

[EXECUTION INSTRUCTIONS]

1. DECISION MAKING: Examine the following three possible agricultural and system-level actions:

   - Option A: Activate automatic drip fertigation (20 kg N + 40 kg K/acre) today.
   - Option B: Send an SMS notification instructing farmers to create drainage furrows and apply a 0.5% Calcium Chloride foliar spray.
   - Option C: Initiate a full-field preventive soil fungicide treatment today.

   Choose ONE most suitable solution considering the expected 60mm rainfall and the ₹15,000/acre budget limit. Clearly explain why the remaining two options are unsuitable.

2. TAIL GENERATION: Develop a 14-day agricultural management plan for the period following rainfall. Also explain how automated crop-loss prevention contributes to customer retention and business ROI.

3. FACT CHECK LIST: Include a bullet-point list of all agricultural thresholds, technical measurements, and financial values considered in the recommendation.

4. MENU ACTIONS: Finish the response with three numbered interactive commands that users can enter to request additional information.
```

**AI Output (Final Improved Version):**

> ### 1. Immediate Agricultural and System Decision: Option B (Drainage Preparation + 0.5% Calcium Chloride Foliar Spray)
>
> - **Selected Action:** Send an automated SMS/app notification in the local language, advising farmers to clear drainage channels between crop rows immediately and apply a Calcium Chloride foliar spray (5 g/liter; approximately 200 L spray volume/acre). This helps strengthen fruit cell walls and reduce rain-related fruit cracking. Estimated expense: **₹1,150/acre**.
> - **Reason for Rejecting Option A:** Applying fertilizers through soil fertigation immediately before 60mm rainfall may result in more than 70% nitrate and potassium leaching below the root zone. This can waste approximately **₹3,400/acre** in fertilizer expenses and negatively affect groundwater quality.
> - **Reason for Rejecting Option C:** Applying a soil fungicide treatment before heavy rainfall can increase root-zone saturation, raising the possibility of waterlogging and *Phytophthora* root rot after rainfall.
>
> ### 2. Fourteen-Day Post-Rain Management Plan and Business Benefits (Tail Generation)
>
> - **Days 1–3 (Drainage Management and Sensor Monitoring):** Automatically keep drip irrigation valves closed until LoRaWAN soil sensors indicate volumetric moisture levels below **35%**. Check the lower leaves for water-soaked spots and symptoms.
> - **Days 4–7 (Humidity-Based Blight Prevention):** When relative humidity remains above **80%** for 48 continuous hours, apply Copper Oxychloride (2.5 g/liter; **₹1,450/acre**) to control Early and Late Blight.
> - **Days 8–14 (Nutrient Restoration):** Restart split Potassium Nitrate fertigation (15 kg/acre; **₹2,100/acre**) after soil moisture becomes stable between 30% and 35%. Total expenditure = **₹4,700/acre**, leaving ₹10,300 from the ₹15,000 budget.
> - **Business Success Connection:** Avoiding approximately ₹3,400/acre in fertilizer loss during a single rainfall event and maintaining the expected yield of 23.4 Tons/acre (+30% compared with the traditional baseline) can help farmers recover the ₹24,500 hardware investment within **1.4 crop cycles (approximately 7 months)**. This supports a projected **94% annual SaaS renewal rate** among 14,500 active farms.
>
> ### 3. Agricultural and Business Fact Verification List
>
> - **Ideal Tomato Soil Moisture:** 30%–40% volumetric water content. The current reading of 28% indicates that pre-rain irrigation is unnecessary before the expected 60mm rainfall.
> - **Nutrient Leaching Limit:** Rainfall above 25mm within 24 hours can cause significant nitrate leaching in sandy-loam soil.
> - **Fungal Disease Conditions:** Temperatures between 24°C and 30°C combined with relative humidity above 80% for more than 48 hours can promote fungal spore germination.
> - **Calcium Foliar Application Limit:** A 0.5% CaCl2 solution (5 g/L) is considered the recommended concentration for reducing fruit cracking without causing leaf-tip damage.
> - **Business Performance Reference:** 43.7% reduction in water consumption (4.8M L → 2.7M L/acre) and a 7-month hardware investment recovery period.
>
> ### 4. Menu Actions (Enter a Command Number to Continue)
>
> 1. `BUDGET_LEDGER` — Display a detailed breakdown of the remaining ₹15,000/acre seasonal budget.
> 2. `DISEASE_TRIAGE` — Perform a symptom-based assessment of leaf spots appearing after rainfall.
> 3. `UNIT_ECONOMICS` — Prepare a three-year revenue forecast for the SaaS and hardware business across 14,500 farms.

---

### 3. Live Demonstration and Execution Record (Interactive Menu Action)

**User Input:** `1`

**AI Output:**

> ### Detailed Remaining Seasonal Budget Report (Budget Limit: ₹15,000/acre)
>
> | Stage / Activity                      | Materials / Details                                                | Estimated Cost (₹/acre) | Available Balance (₹/acre) |
> | ------------------------------------- | ------------------------------------------------------------------ | ----------------------- | -------------------------- |
> | **Pre-Rain Preparation (Day 0)**      | Drainage labor + 1 kg CaCl2 foliar spray                           | ₹1,150                  | ₹13,850                    |
> | **Post-Rain Disease Control (Day 5)** | 500 g Copper Oxychloride + spraying labor                          | ₹1,450                  | ₹12,400                    |
> | **Nutrient Restoration (Day 10)**     | 15 kg Potassium Nitrate (13:0:45) fertigation                      | ₹2,100                  | ₹10,300                    |
> | **Emergency Reserve Fund**            | Reserved for late-stage fruit borer Bt spray and harvesting crates | ₹10,300                 | ₹0                         |

---

### 4. AI Output Evaluation and Comparison

| Evaluation Category                    | V1 (Basic Zero-Shot)                                          | V2 (Decomposition + Tables)                                              | V3 (Complete 7-Pattern System)                                                                 |
| -------------------------------------- | ------------------------------------------------------------- | ------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------- |
| **Coherence and Organization**         | 2/5 — One paragraph without proper formatting.                | 4/5 — Organized tables and separate sections.                            | 5/5 — Clear sequence: decision → contingency + ROI → verification → menu actions.              |
| **Technical and Business Accuracy**    | 2/5 — General recommendations without numerical details.      | 4/5 — Structured NPK, DAT, and CapEx information.                        | 5/5 — Weather-based calculations, specific `g/L` measurements, and payback calculations.       |
| **Following Given Constraints**        | 1/5 — Does not consider weather, budget, or deployment scale. | 4/5 — Considers fixed soil pH and ₹40k budget.                           | 5/5 — Adapts to the 60mm rainfall forecast, ₹15k budget limit, and 14,500-farm business model. |
| **Language and Practical Application** | 2/5 — Provides only general information.                      | 4/5 — Useful reference material but lacks immediate action instructions. | 5/5 — Uses simple, practical language suitable for field operations and business decisions.    |
| **Overall Evaluation Score**           | **1.75 / 5.0 (35%)**                                          | **4.00 / 5.0 (80%)**                                                     | **5.00 / 5.0 (100%)**                                                                          |

---

### 5. Ethical Issues and Risk Prevention

**1. Risk of Incorrect Chemical Dosage Recommendations:**

Incorrect AI-generated concentrations of foliar salts or fungicides may damage crops or result in unsafe chemical residues.

- **Preventive Measure:** Use the Fact Check List pattern to ensure that chemical concentration limits are verified (for example, the 0.5% CaCl2 limit). Give preference to mechanical and biological Integrated Pest Management methods before recommending synthetic chemical sprays.

**2. Regional and Economic Bias:**

Large Language Models may generate recommendations based on Western mechanized agricultural methods that may not suit Indian farming conditions.

- **Preventive Measure:** Provide specific regional information, including Indian semi-arid climatic conditions, locally cultivated varieties such as *Arka Rakshak*, and small-farmer budget limitations using `₹/acre`.

**3. Human Supervision and Responsibility:**

Automated notifications should support agricultural decision-making rather than completely replace expert supervision. Recommendations must be checked periodically against local Krishi Vigyan Kendra (KVK) agricultural extension guidelines.

---

### 6. Final Presentation and Demonstration Plan

| Slide No.   | Presentation Title                                    | Main Content                                                                                                                                     |
| ----------- | ----------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Slide 1** | **Introduction and Domain Overview**                  | *AgroPulse AI: Smart Agriculture Advisor & Agritech Case Study* (Agriculture Engineering).                                                       |
| **Slide 2** | **Combined Problem Definition**                       | Addressing 20–35% weather-related crop losses and expensive CapEx requirements through prompt-based AI solutions.                                |
| **Slide 3** | **Seven-Pattern Prompt Architecture**                 | Explanation of Query Decomposition, Decision Making, Answer Engineering, Semantic Filtering, Tail Generation, Fact Check List, and Menu Actions. |
| **Slide 4** | **Progressive Prompt Development (V1 → V3)**          | Comparison demonstrating how V3 avoids ₹3,400/acre fertilizer loss and provides a 7-month hardware investment recovery period.                   |
| **Slide 5** | **Performance Evaluation and Ethical Considerations** | Improvement in evaluation scores (35% → 100%) and safety measures for chemical dosage recommendations.                                           |
| **Slide 6** | **Conclusion and Future Development**                 | Future integration of real-time LoRaWAN sensors and weather APIs across regional horticulture farming areas.                                     |

---

# Result

The domain-specific Prompt Engineering system (**AgroPulse AI — Smart Agriculture Advisor & Precision Agritech Case Study**) was successfully developed, improved through three versions (`V1` → `V2` → `V3`), evaluated, and demonstrated using a unified problem statement.

- **Improvement in Output Quality:** The overall evaluation score increased from **35% (1.75/5.0)** in `V1` to **80% (4.00/5.0)** in `V2`, finally achieving **100% (5.00/5.0)** in `V3`.
- **Agricultural and Business Performance:** Based on a simulated 48-hour forecast of **60mm rainfall** and a budget restriction of **₹15,000/acre**, the final prompt rejected early fertigation, avoiding approximately **₹3,400/acre** in potential nutrient leaching losses. It recommended a **₹1,150/acre** Calcium Chloride foliar application and generated a 14-day post-rain disease management plan with a total expenditure of **₹4,700/acre**. It also connected agricultural loss prevention with a **43.7% reduction in water usage**, **30% increase in crop yield**, and a **7-month hardware investment recovery period** across **14,500 farms**.

---

# Conclusion

This experiment shows that integrating seven structured **Prompt Engineering Patterns** into a single problem-solving framework enables an LLM to function as both a weather-responsive agricultural engineering advisor and a business analysis assistant.

The gradual development from `V1` to `V3` improved the quality of responses by reducing generic recommendations, applying specific financial and environmental limitations, checking important technical values through a **Fact Check List**, and generating interactive recommendations suitable for real-world agricultural and business applications.


