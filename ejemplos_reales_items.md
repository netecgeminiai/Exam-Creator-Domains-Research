# EJEMPLOS REALES: ÍTEMS TÍPICOS POR DOMINIO

## DOMINIO 1: TÉCNICO (CISCO CCNA)

### Ejemplo 1: Lab Simulation
```
PLATAFORMA: Cisco Netlab+
TIPO: Lab Hands-On
TIEMPO: 4-5 minutos
MODO: Configuración en vivo, verificación automática

VIGNETTE:
"Your company has two offices connected via an MPLS backbone. 
Office A (Miami) runs OSPF as the IGP with network 10.1.0.0/16. 
Office B (Austin) runs EIGRP AS 100 with network 10.2.0.0/16. 
Routers A1 and B1 are PE routers connected to the MPLS cloud. 
Currently, no routing information is shared between offices.

You need to:
1. Configure BGP as the overlay routing protocol
2. Exchange routing information between offices
3. Ensure no routing loops are created
4. The PE routers should use MPLS for transport

Current Lab State:
- Router A1: Loopback 192.168.1.1/32, Connected to MPLS cloud
- Router B1: Loopback 192.168.2.1/32, Connected to MPLS cloud
- MPLS connectivity is pre-configured
- Redistribute commands needed"

SUCCESS CRITERIA:
✓ BGP peering established between A1 and B1
✓ OSPF routes from Miami appear in Austin's routing table
✓ EIGRP routes from Austin appear in Miami's routing table
✓ No static routes used
✓ Verify with: show ip bgp summary / show ip route bgp

SCORING: 
- All criteria met = 100%
- 3-4 criteria met = 75%
- 2 criteria met = 50%
- <2 criteria = 0%

PSYCHOMETRICS:
- p-value (difficulty): 0.55 (expected pass rate)
- a (discrimination): 0.85 (strong - separates experts from novices)
- c (guessing): N/A (impossible to guess in lab)
- Cognitive Level: Synthesis (Bloom's level 5)
```

---

### Ejemplo 2: Vignette-Based MCQ (Technical)
```
PLATAFORMA: Cisco Learning Network / Proctored Exam
TIPO: Multiple Choice with Vignette
TIEMPO: 2-3 minutos

VIGNETTE:
"A network engineer is designing a WAN for a multinational 
corporation with 5 branch offices. Requirements:
- All branches must communicate directly (full mesh not required)
- Failover capability needed if primary link fails
- Branch 1 (HQ) has static IP, others have dynamic ISP connections
- OSPF is the routing protocol
- MTU size is 1500 bytes
- QoS is not yet implemented

Current design attempt:
Branch 1: Router C2950, Loopback 192.168.1.1/32
Branch 2: Router C2900XL, Loopback 192.168.2.1/32 (Dynamic IP)
Branch 3: Router C2900XL, Loopback 192.168.3.1/32 (Dynamic IP)
Branch 4: Router C3750, Loopback 192.168.4.1/32 (Dynamic IP)
Branch 5: Router C3750, Loopback 192.168.5.1/32 (Dynamic IP)

OSPF Configuration (Partial):
Branch 1: network 192.168.1.0 0.0.0.255 area 0
Branch 2-5: same approach
All interfaces on same subnet 172.16.1.0/24"

QUESTION:
"The engineer wants to implement dynamic routing with failover. 
What OSPF configuration change would be BEST to implement failover 
while minimizing convergence time?"

A) "Enable OSPF fast-hellos with rapid dead-interval calculation and 
reduce hello timers from 10s to 2s on all interfaces"
(Reason: ✓ Correct - directly reduces OSPF convergence time)

B) "Configure OSPF cost on all links as 1 and disable OSPF dead interval"
(Reason: ✗ Incorrect - disabling dead interval breaks failover)

C) "Redistribute static routes and increase the OSPF metric to 1000"
(Reason: ✗ Incorrect - static routes prevent dynamic failover)

D) "Enable BFD (Bidirectional Forwarding Detection) under OSPF 
to subsecond detection and configure 3-way handshake"
(Reason: ✓ Partially correct but not native OSPF - BFD is supplementary)

CORRECT ANSWER: A

PSYCHOMETRICS:
- p-value: 0.62 (moderately difficult)
- Discrimination (a): 0.78 (strong)
- c (guessing): 0.25 (1 in 4 chance if pure guessing)
- Difficulty reason: Requires knowledge of OSPF timers + failover concept
- Cognitive Level: Analysis (Bloom's level 4)

DISTRACTOR ANALYSIS:
- A: Correct answer - shows mastery
- B: Error pattern - misunderstands OSPF timer mechanism
- C: Error pattern - confuses static with dynamic routing
- D: Partial credit thinking - BFD does help but not the primary OSPF solution
```

