# Ex.No.3 – Scenario-Based Report Development Utilizing Diverse Prompting Techniques

**DATE:** `DD-MM-YYYY`
**REGISTER NUMBER:** `Your Register Number`

---

## Aim
To write prompts for the following prompt types and evaluate them using one evaluation method (a rubric-based scoring method):

1. Straightforward Prompts
2. Tabular Format Prompting
3. Preceding Question Prompting
4. Missing Word Prompting

---

## Explanation

**Use case (Unit 5):** *Sustainable Transportation – Electric Vehicles (EVs) and Climate Change*
Replace this with your own Unit 5 use case if your syllabus specifies a different one; the prompt types stay the same.

**Prompt types (Unit 2):**

| Prompt Type | Idea |
|---|---|
| Straightforward | A direct, short instruction or question |
| Tabular Format | The response is organised in rows and columns |
| Preceding Question | A "why/how" lead-in question guides the model to explain in depth |
| Missing Word | A sentence with a blank (`____`) for the model to complete |

**Evaluation method – Rubric scoring (1 to 5 per criterion):**

| Criterion | Meaning |
|---|---|
| Accuracy | Is the content factually correct? |
| Clarity | Is it easy to understand? |
| Format adherence | Does it follow the structure asked for? |
| Completeness | Does it cover everything the prompt asked? |

---

## Procedure

1. Select the use case (EVs and climate change).
2. Write one or more prompts for each prompt type.
3. Run each prompt in an LLM (ChatGPT / Claude / Gemini) in a fresh chat.
4. Record the response.
5. Score each response using the rubric above.
6. Compare the techniques and write the conclusion.

---

### 1. Straightforward Prompts

**Prompt 1**
```text
Define photosynthesis in one sentence.
```
**Output**
> Photosynthesis is the process by which plants, algae, and some bacteria use sunlight, water, and carbon dioxide to produce glucose and oxygen.

**Prompt 2**
```text
List three advantages of electric vehicles.
```
**Output**
1. **Zero tailpipe emissions:** EVs do not release exhaust gases, which helps improve urban air quality.
2. **Lower running costs:** Electricity is generally cheaper per kilometre than petrol or diesel, and EVs need less maintenance.
3. **Energy efficiency:** Electric motors convert a much higher share of energy into motion than combustion engines.

---

### 2. Tabular Format Prompting

**Prompt 1**
```text
Compare and contrast AC and DC current in a table.
```
**Output**

| Feature | AC (Alternating Current) | DC (Direct Current) |
|---|---|---|
| Direction of flow | Reverses periodically | Flows in one direction |
| Source | Generators, power grid | Batteries, solar cells |
| Waveform | Sinusoidal (usually) | Constant (straight line) |
| Frequency | 50 Hz or 60 Hz | 0 Hz |
| Long-distance transmission | Efficient (easy to step up/down with transformers) | Needs HVDC for efficiency |
| Typical uses | Homes, industries | Electronics, EV batteries |

**Prompt 2**
```text
Provide a table listing five programming languages, their paradigms, and one use case each.
```
**Output**

| Language | Paradigm | One Use Case |
|---|---|---|
| Python | Multi-paradigm (object-oriented, functional, procedural) | Data science and AI |
| Java | Object-oriented | Enterprise and Android apps |
| C | Procedural | Operating systems, embedded systems |
| JavaScript | Multi-paradigm (event-driven, functional) | Web development |
| Haskell | Functional | Academic research, formal verification |

---

### 3. Preceding Question Prompting

**Prompt 1**
```text
Why is climate change a global concern? Explain how greenhouse gases contribute to global warming.
```
**Output**
> Climate change is a global concern because it affects every region through rising temperatures, sea-level rise, extreme weather, food and water insecurity, and loss of biodiversity. Greenhouse gases such as carbon dioxide and methane trap heat in the atmosphere. Sunlight warms the Earth, and the Earth radiates heat back as infrared radiation. These gases absorb part of that heat and re-emit it towards the surface, so the planet warms more than it otherwise would. Burning fossil fuels, including petrol and diesel in transport, adds to these gases, which is why shifting to electric vehicles powered by clean energy matters.

**Prompt 2**
```text
How do vaccines work? Describe the process of immunization in simple terms.
```
**Output**
> A vaccine introduces a harmless piece or weakened form of a germ, called an antigen, to the body. The immune system recognises it as foreign and produces antibodies and memory cells. If the real germ enters later, the body remembers it and responds quickly, so the person either does not get sick or has a much milder illness. This protection built through vaccination is called immunization.

---

### 4. Missing Word Prompting

**Prompt 1**
```text
The capital of France is ____.
```
**Output:** **Paris**

**Prompt 2**
```text
In photosynthesis, plants absorb sunlight to produce ____.
```
**Output:** **glucose (food/energy) and oxygen**

**Use-case based blank (extra)**
```text
Electric vehicles reduce ____ emissions because they have no ____ pipe.
```
**Output:** Electric vehicles reduce **carbon dioxide (CO₂)** emissions because they have no **tailpipe/exhaust** pipe.

---

## Evaluation (Rubric Scoring, out of 5)

| Prompt Type | Accuracy | Clarity | Format Adherence | Completeness | Total (/20) |
|---|:---:|:---:|:---:|:---:|:---:|
| Straightforward | 5 | 5 | 4 | 4 | 18 |
| Tabular Format | 5 | 5 | 5 | 4 | 19 |
| Preceding Question | 5 | 4 | 4 | 5 | 18 |
| Missing Word | 5 | 4 | 5 | 3 | 17 |

> Scores are indicative. Re-score them based on the actual outputs you obtain from your LLM.

**Observations**
- Straightforward prompts are fast and clear but give the model freedom over format.
- Tabular prompts give the most organised, comparison-ready output.
- Preceding question prompts give deeper explanations and reasoning.
- Missing word prompts give precise, short answers, but depend on enough context in the sentence.

---

## Report Generated for the Use Case (Using the Prompt Types)

**Title: Electric Vehicles as a Solution to Climate Change**

- **Definition (Straightforward):** An electric vehicle runs on an electric motor powered by a rechargeable battery instead of a petrol or diesel engine.
- **Advantages (Straightforward):** Zero tailpipe emissions, lower running cost, high energy efficiency.
- **Comparison (Tabular):**

| Parameter | Petrol/Diesel Vehicle | Electric Vehicle |
|---|---|---|
| Fuel | Petrol / Diesel | Electricity |
| Tailpipe emissions | Yes | None |
| Running cost | Higher | Lower |
| Maintenance | More moving parts | Fewer moving parts |
| Refuelling | Minutes at a fuel station | Charging time is longer |

- **Why it matters (Preceding Question):** Transport burns fossil fuels and adds greenhouse gases such as CO₂, which trap heat and drive global warming. Moving to EVs, ideally charged with renewable electricity, cuts these emissions.
- **Key fact (Missing Word):** EVs reduce **CO₂** emissions because they have no **exhaust** pipe.

---

## Conclusion
Each prompt type suits a different need. Straightforward prompts work best for quick definitions and lists, tabular prompts for comparisons, preceding question prompts for explanations that need reasoning, and missing word prompts for short factual completion. Combining them produced a complete, well-structured report on the chosen use case.

## Result
The various types of prompts were executed successfully and the report was generated.

Thus the prompts were executed successfully.
