# DECISION MATRIX
## Which Assessment Domain Specification Do I Need?

---

## QUICK DECISION TREE

```
START: You need to create an exam item
│
├─ Does it involve HANDS-ON PRACTICE in simulator/lab?
│  ├─ YES → TECHNICAL DOMAIN ✓
│  └─ NO ↓
│
├─ Does the question have a SCENARIO with CONFLICTING PRIORITIES?
│  ├─ YES → SOFT_SKILLS DOMAIN ✓
│  └─ NO ↓
│
├─ Is there ONE CORRECT ANSWER based on KNOWLEDGE?
│  ├─ YES → ACADEMIC DOMAIN ✓
│  └─ NO → Reconsider question design
│
END
```

---

## DETAILED COMPARISON: WHICH DOMAIN?

### SCENARIO 1: Cisco Network Configuration
**Question:** "Configure OSPF to meet these requirements..."

**Analysis:**
- ✓ Hands-on configuration
- ✓ Lab environment available
- ✓ Success is objectively verifiable (commands work or don't)
- ✓ Multiple steps required

**DECISION:** → **TECHNICAL DOMAIN**

**Specification:** TECHNICAL_SPEC.json
- Item Type: `lab_simulation` or `vignette_multiple_choice_technical`
- Vignette: 200-400 words with diagram
- Success Criteria: Observable, measurable
- IRT Model: 3PL
- Target Discrimination: a > 0.60
- Review: SME (Cisco expert) only

---

### SCENARIO 2: Project Manager Conflict Resolution
**Question:** "Your sponsor demands 40% schedule cut. Budget limited. Team at risk. What do you do FIRST?"

**Analysis:**
- ✓ Multiple stakeholders with different interests
- ✓ Conflicting priorities (timeline, quality, cost, team morale)
- ✓ No single "correct" answer—best answer depends on judgment
- ✓ Context matters (org maturity, PM style, risk tolerance)
- ✓ Professional judgment required

**DECISION:** → **SOFT_SKILLS DOMAIN**

**Specification:** SOFT_SKILLS_SPEC.json
- Item Type: `situational_judgment_test` or `scenario_vignette`
- Scenario: 300-600 words with stakeholder context
- Response Options: 4-5 options with appropriateness levels (1-5)
- Scoring: Best answer or Likert scale
- IRT Model: Rasch or 2PL
- Target Discrimination: a > 0.40
- Review: SME (PM Expert) + Psychologist

---

### SCENARIO 3: Mitochondrial Function
**Question:** "What is the primary function of the mitochondria?"

**Analysis:**
- ✓ One correct answer (ATP production via oxidative phosphorylation)
- ✓ Knowledge-based (memorization + understanding)
- ✓ No ambiguity about correctness
- ✓ Distractors are wrong because of factual errors

**DECISION:** → **ACADEMIC DOMAIN**

**Specification:** ACADEMIC_SPEC.json
- Item Type: `multiple_choice` (simple)
- Stem: 20-50 words
- Options: 4 (to reduce guessing advantage)
- Distractors: Based on common misconceptions
- Cognitive Level: Understand (Bloom's level 2)
- IRT Model: 3PL
- Target Discrimination: a > 0.30
- Review: Peer review (biology professor)

---

### SCENARIO 4: Data Science Model Selection
**Question:** "Given a dataset with 500 samples and 20 features, which ML algorithm would you choose and why?"

**Analysis:**
- ✓ Application-level (not pure knowledge)
- ✓ Could be lab or essay
- ✓ Multiple valid approaches (logistic regression, SVM, random forest all defensible)
- **Ambiguity:** Is this a hands-on coding lab (TECHNICAL) or a judgment question (SOFT_SKILLS/ACADEMIC)?

**DECISION LOGIC:**
```
If format = "Build a model and show results" → TECHNICAL
  (Lab environment, objective verification)

If format = "Write essay explaining your choice" → ACADEMIC
  (Essay with rubric, knowledge + reasoning)

If format = "You have constraints (cost, accuracy, interpretability)"
  → SOFT_SKILLS (Judgment call with trade-offs)
```

**Recommendation:** Clarify the assessment format first, then assign domain.

---

## TECHNICAL DOMAIN CHECKLIST

✓ Use TECHNICAL domain if:
- [ ] Item involves **hands-on configuration/coding**
- [ ] Success is **objectively verifiable** (code runs, config works, app deploys)
- [ ] Lab/simulation environment is **available**
- [ ] Clear **success criteria** can be defined
- [ ] **Troubleshooting** or problem-solving skills are measured
- [ ] **Vignette** provides technical context (network diagram, code snippet, database schema)
- [ ] Target audience: IT professionals, software developers, network engineers
- [ ] Certification: Cisco, AWS, Microsoft, CompTIA, etc.

**If ANY are missing:** Likely not TECHNICAL, reconsider.

---

## SOFT_SKILLS DOMAIN CHECKLIST

✓ Use SOFT_SKILLS domain if:
- [ ] Item involves **judgment** or **decision-making** (not pure knowledge)
- [ ] Scenario has **3+ stakeholders** with different interests
- [ ] **Conflicting priorities** exist (timeline vs quality vs cost)
- [ ] **Ambiguity** is intentional (realistic complexity)
- [ ] Multiple response options are **all somewhat valid**, but one is "best"
- [ ] **Professional judgment** distinguishes expert from novice
- [ ] Target audience: Project Managers, IT Service Managers, Scrum Masters, Leaders
- [ ] Certification: PMI, AXELOS, Scrum.org, etc.

**If ANY are missing:** Likely not SOFT_SKILLS, reconsider.

---

## ACADEMIC DOMAIN CHECKLIST

✓ Use ACADEMIC domain if:
- [ ] One **objectively correct answer** exists
- [ ] Item measures **knowledge, comprehension, or application** (not judgment)
- [ ] Distractors represent **common misconceptions**
- [ ] No ambiguity about right/wrong (unlike soft skills)
- [ ] **Multiple choice, short answer, or essay** formats acceptable
- [ ] **Rubric-based scoring** for complex items
- [ ] Target audience: Students, learners, academics
- [ ] Context: University courses, general knowledge certification, subject mastery

**If ANY are missing:** Likely not ACADEMIC, reconsider.

---

## GRAY AREAS & HOW TO RESOLVE

### Case 1: "Is this TECHNICAL or SOFT_SKILLS?"

**Example:** AWS architecture design in AWS Solutions Architect exam

**Confusion:** Could be technical (design decision) or soft skills (trade-offs)?

**Resolution:**
- If question: "Create VPC with subnets, security groups, etc." → **TECHNICAL** (hands-on)
- If question: "Your team proposes multi-region. Budget limited. What's your recommendation?" → **SOFT_SKILLS** (judgment)

**Rule:** If hands-on/objective → TECHNICAL. If judgment/subjective → SOFT_SKILLS.

---

### Case 2: "Is this SOFT_SKILLS or ACADEMIC?"

**Example:** PMP exam question about Earned Value Management

**Confusion:** Could be knowledge (memorize EV formulas) or judgment (interpret EV data)?

**Resolution:**
- If question: "Define Earned Value" → **ACADEMIC** (knowledge)
- If question: "Your project EV is negative. Sponsor is unhappy. What do you do?" → **SOFT_SKILLS** (judgment)

**Rule:** If one right answer → ACADEMIC. If judgment call → SOFT_SKILLS.

---

### Case 3: "TECHNICAL item with judgment element"

**Example:** Cisco troubleshooting: "Router A shows high CPU. Is it BGP route reflector or OSPF flooding?"

**Resolution:** This is TECHNICAL, but asks for diagnostic judgment.
- Classification: **TECHNICAL** (hands-on diagnosis)
- Type: `troubleshooting_scenario` (not standard MCQ)
- Scoring: Objective (diagnose correctly or not)

**Rule:** If objective verification possible → TECHNICAL (even with judgment).

---

## MIXED-DOMAIN ITEMS (When To Avoid)

**Problem:** Trying to mix domains in one item

**Examples to AVOID:**

❌ Lab + scenario: "Configure this network AND explain why" (two items, not one)

❌ Soft skills + technical: "What's the OSPF algorithm AND how would you explain it to a non-technical manager?" (two skills)

❌ Academic + essay: "Define the Krebs cycle (knowledge) and critique its evolutionary significance (judgment)" (two different cognitive levels)

**Rule:** One item = ONE domain. If tempted to mix, split into separate items.

---

## PSYCHOMETRIC TARGETS QUICK REFERENCE

### If You're Using TECHNICAL Domain:

```
Difficulty (p-value):           0.50 - 0.70
Discrimination (a parameter):    > 0.60 (strong)
Reliability (Cronbach α):       ≥ 0.85 (very high)
IRT Model:                      3-Parameter Logistic
Guessing Control:               Not applicable (labs)
Expected discrimination level:   HIGH (experts ≠ novices)
```

→ **Action:** If item doesn't meet these targets, revise or remove.

---

### If You're Using SOFT_SKILLS Domain:

```
Difficulty (p-value):           0.50 - 0.60
Discrimination (a parameter):    > 0.40 (moderate)
Reliability (Cronbach α):       ≥ 0.75 (acceptable)
IRT Model:                      Rasch or 2PL
Guessing Control:               Not applicable
Expected discrimination level:   MODERATE (judgment is harder to predict)
```

→ **Action:** Expect lower discrimination. That's OK for soft skills. Don't panic.

---

### If You're Using ACADEMIC Domain:

```
Difficulty (p-value):           0.60 - 0.80
Discrimination (a parameter):    > 0.30 (acceptable)
Reliability (Cronbach α):       ≥ 0.80 (high)
IRT Model:                      3-Parameter Logistic
Guessing Control:               CRITICAL (c parameter 0.15-0.50)
Expected discrimination level:   VARIABLE (guessing affects prediction)
```

→ **Action:** Use 4-5 options to reduce guessing advantage. Analyze c parameter.

---

## DECISION TABLE: WHICH SPEC TO USE?

| Question Characteristic | TECHNICAL | SOFT_SKILLS | ACADEMIC |
|---|:---:|:---:|:---:|
| **Hands-on lab/sim environment** | ✓✓ | ✗ | ✗ |
| **Multiple stakeholders with conflicts** | ✗ | ✓✓ | ✗ |
| **One objectively correct answer** | ✓ | ✗ | ✓✓ |
| **Judgment call / best answer** | ✗ | ✓✓ | ✗ |
| **Success objectively verifiable** | ✓✓ | ✗ | ✓ |
| **Ambiguity intentional** | ✗ | ✓✓ | ✗ |
| **Vignette <300 words** | ✓ | ✗ | ✓ |
| **Vignette 300-600 words** | ✗ | ✓✓ | ✗ |
| **Binary scoring possible** | ✓✓ | ✗ | ✓ |
| **Rubric scoring needed** | ✗ | ✓ | ✓ |
| **IRT 3PL appropriate** | ✓✓ | ✗ | ✓✓ |
| **IRT Rasch/2PL appropriate** | ✗ | ✓✓ | ✗ |

**How to read:** 
- ✓✓ = This domain is BEST for this characteristic
- ✓ = This domain can handle it
- ✗ = This domain doesn't work for this

---

## COMMON MISTAKES & HOW TO AVOID THEM

### Mistake 1: "We'll use ONE spec for all domains"
❌ **Result:** Technical items lack labs. Soft skills items are too clear-cut. Academic items too ambiguous.
✅ **Solution:** Use domain-specific specs.

### Mistake 2: "We'll force everything into multiple choice"
❌ **Result:** Labs can't be assessed. Essays forced into MCQ format.
✅ **Solution:** Let each domain choose appropriate formats.

### Mistake 3: "We'll apply technical discrimination targets to soft skills"
❌ **Result:** Soft skills items rejected as "not good enough" (a = 0.45 is normal for SJT).
✅ **Solution:** Use domain-appropriate psychometric targets.

### Mistake 4: "Soft skills needs SME review. That's enough."
❌ **Result:** Items biased, appropriateness ratings inconsistent across scorers.
✅ **Solution:** Include Psychologist/I.O. expert on review team.

### Mistake 5: "Academic items don't need scenarios"
❌ **Result:** Items test memorization, not application. Low cognitive level.
✅ **Solution:** Use vignettes for higher-order thinking (application, analysis).

---

## FINAL DECISION FRAMEWORK

**Answer these 3 questions IN ORDER:**

### Question 1: Is there a HANDS-ON COMPONENT?
```
YES → TECHNICAL domain
NO  → Go to Question 2
```

### Question 2: Are there CONFLICTING PRIORITIES?
```
YES → SOFT_SKILLS domain
NO  → Go to Question 3
```

### Question 3: Is there ONE OBJECTIVELY CORRECT ANSWER?
```
YES → ACADEMIC domain
NO  → Your item is poorly designed. Go back and rewrite it.
```

---

**That's it. Three questions, clear answer.**

---

## IMPLEMENTATION CHECKLIST

Once you've identified your domain:

### TECHNICAL:
- [ ] Choose item type (lab_simulation / troubleshooting / vignette_mcq)
- [ ] Write vignette (200-400 words) with technical diagram
- [ ] Define success criteria (observable, measurable)
- [ ] Test in lab environment
- [ ] Plan for SME review
- [ ] Target discrimination a > 0.60
- [ ] Document technical accuracy checklist

### SOFT_SKILLS:
- [ ] Choose item type (situational_judgment / scenario_vignette)
- [ ] Write scenario (300-600 words) with stakeholders + conflicts
- [ ] Define response options (4-5 options, all plausible)
- [ ] Rate appropriateness of each (1-5 scale)
- [ ] Plan for SME + Psychologist review
- [ ] Target discrimination a > 0.40
- [ ] Document job analysis alignment

### ACADEMIC:
- [ ] Choose item type (mcq / vignette_mcq / short_answer / essay)
- [ ] Write stem/prompt with clear question
- [ ] Identify Bloom's level (remember/understand/apply/analyze/evaluate/create)
- [ ] Design distractors based on misconceptions
- [ ] For essays: create analytic rubric (3+ dimensions)
- [ ] Plan for peer review
- [ ] Target discrimination a > 0.30
- [ ] Document content validity alignment

---

**Use this decision matrix to select the right specification for your items.**