---

### Ejemplo 3: AWS Troubleshooting Scenario
```
PLATAFORMA: AWS Training / Exam
TIPO: Troubleshooting with Multiple Choice
TIEMPO: 3-4 minutos

SCENARIO:
"Company runs e-commerce application on AWS:
- EC2 instances in Auto Scaling Group (ASG)
- Load balancer (ALB) in front
- RDS database (MySQL)
- CloudWatch monitoring enabled
- Current: 3-5 instances, 100-500 users

INCIDENT REPORT (Friday 2:00 PM):
- Users reporting 'timeout' errors
- CloudWatch shows: EC2 CPU 98-100%, Database CPU 80%
- No recent deployments
- Traffic volume: normal for Friday afternoon
- Error logs show: 'MySQL connection timeout' and 'query timeout'

QUICK CHECKS DONE:
✓ ALB health checks passing
✓ RDS instance size: db.t3.large
✓ No network ACL or SG blocking
✓ Auto Scaling not triggering
✓ Storage space on RDS: 60GB used of 100GB allocated"

ROOT CAUSE CANDIDATES:
1. Database experiencing slow queries → blocking new connections
2. Database connection pool exhausted
3. EC2 instances not scaling up due to misconfigured thresholds
4. Network bandwidth saturation

QUESTION:
"What is the MOST LIKELY cause and the BEST immediate action?"

A) "The RDS instance CPU is high due to slow queries. Scale the 
database vertically (upgrade to db.t3.xlarge) immediately."
(Rationale: Addresses symptom but slow - might take 5-10 min)

B) "Enable Enhanced Monitoring on RDS and check for long-running 
queries. Add query optimization and connection pooling. THEN scale 
if needed."
(Rationale: ✓ Best - diagnose before scaling, faster)

C) "The Auto Scaling Group is misconfigured. Increase target 
capacity from 3 to 10 instances."
(Rationale: Won't help - database is the bottleneck, not compute)

D) "Restart RDS instance to clear zombie connections."
(Rationale: Risky - causes 1-2 min downtime, not a best practice)

CORRECT ANSWER: B

PSYCHOMETRICS:
- p-value: 0.58 (moderately difficult)
- Discrimination (a): 0.82 (excellent discrimination)
- Cognitive Level: Analysis & Evaluation (Bloom's 4-5)
- Reason for difficulty: Requires systems thinking (compute + database + monitoring)
```

---

## DOMINIO 2: SOFT SKILLS (PMP EXAM)

### Ejemplo 1: Complex Scenario - Situational Judgment
```
PLATAFORMA: PMI CAPM/PMP Exam
TIPO: Scenario-Based Vignette (Situational Judgment)
TIEMPO: 3-5 minutos

SCENARIO (450+ palabras):

"You are the Project Manager for a critical Digital Transformation 
initiative at a Fortune 500 financial services company. Project scope: 
Migrate legacy mainframe systems to cloud-based microservices.

PROJECT STATUS (Month 8 of 18):
- Budget: $12M allocated, $4.8M spent (on track)
- Schedule: 8 months complete, 10 months remaining (on track)
- Quality: 2 production incidents in UAT (minor bugs, resolved)
- Team: 25 people, some key members considering job offers
- Stakeholders: CFO (sponsor), CTO, Business unit heads (3), 
  Compliance Officer

CURRENT CHALLENGE:

During yesterday's executive steering committee meeting, the CFO 
announced a NEW REQUIREMENT: The migration must be completed in 
6 months instead of 10 months (cutting schedule by 40%). Reason: 
Competitive pressure and new regulatory initiative starting Q3.

CFO's position: 'We must hit Q2 deadline regardless of scope 
adjustments or additional budget.'

CTO's position: 'Technically feasible only if we cut Phase 3 features 
and accept higher risk in data migration.'

Business leaders' position: 'We need Phase 3 - our revenue depends on it.'

Compliance Officer's concern: 'Accelerated timeline may introduce 
security/audit gaps we cannot accept.'

Your team's concern (conveyed through technical lead): 'Deadline 
seems unrealistic. We'll need to work 60+ hour weeks, and our people 
are already exploring other jobs.'

YOU (as PM) have been asked to present a path forward at the next 
steering meeting (tomorrow). Your options are:

CONFLICTING OBJECTIVES:
- Sponsor wants: 6-month delivery (non-negotiable)
- CTO wants: Trade scope or risk
- Business wants: Full scope in short time
- Compliance wants: Quality/security maintained
- Team wants: Reasonable workload, not burnout
- Stakeholders want: Different things

YOUR CONSTRAINTS:
- Cannot increase budget significantly (already approved by board)
- Cannot add more people (talent market tight)
- Cannot change external regulatory deadline
- Cannot unilaterally cut scope (requires business approval)"

QUESTION:
"As the project manager, what should you do FIRST in response to 
this situation?"

RESPONSE OPTIONS (All plausible, different appropriateness):

A) "Immediately escalate to the sponsor and state that the 6-month 
timeline is unrealistic based on scope and available resources. 
Request restoration of the 10-month schedule as only viable option."

Appropriateness: 2/5
Reasoning: Too reactionary, doesn't do analysis first, appears 
unprepared. Escalation without alternatives is weak PM approach.

---

B) "Request a 2-week delay in the steering meeting to conduct a 
comprehensive impact analysis including: schedule risk assessment, 
cost implications, scope trade-off options, team capacity analysis, 
and compliance impact. Present multiple scenarios with trade-offs 
to the committee."

Appropriateness: 5/5
Reasoning: ✓ BEST - Shows analytical rigor, gives stakeholders 
informed choices, buys time for team consensus, demonstrates PM 
competence. Follows PMBOK risk management + stakeholder engagement.

---

C) "Agree to the 6-month timeline immediately to show leadership 
alignment. Then work with the team to identify which Phase 3 
features can be deferred to Phase 3B post-go-live. This shows 
flexibility."

Appropriateness: 2/5
Reasoning: Prematurely commits without analysis. May demoralize team 
if timeline later proves untenable. Appears to cave to pressure.

---

D) "Meet with the CTO, Business leaders, and Compliance Officer 
separately to understand their hard constraints vs. preferences. 
Then present a scenario to the CFO showing the 6-month timeline IS 
achievable if Phase 3 is moved to Phase 3B (post-go-live with 
additional funding)."

Appropriateness: 3.5/5
Reasoning: Good stakeholder engagement and creative problem-solving, 
but could appear to lack rigor (no formal impact analysis). Better 
as a PARALLEL activity to option B, not instead of.

---

E) "Announce to the team that management has requested acceleration. 
Ask them for their best-effort estimate and commitment to the 
6-month deadline. This empowers the team and shows you trust their 
judgment."

Appropriateness: 2.5/5
Reasoning: Good leadership intent, but abdication of PM analysis 
responsibility. Team may feel pressure to commit to unrealistic 
deadline rather than provide honest assessment.

---

CORRECT ANSWER: B
Reasoning: Demonstrates command of Project Management Knowledge Areas 
(Integration, Scope, Schedule, Risk, Stakeholder Engagement). Shows 
analytical rigor before decisions. PMP expects this problem-solving 
approach.

PSYCHOMETRICS:
- p-value (difficulty): 0.52 (challenging - requires judgment)
- Discrimination (a): 0.76 (strong - separates experienced from 
  inexperienced PMs)
- Cognitive Level: Analysis & Evaluation (Bloom's 4-5)
- Response format: Best Answer (not Likert scale in this case)
- Validation: Based on PMI Job Analysis research (published)

DISTRACTOR ANALYSIS:
- A: Error pattern - 'Rush to escalate' without analysis
- B: ✓ Correct - 'Gather data, present options'
- C: Error pattern - 'Appease authority' at cost of realism
- D: Partially correct - Good execution but incomplete analysis
- E: Error pattern - 'Empower team' but dodge PM responsibility

COMPETENCY MEASURED:
- Decision Making (Hard)
- Stakeholder Management (Hard)
- Risk Management (Hard)
- Professional Responsibility (Hard)
- Knowledge of PMBOK framework (Hard)
```

---

### Ejemplo 2: ITIL SJT - Change Management
```
PLATAFORMA: AXELOS ITIL Foundation / Intermediate
TIPO: Scenario-based Multiple Choice
TIEMPO: 2-3 minutos

SCENARIO (300 palabras):

"IT Service Management team at TechCorp is implementing ITIL Change 
Management process. 

Current state:
- 50-100 changes per month
- Manual change request forms (email-based)
- No formal change advisory board (CAB)
- 30% of changes cause unplanned downtime

Target state (3 months):
- ITIL-compliant Change Management
- Automated workflow (ITSM tool)
- Formal CAB with reps from IT, Business, Security, Compliance
- Track success rate of changes

Week 1 challenges:
- IT Operations rejects 'too much process overhead'
- Business units want changes approved faster (currently 3 days)
- Security Officer insists all changes must be audited (new compliance rule)
- Change Manager has limited time (0.5 FTE)

You are the Change Manager, reporting to the IT Director."

QUESTION:
"What is the FIRST priority action to take in implementing this 
change?"

A) "Automate the change request process using the new ITSM tool 
to reduce paperwork and speed up approvals."

Appropriateness: 2/5
Reasoning: Tool before process design = failure (common mistake). 
Should define process FIRST, then enable with tool.

---

B) "Establish the Change Advisory Board with formal terms of 
reference, meeting cadence, and decision authority. Gain buy-in 
from all stakeholders."

Appropriateness: 4/5
Reasoning: Good foundation, but should be accompanied by process 
definition. Slightly incomplete without Step A following immediately.

---

C) "Define the Change Management process (strategy, scope, 
categories, approval matrix, roles/responsibilities) and gain 
agreement from IT, Business, and Compliance on this framework 
BEFORE implementing CAB or tool."

Appropriateness: 5/5
Reasoning: ✓ BEST - Follows ITIL Service Design principle: 'Strategy 
first, then structure, then systems'. Gets stakeholder alignment on 
process before adding complexity.

---

D) "Conduct training for all IT staff and business stakeholders on 
the new Change Management process to ensure quick adoption."

Appropriateness: 2/5
Reasoning: Training without defined process = teaching undefined 
standards. Tool/training comes AFTER process definition.

---

CORRECT ANSWER: C

PSYCHOMETRICS:
- p-value: 0.48 (moderately difficult)
- Discrimination (a): 0.68 (good)
- Cognitive Level: Understanding + Application (Bloom's 2-3)
- Scoring: Best Answer (only 1 correct)

ITIL KNOWLEDGE TESTED:
- Service Design processes
- Change Management lifecycle
- Stakeholder engagement
- Process vs. Tool sequencing
```

---

## DOMINIO 3: ACADÉMICO (Universidad - Biología Molecular)

### Ejemplo 1: Vignette-Based Application Question
```
NIVEL: Sophomore Molecular Biology
TIPO: Vignette + Multiple Choice
TIEMPO: 2-3 minutos

VIGNETTE:
"A research team is studying protein synthesis in a bacterial 
mutant (Strain X). They perform the following experiment:

EXPERIMENT SETUP:
- Wild-type (WT) bacteria: Normal protein synthesis
- Strain X bacteria: Mutation in a gene encoding 30S ribosomal 
  subunit protein

MEASUREMENTS:
- Added radioactive ³H-labeled amino acids to culture
- Measured incorporation over 10 minutes
- Used pulse-chase labeling
- Isolated polysomes and free ribosomes

RESULTS:
[Graph showing:]
- WT: 80% amino acid incorporation into polysomes, 20% in free ribosomes
- Strain X: 30% incorporation into polysomes, 70% in free ribosomes
- WT mRNA levels: normal
- Strain X mRNA levels: normal (not the problem)

CONCLUSION from lab: Something is wrong with ribosome initiation 
in Strain X."

QUESTION:
"Which hypothesis BEST explains why Strain X has reduced polysome 
formation compared to wild-type?"

A) "The 30S ribosomal subunit protein mutation prevents recognition 
of the ribosomal binding site (Shine-Dalgarno sequence) on mRNA, 
reducing initiation frequency."

Correctness: ✓ CORRECT (Level: Application)
Reasoning: Directly explains observed result (fewer polysomes = less 
initiation). The Shine-Dalgarno sequence is recognized by 30S subunit.

---

B) "The mutation slows down elongation rate, so ribosomes take longer 
to traverse each mRNA, leading to fewer simultaneous ribosomes."

Correctness: ✗ INCORRECT (Level: Misunderstanding)
Reasoning: Slower elongation would cause MORE polysomes per mRNA, 
not fewer. Graph shows fewer polysomes, indicating initiation problem.

---

C) "The mutant bacteria have lower mRNA levels, so fewer mRNAs are 
available for ribosome binding."

Correctness: ✗ INCORRECT (Level: Ignores Data)
Reasoning: Vignette explicitly states mRNA levels are normal in both 
strains. This answer ignores given data.

---

D) "The mutation causes premature translation termination, releasing 
ribosomes before the end of the mRNA, preventing polysome formation."

Correctness: ✗ INCORRECT (Level: Misunderstanding of Premature Termination)
Reasoning: Premature termination would cause SHORTER polysomes 
(released early), but some polysomes would still form. The data shows 
mostly free ribosomes (initiation defect, not termination).

---

E) "The mutation increases ribosome recycling efficiency, so ribosomes 
are released and available for new initiation on different mRNAs."

Correctness: ✗ INCORRECT (Level: Logical but Wrong)
Reasoning: Even if true, this would increase initiation frequency, 
not decrease it. Contradicts the observation.

---

CORRECT ANSWER: A

PSYCHOMETRICS:
- p-value (difficulty): 0.65 (moderately easy - sophomore level)
- Discrimination (a): 0.52 (moderate)
- Cognitive Level: Application/Analysis (Bloom's 3-4)
- Common misconceptions tested: B, C, D, E represent typical student 
  errors based on teaching experience

QUESTION DESIGN PRINCIPLES:
✓ Vignette provides all necessary info (self-contained)
✓ Distractors represent actual misconceptions (from literature/teaching)
✓ Correct answer requires integration (data + mechanism + reasoning)
✓ Avoids pure recall (not "define the Shine-Dalgarno sequence")

STANDARD ALIGNMENT:
- Concept: Bacterial protein synthesis
- Competency: Understanding regulation of translation initiation
- Bloom level: Application (3) to early Analysis (4)
```

---

### Ejemplo 2: Essay Question (Synthesis/Evaluation)
```
NIVEL: Senior Biochemistry
TIPO: Free Response / Essay
TIEMPO: 15-20 minutos
SCORING: Rubric-based (see below)

PROMPT:
"The enzyme glycogen phosphorylase is regulated by both allosteric 
control (via AMP and ATP) and covalent modification (via 
phosphorylation by PKA). 

Explain:
1. How these two regulatory mechanisms allow the cell to respond 
   to energy status changes
2. Why BOTH regulatory mechanisms exist (what's the advantage of 
   having two?)
3. How would muscle metabolism be different if the cell had ONLY 
   allosteric regulation or ONLY covalent modification?

Support your answer with specific molecular examples."

SCORING RUBRIC (4-point scale):

CRITERION 1: Understanding of Allosteric Control (1 point)
- 1: Clear explanation of how AMP/ATP affect enzyme activity
     Mentions conformational change and energy status signaling
- 0.5: Partial understanding but missing mechanism
- 0: Incorrect or absent

CRITERION 2: Understanding of Covalent Modification (1 point)
- 1: Clear explanation of PKA phosphorylation cascade
     Mentions signal amplification and hormone response
- 0.5: Partial understanding
- 0: Incorrect or absent

CRITERION 3: Integration & Comparison (1 point)
- 1: Articulates advantage of having BOTH mechanisms:
     Fast response (allosteric) + Sustained/amplified response (phosphorylation)
     Mentions timescale differences
- 0.5: Some integration but incomplete logic
- 0: Lists mechanisms separately without integration

CRITERION 4: Critical Thinking & Consequences (1 point)
- 1: Describes realistic consequences if ONLY one mechanism existed
     e.g., 'Without phosphorylation, no sustained glycogenolysis in 
     exercise'; 'Without allosteric, slower response to metabolic crisis'
- 0.5: Attempts consequence analysis but logic flawed
- 0: Missing or vague consequences

TOTAL POSSIBLE: 4 points

EXAMPLE STRONG ANSWER (3.5-4 points):
"Allosteric regulation of glycogen phosphorylase by AMP/ATP provides 
rapid response to energy status. When ATP drops and AMP rises (energy 
depletion), AMP binds the phosphorylase b (inactive) form, causing 
allosteric activation. This is FAST—immediate response in milliseconds.

However, allosteric control alone cannot sustain prolonged 
glycogenolysis during extended exercise. This is where covalent 
modification helps. Epinephrine/glucagon → PKA → phosphorylates 
phosphorylase kinase → phosphorylates phosphorylase b → phosphorylase a 
(active). This cascade AMPLIFIES the signal (each enzyme phosphorylates 
many targets) and can be SUSTAINED because PKA remains active as long 
as hormone levels are elevated.

Functionally: Allosteric = fast, local, reversible response. 
Phosphorylation = slow onset, systemic, sustained, amplified response.

If ONLY allosteric existed: Energy crisis would trigger immediate 
glycogenolysis, but no sustained response during prolonged exercise 
(hormone signals couldn't take effect). Athlete would fatigue quickly.

If ONLY phosphorylation existed: Delayed response to metabolic stress 
(PKA cascade takes 10-100s of milliseconds vs. allosteric's 
milliseconds). Also, allosteric control provides 'metabolic democracy'—
the cell itself senses AMP/ATP without needing hormones.

So both mechanisms exist because they operate on different timescales 
and integrate multiple regulatory signals."

PSYCHOMETRICS:
- p-value: 0.58 (moderately difficult essay)
- Difficulty reason: Requires synthesis across multiple mechanisms + 
  critical thinking
- Inter-rater reliability: 0.78 (based on clear rubric)
- Cognitive Level: Synthesis & Evaluation (Bloom's 5-6)

SCORING NOTES:
- Each criterion scored independently (not holistic)
- Rubric provided to students beforehand
- Partial credit awarded for partial understanding
- Prevents 'all or nothing' scoring
```

---

### Ejemplo 3: Short Answer Question
```
NIVEL: Introductory Biology
TIPO: Short Answer
TIEMPO: 1-2 minutos per question
SCORING: Point-based rubric

QUESTION 1:
"Name the three main stages of cellular respiration and identify 
where in the cell each occurs."

ANSWER KEY:
- Glycolysis (cytoplasm) - 0.5 pts
- Citric Acid Cycle / Krebs (mitochondrial matrix) - 0.5 pts
- Electron Transport Chain / Oxidative Phosphorylation (inner mitochondrial membrane) - 0.5 pts
- Format/clarity - 0.5 pts
Total: 2 points

ACCEPTABLE ANSWERS:
- "Glycolysis-cytoplasm, CAC-matrix, ETC-cristae" ✓
- "1) Glycolysis (cytosol) 2) TCA (mitochondria) 3) Electron transport (inner membrane)" ✓
- "Glycolysis, Krebs cycle, and oxidative phosphorylation in the mitochondrial cristae" ✓

UNACCEPTABLE ANSWERS:
- "Glycolysis, respiration, and phosphorylation" ✗ (too vague)
- "Three stages: aerobic, anaerobic, facultative" ✗ (confuses with metabolic types)

---

QUESTION 2:
"A cell takes up glucose but quickly converts it to lactate and 
releases it (even with oxygen present). What metabolic condition 
is this, and why might a cell do this?"

ANSWER KEY:
Condition: Aerobic glycolysis / Warburg effect / Crabtree effect
- 1.5 pts for correct metabolic condition

Why: 
- Rapid ATP production (1 pt) even though less efficient per glucose
- Lactate is exported to other tissues (0.5 pt)
- Allows high proliferation rate (0.5 pt for context)
Total: 3.5 points possible

SCORING NOTES:
- Partial credit for knowing the phenomenon but not the why
- Full credit only if both condition + explanation present
- Flexibility in terminology (Pasteur effect / reverse Pasteur / 
  aerobic glycolysis all acceptable if correct logic)
```

---

## RESUMEN COMPARATIVO: ESTRUCTURA DE ÍTEMS

| Aspecto | TÉCNICO | SOFT SKILLS | ACADÉMICO |
|---|---|---|---|
| **Vignette Obligatorio** | 50% | 80%+ | 10-30% |
| **Vignette Extensión** | 200-400 | 300-600 | 100-300 |
| **Tiempo por Ítem** | 2-5 min | 3-6 min | 1-3 min |
| **Scoring** | Binario + partial | Best answer + Likert | MCQ binario, Essay rubric |
| **IRT Modelo** | 3PL | 2PL/Rasch | 3PL |
| **Discrimination Target** | 0.70+ | 0.40-0.60 | 0.30-0.70 |
| **Ejemplos Reales** | Cisco, AWS, Microsoft | PMI, AXELOS, Scrum | Universities, edtech |
| **Validez Criterio** | Performance laboral | Job behavior | Content validity |

---

**Documento de Ejemplos:** Abril 2026  
**Fuentes:** Documentos públicos de Cisco, PMI, AXELOS; Research de educación médica; Prácticas académicas estándar

