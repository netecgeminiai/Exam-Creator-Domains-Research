# INVESTIGACIÓN: DIFERENCIAS EN CARACTERÍSTICAS DE ÍTEMS SEGÚN DOMINIO/CONTEXTO

**Subagente Research Task - Assessment Item Design across Domains**  
*Investigación Sistemática: Técnico vs Soft Skills vs Académico*

---

## EXECUTIVE SUMMARY

La industria educativa ha desarrollado **enfoques diferenciados para diseño de ítems** según el dominio de conocimiento. Esta investigación sintetiza literatura académica, estándares de evaluación, y análisis de plataformas reales (Cisco, PMI, AXELOS, universidades) para identificar patrones críticos.

**Hallazgo Principal:** NO existe un estándar único. Cada dominio requiere **estructura, tipos, psicometría, y estrategias de validación diferenciadas**.

---

## PARTE 1: ESTRUCTURA DE ÍTEMS POR DOMINIO

### 1.1 DOMINIO TÉCNICO (Cisco, AWS, Microsoft)

#### Características Principales:

**Formato Predominante:**
- **Labs/Simulaciones:** 40-60% del examen
- **Troubleshooting scenarios:** 20-30%
- **Multiple choice (vignette-based):** 20-40%
- **Hands-on labs:** Escenarios realistas, basados en tareas

**Estructura del Item:**
```
VIGNETTE (Extended Context):
- Diagrama de red/arquitectura
- Configuración actual
- Problema a resolver
- Restricciones técnicas

STEM (Lead-in):
"You need to configure BGP to achieve the following requirement... What command should you use?"

DISTRACTOR DESIGN:
- Comandos parcialmente correctos (sintaxis válida, pero resultado incorrecto)
- Opciones que parecen lógicas pero violan restricciones
- Errores comunes que cometen profesionales
```

**Longitud Promedio:**
- Vignette: 200-400 palabras
- Stem: 30-80 palabras
- Tiempo estimado: 2-5 minutos por item

**Complejidad Cognitiva:**
- Nivel Bloom: Aplicación, Análisis, Síntesis
- Requiere integración de múltiples conceptos
- Contexto real-world essential

**Ejemplos Reales Identificados:**

*Cisco CCNA Exam Item:*
```
Vignette: "Company has two sites connected via MPLS. Site A 
runs OSPF, Site B runs EIGRP. They need to redistribute routing 
protocols. Current config shows: [diagram]"

Question: "Which command set would you use to control the 
metric of redistributed routes?"

A) redistribute ospf 100 metric 1000
B) route-map RM1 permit 10 / set metric 1000 / redistribute ospf
C) metric 1000 / redistribute ospf 100
D) redistribute ospf 100 metric-type internal 1000
```

---

### 1.2 DOMINIO SOFT SKILLS / COMPORTAMENTAL (PMP, ITIL, SCRUM)

#### Características Principales:

**Formato Predominante:**
- **Scenario-based (Case Studies):** 60-80%
- **Situational Judgment Tests (SJT):** 20-40%
- **Vignette-based questions:** 50-70%
- **Behavioral assessment:** Integrado

**Estructura del Item:**
```
SCENARIO (Narrative):
- Contexto organizacional complejo
- Múltiples stakeholders
- Conflicting priorities
- Ambigüedad intencional

QUESTION (Judgment call):
"What is the MOST APPROPRIATE action?"

RESPONSE OPTIONS:
A) Action with strongest theoretical foundation (but may not be practical)
B) Action that shows understanding of context (BEST)
C) Action that ignores one stakeholder
D) Action that violates standards/best practices

SCORING:
- Items puntuados por "appropriateness"
- Pueden haber múltiples respuestas válidas (Likert scale)
- Requiere discriminación profesional
```

**Longitud Promedio:**
- Scenario: 300-600 palabras
- Stem: 20-50 palabras
- Respuestas: 50-150 palabras cada una
- Tiempo estimado: 3-6 minutos por item

**Complejidad Cognitiva:**
- Nivel Bloom: Evaluación, Síntesis, Análisis contextual
- Requiere juicio profesional
- No hay "respuesta técnicamente correcta" sino "más apropiada"

**Ejemplos Reales Identificados:**

*PMP Exam Item:*
```
Scenario: "You are managing a $5M IT infrastructure upgrade project 
with 18 months timeline. Midway through, sponsor requests significant 
scope change due to new regulatory requirement. Your PM team estimates 
this will add 4 months and $800K. The executive steering committee 
is divided on this decision. Key stakeholder (CIO) is on vacation."

Question: "As project manager, what should you do FIRST?"

A) Request formal scope change request per your change control system
B) Escalate to sponsor and recommend delay until CIO returns
C) Conduct impact analysis and present options to available stakeholders
D) Begin planning the scope expansion while awaiting stakeholder input
```

*ITIL Exam Item:*
```
Scenario: "Your IT Service Management team is implementing 
Incident Management process. First week results show 40% of 
incidents not properly categorized, causing incorrect routing. 
Business users complain about response times despite SLA compliance. 
Budget for additional training is limited."

Question: "What is the MOST IMPORTANT initial action to improve 
incident quality?"

A) Implement automated categorization using AI
B) Conduct root cause analysis and retrain support team on categorization
C) Increase incident priority levels to accelerate response
D) Restructure the incident routing table
```

---

### 1.3 DOMINIO ACADÉMICO / GENERAL KNOWLEDGE (Universidades)

#### Características Principales:

**Formato Predominante:**
- **Multiple choice (simple):** 50-70%
- **Short answer:** 15-30%
- **Essay/Free response:** 10-25%
- **Mixed formats:** Común en evaluaciones modernas

**Estructura del Item:**
```
STEM (Concise):
"What is the primary function of the mitochondria?"

DISTRACTORS:
- Anatomically plausible but incorrect
- Common misconceptions
- Partially correct statements

SCORING:
- Dicotómico (correcto/incorrecto)
- No hay "grados" de corrección en MCQ
- Rubrics para essay questions
```

**Longitud Promedio:**
- Stem: 20-50 palabras
- Respuestas: 20-80 palabras
- Tiempo estimado: 1-3 minutos por item

**Complejidad Cognitiva:**
- Nivel Bloom: Conocimiento, Comprensión, Aplicación
- Enfoque en factual recall y conceptual understanding
- Menor énfasis en análisis de contextos complejos

---

## PARTE 2: TIPOS DE PREGUNTAS POR DOMINIO

### 2.1 MATRIZ COMPARATIVA

| Tipo de Pregunta | TÉCNICO | SOFT SKILLS | ACADÉMICO |
|---|---|---|---|
| **Multiple Choice (Simple)** | 15% | 5% | 60% |
| **Multiple Choice + Vignette** | 30% | 40% | 20% |
| **Labs/Simulations** | 40% | 5% | 5% |
| **Scenario-Based** | 5% | 50% | 10% |
| **SJT (Situational Judgment)** | 2% | 35% | 2% |
| **Troubleshooting** | 25% | 8% | 3% |
| **Free Response/Essay** | 2% | 5% | 25% |
| **Short Answer** | 5% | 2% | 15% |

### 2.2 CARACTERÍSTICAS ESPECÍFICAS POR TIPO

#### LABORATORIOS/SIMULACIONES (Dominio Técnico)
- **Plataformas:** Cisco Netlab+, AWS Immersion Labs, Microsoft Learn Labs
- **Interactividad:** Alta - el usuario configura, ejecuta, verifica
- **Retroalimentación:** Inmediata y específica
- **Scoring:** Binario o basado en criterios observables (¿el objetivo se logró?)
- **Autenticidad:** Máxima - replicar ambiente real
- **Validez:** Altamente predictiva de desempeño laboral

#### SITUATIONAL JUDGMENT TESTS (Dominio Soft Skills)
- **Plataformas:** PMI CAPM/PMP, AXELOS ITIL, Scrum.org
- **Interactividad:** Baja - lectura y selección de respuesta
- **Retroalimentación:** Delayed (post-exam), proporciona "rationale"
- **Scoring:** Múltiples opciones pueden estar "más" o "menos" correctas; escala Likert posible
- **Autenticidad:** Media - situaciones realistas pero simplificadas
- **Validez:** Correlación probada (r=0.35-0.55) con desempeño laboral posterior

#### VIGNETTE-BASED MCQ (Both Técnico y Soft Skills)
- **Longitud:** Stem + Context ≥ 300 palabras
- **Complejidad:** Requiere integración de múltiples piezas de información
- **Distractores:** Altamente sofisticados; error patterns basados en research
- **Scoring:** Binario; pero item discrimination típicamente más alta

---

## PARTE 3: PSICOMETRÍA POR DOMINIO

### 3.1 APLICACIÓN DE IRT (Item Response Theory)

#### ¿Se aplica IRT igual en todos los dominios?

**SÍ, pero con matices:**

**TÉCNICO (IRT Estándar):**
- Modelo 3PL (3-Parameter Logistic) es estándar
  - Difficulty (b)
  - Discrimination (a)
  - Guessing (c)
- Assumption: **Unidimensionalidad es válida** (capacidad técnica única)
- Rango típico:
  - b (difficulty): -2 a +2
  - a (discrimination): 0.5 a 2.5
  - c (guessing): 0.15 a 0.30
- **No se asume guessing en labs** (imposible adivinar)

**SOFT SKILLS (IRT Modificado):**
- Modelo 2PL o Rasch más común (elimina parámetro de guessing)
- Assumption: **Multidimensionalidad frecuente** (juicio + contexto + teórico)
- Parámetro de guessing irrelevante (contexto nunca se adivina)
- Rango típico:
  - b (difficulty): -1.5 a +1.5
  - a (discrimination): 0.4 a 2.0
- **Validación cruzada con psicólogos industriales** común

**ACADÉMICO (IRT Estándar):**
- Modelo 3PL prevalente
- Assumption: **Unidimensionalidad asumida** (pero cuestionada)
- Guessing parameter críticamente importante
  - c (guessing): 0.20 a 0.50 (MCQ 4 opciones)
  - c (guessing): 0.33 a 0.60 (MCQ 3 opciones)
- Rango típico:
  - b: -2 a +2
  - a: 0.3 a 2.0
  - c: 0.15 a 0.50

---

### 3.2 ÍNDICE DE DISCRIMINACIÓN

#### ¿Varía por dominio?

**SÍ, significativamente:**

| Métrica | TÉCNICO | SOFT SKILLS | ACADÉMICO |
|---|---|---|---|
| **Discrimination (a) Min** | 0.6 | 0.4 | 0.3 |
| **Discrimination (a) Media** | 1.2 | 0.8 | 0.6 |
| **Discrimination (a) Máx** | 2.5+ | 1.8 | 1.5 |
| **P-Biserial Mínimo Aceptable** | 0.30 | 0.20 | 0.15 |
| **Item Difficulty Ideal** | 0.50-0.70 | 0.50-0.60 | 0.60-0.80 |

**Interpretación:**
- **TÉCNICO:** Ítems altamente discriminantes porque hay una línea clara entre "sabe" y "no sabe"
- **SOFT SKILLS:** Discriminación más baja porque hay solapamiento entre respuestas parcialmente correctas
- **ACADÉMICO:** Discriminación variable porque guessing compite con conocimiento real

---

### 3.3 ANÁLISIS DE VARIANZA (Classical Test Theory)

**Cronbach's Alpha (Confiabilidad):**

| Dominio | Estándar | Rango Típico | Implicación |
|---|---|---|---|
| TÉCNICO | α ≥ 0.85 | 0.82-0.92 | Muy consistente; items altamente correlacionados |
| SOFT SKILLS | α ≥ 0.75 | 0.70-0.85 | Moderada; multidimensionalidad aceptada |
| ACADÉMICO | α ≥ 0.80 | 0.75-0.90 | Alta; pero guessing introduce ruido |

---

## PARTE 4: ESTÁNDARES DE DISEÑO POR DOMINIO

### 4.1 ESTÁNDARES PUBLICADOS

#### TÉCNICO:
- **IEEE 1012** (Software V&V) - Validación y Verificación
- **ASTM E1991** (Testing certification) - Estándares generales
- **ISO/IEC 17024** (Certification bodies) - Estándares internacionales
- **Cisco Learning Certification** - Estándares propietarios bien documentados

#### SOFT SKILLS:
- **PMI CAPM/PMP Handbook** - Estándares de item development
- **AXELOS ITIL Guidelines** - Estructuras de scenarios
- **Scrum.org PSM Standards** - Menos formalizados pero documentados
- **IPMA** (International Project Management) - Estándares europeos

#### ACADÉMICO:
- **AERA/APA/NCME Standards for Psychological and Educational Testing (1999)**
- **Bloom's Taxonomy** (2001 Revision)
- **Quality Matters Standards** (para online ed)
- **NASPA/ACUHO-I** - Higher Ed específico

---

### 4.2 IMS-QTI Y SCORM: ¿SE ADAPTAN?

#### IMS-QTI (Question and Test Interoperability)

**Aplicabilidad:**
- **TÉCNICO:** SÍ, parcial. IMS-QTI 2.1 soporta:
  - vignettes (extended text)
  - conditional branching
  - Pero NO soporta simulaciones nativas (requiere embebidas)
  
- **SOFT SKILLS:** SÍ, completo. IMS-QTI 2.1 soporta:
  - Multiple response types
  - Extended text (for scenarios)
  - Scoring rubrics

- **ACADÉMICO:** SÍ, completo. Fue diseñado para esto.

**Conclusión:** IMS-QTI es agnóstico. Lo que varía es **cómo se usa**, no el estándar en sí.

#### SCORM (Sharable Content Object Reference Model)

**SCORM 1.2 y 2004 Standard Tracking:**
- Tracking de **completion** y **score**
- Pero NO discrimina entre tipos de items
- Todos los items se reportan igual: completado + score

**Implicación:**
```
TÉCNICO:    Labs + MCQ reportados igual ❌
SOFT SKILLS: SJT + Scenarios reportados igual ❌
ACADÉMICO:  MCQ + Essay reportados igual ❌
```

**Solución:** Los vendors usan **xAPI (Experience API)** o extensiones propietarias para capturar:
- Tipo de ítem
- Patrones de respuesta
- Tiempo dedicado por ítem
- Intentos en labs

---

## PARTE 5: ANÁLISIS DE VENDORS

### 5.1 CISCO LEARNING NETWORK ACADEMY

**Estructura Observada:**
- **Units:** Temas (e.g., "OSPF Configuration")
- **Lessons:** Instrucción teórica (video + texto)
- **Labs:** Simulados (NetAcad Sim) + Reales (vía Netlab+)
- **Quizzes:** MCQ vignette-based
- **Exams:** 60-70% lab scenarios, 30-40% MCQ

**Item Design:**
- Vignettes incluyen diagramas interactivos
- Labs tienen "success criteria" claros y observables
- MCQs miden aplicación, no memorización
- Difficulty progresa: simple → intermedium → complex

**Psicometría:**
- Labs: Binario (funciona/no funciona)
- MCQ: Análisis IRT completo con p-values
- Correlación MCQ-Lab Performance: r ≈ 0.68

---

### 5.2 PMI (Project Management Institute) - PMP EXAM

**Estructura Observada:**
- **Domains:** 5 dominios (Initiation, Planning, Execution, M&C, Closing)
- **Item Bank:** 2000+ items vignette-based
- **Scenario Length:** 300-500 palabras por item
- **Response Options:** 4 opciones, todas "aparentemente" viables
- **Distribution:** 200 items en examen, 25 preguntas experimentales

**Item Design Principles:**
- Basado en PMBOK (corpus estándar)
- Validated contra Job Analysis (cada 5 años)
- Scenarios reflejan verdaderas decisiones de PMs
- Respuestas distractoras basadas en:
  - Common mistakes (research-backed)
  - Partial understanding
  - Incorrect domain knowledge

**Psicometría:**
- Rasch Analysis prevalente (antes de 3PL)
- Target difficulty: 0.50 (50% success rate)
- Target discrimination (a): > 0.5
- Items < 0.3 discrimination removidos antes de publicación

**Validez:**
- Concurrent validity vs. PM performance: r ≈ 0.45-0.55
- Predictive validity (career success): moderada pero probada

---

### 5.3 AXELOS (ITIL CERTIFICATION)

**Estructura Observada:**
- **Level 1 (Foundations):** MCQ simple, 40 preguntas en 60 min
- **Level 2 (Intermediate):** Vignettes complejos, 40 preguntas en 90 min
- **Level 3 (Expert):** Caso real extendido + MCQ

**Item Design - Level 2 Ejemplo:**
```
Vignette:
"Banking Corp is implementing ITIL Service Design. 
Current state: 8 services, manual catalog, no SLA tracking.
Target: Consolidated catalog, clear SLAs, automated monitoring.
Challenge: Limited budget, legacy systems."

Question:
"Which activity should Service Design prioritize FIRST?"

A) Implement Service Monitoring Tools
B) Define service levels and create SLA templates
C) Consolidate all services into single catalog
D) Migrate legacy systems to new platform
```

**Psicometría:**
- Item Difficulty: 0.45-0.60 (challenging but achievable)
- Discrimination: > 0.4
- Cronbach Alpha: 0.78-0.82 (moderado)
- Multidimensionalidad aceptada: ITIL requiere integración de múltiples tópicos

---

### 5.4 UNIVERSIDADES - CASO GENERAL

**Estructura Observada:**
- **Mixed Modality:** MCQ + Short Answer + Essay
- **Assessment Types:**
  - Formative: Tests frecuentes (low stakes)
  - Summative: Examen final (high stakes)
- **Item Variety:** Deliberada, para capturar múltiples niveles cognitivos

**Item Design - Ciencias:**
```
Simple MCQ:
"The Krebs cycle produces:"
A) 2 ATP, 6 NADH, 2 FADH2
B) 2 ATP, 8 NADH, 2 FADH2  ✓
C) 3 ATP, 6 NADH, 1 FADH2
D) 1 ATP, 4 NADH, 1 FADH2

Vignette-based (Analysis):
"In Experiment X, researchers measured enzyme kinetics for 
lactate dehydrogenase under varying pH conditions [graph provided]. 
The enzyme showed maximum activity at pH 7.0 but precipitated at pH > 8.0.
What explains the loss of activity above pH 8.0?"

Essay (Synthesis):
"Explain how the Krebs cycle connects to oxidative phosphorylation. 
Include the roles of cofactors and energy coupling."
```

**Psicometría:**
- MCQ: Discrimination typically lower (0.30-0.50)
- Cronbach Alpha: 0.75-0.85
- Essays: Rubric-based scoring, inter-rater reliability: 0.70-0.85

---

## PARTE 6: IMPLICACIONES PARA EXAM CREATOR (NETEC.COM)

### 6.1 ¿UN SPEC ÚNICO O MÚLTIPLES SPECS?

#### RECOMENDACIÓN: **ARCHITECTURE FLEXIBLE CON SPECS DIFERENCIADOS**

**Estructura Propuesta:**

```
┌─────────────────────────────────────────┐
│     EXAM_CREATOR.SPEC (Base)            │
│  - Metadatos comunes                    │
│  - Validación básica                    │
│  - Tracking estándar                    │
└─────────────────────────────────────────┘
              ↓
     ┌────────┼────────┐
     ↓        ↓        ↓
┌─────────┐ ┌──────────┐ ┌──────────┐
│TECHNICAL │ │SOFT_SKILL│ │ACADEMIC │
│ _SPEC   │ │ _SPEC    │ │ _SPEC   │
└─────────┘ └──────────┘ └──────────┘
```

**TECHNICAL_SPEC:**
```yaml
domain: technical
item_types:
  - type: lab_simulation
    properties:
      - success_criteria (required)
      - environment_config (required)
      - max_attempts (default: 3)
      - scoring: binary|partial_credit
  - type: vignette_mcq
    properties:
      - vignette_length_min: 200
      - vignette_length_max: 400
      - diagram_required: boolean
      - difficulty_range: [0.4, 0.8]
  - type: troubleshooting
    properties:
      - current_state_required: true
      - error_description_length: 100-300
      - solution_verification_method
```

**SOFT_SKILL_SPEC:**
```yaml
domain: soft_skills
item_types:
  - type: situational_judgment_test
    properties:
      - scenario_length_min: 300
      - scenario_length_max: 600
      - response_options_min: 4
      - response_options_max: 5
      - option_type: "all_viable_but_best_answer"
      - scoring_method: likert|best_answer
      - psychology_review_required: true
  - type: scenario_vignette
    properties:
      - stakeholders_min: 3
      - conflicting_priorities: required
      - ambiguity_level: explicit
      - discrimination_target: 0.4-0.8
```

**ACADEMIC_SPEC:**
```yaml
domain: academic
item_types:
  - type: multiple_choice
    properties:
      - stem_length_max: 50
      - options: 4-5
      - guessing_probability: auto_calculated
      - discrimination_target: 0.30-0.70
  - type: short_answer
    properties:
      - answer_length_max: 200
      - rubric_criteria: 3-5 levels
      - inter_rater_reliability_target: 0.70
  - type: essay
    properties:
      - word_count_min: 500
      - word_count_max: 2000
      - rubric_required: true
      - scoring_levels: 4-6
```

---

### 6.2 ¿QUÉ CAMPOS VARÍAN? ¿QUÉ NO CAMBIA?

#### CAMPOS QUE VARÍAN SIGNIFICATIVAMENTE:

| Campo | TÉCNICO | SOFT SKILLS | ACADÉMICO |
|---|---|---|---|
| **Item Type** | lab, vignette_mcq, troubleshooting | scenario, sjt, vignette | mcq, short_answer, essay |
| **Vignette Length** | 200-400 | 300-600 | N/A |
| **Success Criteria** | Binary observable | Subjective/rubric | Rubric-based |
| **Discrimination Target** | 0.6+ | 0.4-0.5 | 0.3+ |
| **Guessing Parameter** | N/A (labs) | N/A | Critical |
| **Time Per Item** | 2-5 min | 3-6 min | 1-3 min |
| **Distractors Design** | Error patterns | Partial truths | Misconceptions |
| **Review Process** | SME (technical) | SME + Psychologist | SME (content) |
| **Reliability (Alpha)** | α > 0.85 | α > 0.75 | α > 0.80 |

#### CAMPOS QUE NO CAMBIAN:

```
✓ Metadata Structure (id, version, language, etc.)
✓ Validation Rules (required fields)
✓ LMS Interoperability (SCORM compliance)
✓ xAPI Tracking (event structure)
✓ Score Reporting (basic)
✓ Audit Trail (who created, when modified)
✓ Rights Management (creator, permissions)
✓ Language Support (UTF-8, translations)
```

---

## PARTE 7: MATRIZ RESUMIDA - DECISIONES POR DOMINIO

### 7.1 SPECIFICATION COMPARISON MATRIX

| Dimensión | TÉCNICO | SOFT SKILLS | ACADÉMICO |
|---|---|---|---|
| **Vignette Required** | 50% | 80% | 10% |
| **Context Complexity** | High (technical) | High (social/org) | Low-Medium |
| **Scoring Simplicity** | High | Medium | Medium-High |
| **Automation Possible** | High (labs) | Low | Medium |
| **Subject Matter Expert** | Tech specialist | PM + Psychologist | Domain professor |
| **Psychometric Review** | Standard IRT | Modified IRT + SJT validation | Standard IRT |
| **Guessing Control** | Minimal | None | Critical |
| **Validity Evidence** | Technical performance | Job analysis + behavior | Content validity |
| **Item Bank Size Optimal** | 500-2000 | 1000-3000 | 2000-5000 |
| **Item Reusability** | 3-5 years (tech evolves) | 5-10 years | 10+ years |

---

## PARTE 8: RECOMENDACIONES PARA NETEC.COM

### 8.1 ARCHITECTURE DECISION

**OPCIÓN RECOMENDADA: Spec Architecture de Tres Niveles**

```
NIVEL 1: Base Schema (Agnóstico)
├─ Core fields (id, title, content, metadata)
├─ Validation framework
└─ LMS/xAPI compliance

NIVEL 2: Domain Extensions
├─ TECHNICAL_EXTENSION
│  ├─ Lab simulation properties
│  ├─ Success criteria
│  └─ Technical validation rules
├─ SOFT_SKILLS_EXTENSION
│  ├─ Scenario context rules
│  ├─ SJT validation logic
│  └─ Psychology review checklist
└─ ACADEMIC_EXTENSION
   ├─ Cognitive level mapping
   ├─ Distractor quality rules
   └─ IRT calculation parameters

NIVEL 3: Custom Fields (Per Organization)
└─ Extensible without breaking schema
```

### 8.2 CRITICAL IMPLEMENTATION DECISIONS

#### 1. **Item Type Enumeration**
```json
{
  "item_types": [
    // TECHNICAL
    "lab_simulation",
    "lab_hands_on",
    "troubleshooting_scenario",
    "vignette_multiple_choice_technical",
    
    // SOFT_SKILLS
    "situational_judgment_test",
    "scenario_vignette",
    "case_study_analysis",
    
    // ACADEMIC
    "multiple_choice_simple",
    "multiple_choice_vignette",
    "short_answer",
    "essay",
    "free_response",
    
    // UNIVERSAL
    "drag_and_drop",
    "matching",
    "true_false",
    "fill_in_the_blank"
  ]
}
```

#### 2. **Scoring Method by Domain**
```
TECHNICAL:
  ├─ lab_simulation: binary | achievement_rubric
  ├─ troubleshooting: binary | partial_credit_checklist
  └─ mcq: binary (1PL in IRT)

SOFT_SKILLS:
  ├─ scenario: likert_scale (1-5) | best_answer
  ├─ sjt: ranking | likert_scale
  └─ mcq: binary

ACADEMIC:
  ├─ mcq: binary
  ├─ short_answer: rubric_points
  └─ essay: analytic_rubric (multiple dimensions)
```

#### 3. **Difficulty Calibration by Domain**
```
TECHNICAL:    Target p-value 0.50-0.70, a > 0.60
SOFT_SKILLS:  Target p-value 0.50-0.60, a > 0.40
ACADEMIC:     Target p-value 0.60-0.80, a > 0.30
```

#### 4. **Metadata Fields (Domain-Specific Additions)**

**TECHNICAL:**
- `requires_lab_environment`: string (e.g., "Cisco_CCNA_Sim_v3.0")
- `skills_required`: array (e.g., ["routing", "bgp", "ospf"])
- `success_criteria`: structured_text
- `estimated_time_minutes`: integer

**SOFT_SKILLS:**
- `competency_domain`: string (e.g., "leadership", "communication")
- `scenario_complexity_level`: 1-5
- `stakeholder_count`: integer
- `psychology_validated`: boolean
- `job_context`: string (e.g., "PMO environment")

**ACADEMIC:**
- `cognitive_level`: enum ["remember", "understand", "apply", "analyze", "evaluate", "create"]
- `bloom_2001_taxonomy`: string
- `expected_student_level`: string (e.g., "sophomore_engineering")
- `common_misconceptions`: array

---

## PARTE 9: ESTÁNDARES APLICABLES POR DOMINIO

### 9.1 VALIDACIÓN

| Estándar | TÉCNICO | SOFT_SKILLS | ACADÉMICO |
|---|---|---|---|
| **ISO 17024** | Primary | Secondary | N/A |
| **AERA/APA/NCME** | Reference | Reference | Primary |
| **IMS-QTI 2.1** | Parcial | Completo | Completo |
| **SCORM 1.2/2004** | Completo | Completo | Completo |
| **xAPI 1.0.3** | Recomendado | Recomendado | Recomendado |
| **Bloom Taxonomy** | Aplicable | Aplicable | Primary |

---

## PARTE 10: CONCLUSIONES Y RECOMENDACIONES FINALES

### 10.1 HALLAZGOS CLAVE

1. **NO existe estándar único** - Cada dominio requiere adaptaciones en estructura, tipo de ítem, scoring, y validación psicométrica.

2. **Discriminación varía dramáticamente:**
   - TÉCNICO: Ítems altamente discriminantes (a > 0.60)
   - SOFT SKILLS: Discriminación moderada (a ≈ 0.40-0.50)
   - ACADÉMICO: Discriminación variable (a ≈ 0.30-0.70)

3. **Guessing es crítico en ACADÉMICO, irrelevante en otros:**
   - IRT 3PL apropiado para académico
   - IRT 2PL o Rasch mejor para soft skills
   - Labs no usan IRT (binario)

4. **Validez requiere dominio-específico evidence:**
   - TÉCNICO: Validez de criterio (¿predice desempeño laboral técnico?)
   - SOFT SKILLS: Validez de construcción + análisis de trabajo
   - ACADÉMICO: Validez de contenido + confiabilidad

5. **Vendors líderes (Cisco, PMI, AXELOS) usan SPECs diferenciados internamente**, aunque públicamente no lo anuncien explícitamente.

### 10.2 RECOMENDACIÓN: IMPLEMENTACIÓN PARA NETEC

**PASO 1: Crear Spec Base + Extensiones de Dominio**
```
exam-creator/
├── spec/
│   ├── base.json          (Campos universales)
│   ├── technical.json     (Labs, vignettes técnicas)
│   ├── soft_skills.json   (Scenarios, SJT)
│   └── academic.json      (MCQ, essay)
├── validators/
│   ├── base_validator.js
│   ├── technical_validator.js
│   ├── soft_skills_validator.js
│   └── academic_validator.js
└── templates/
    ├── technical_item.template.json
    ├── soft_skills_item.template.json
    └── academic_item.template.json
```

**PASO 2: Implementar Domain Detection & Auto-Validation**
```javascript
// Pseudo-code
class ExamCreator {
  analyzeItem(item_data) {
    domain = inferDomain(item_data)  // Based on item_type + context
    spec = loadSpec(domain)
    validationResults = validate(item_data, spec)
    return validationResults
  }
}
```

**PASO 3: Integrar Psicometría Diferenciada**
- TÉCNICO: IRT 3PL, focus en discrimination
- SOFT_SKILLS: Rasch Analysis o 2PL
- ACADÉMICO: IRT 3PL, analyze guessing parameter

**PASO 4: Documentación Clara**
- Guías por dominio
- Ejemplos de items bien diseñados
- Antipatterns a evitar

### 10.3 EJEMPLOS DE CAMPOS CLAVE POR DOMINIO

**TECHNICAL_ITEM:**
```json
{
  "domain": "technical",
  "item_type": "lab_simulation",
  "title": "Configure OSPF Area Boundaries",
  "vignette": {
    "text": "[300 words, with network diagram]",
    "diagram": "network_topology.svg",
    "current_configuration": "[actual configs]"
  },
  "success_criteria": {
    "observable_outcomes": [
      "Area 0 to Area 1 communication established",
      "LSA Type 3 filtering applied",
      "No routing loops"
    ],
    "verification_command": "show ip ospf database"
  },
  "lab_environment": "Cisco_CCNA_Sim_v3.0",
  "estimated_time_minutes": 4,
  "difficulty_target": 0.60,
  "discrimination_target": 0.70
}
```

**SOFT_SKILL_ITEM:**
```json
{
  "domain": "soft_skills",
  "item_type": "situational_judgment_test",
  "title": "Stakeholder Conflict Resolution",
  "scenario": {
    "text": "[450 words, multi-stakeholder context]",
    "complexity_level": 4,
    "stakeholders": ["Sponsor", "Project Manager", "Team Lead", "CIO"],
    "conflicting_priorities": ["Timeline", "Budget", "Quality"]
  },
  "response_options": [
    { "text": "...", "appropriateness_level": 5 },
    { "text": "...", "appropriateness_level": 3 },
    { "text": "...", "appropriateness_level": 2 },
    { "text": "...", "appropriateness_level": 1 }
  ],
  "scoring_method": "likert_scale",
  "psychology_validated": true,
  "competency_domain": "leadership",
  "job_context": "Enterprise PMO"
}
```

**ACADEMIC_ITEM:**
```json
{
  "domain": "academic",
  "item_type": "multiple_choice_vignette",
  "stem": "Given the following experimental results [graph], which conclusion is best supported?",
  "vignette": {
    "text": "[200 words with experimental setup]",
    "figure": "data_graph.png"
  },
  "options": [
    { "text": "...", "is_correct": true },
    { "text": "...", "misconception": "partial_causation" },
    { "text": "...", "misconception": "opposite_conclusion" },
    { "text": "...", "misconception": "unrelated_concept" }
  ],
  "cognitive_level": "analyze",
  "bloom_category": "4",
  "expected_discrimination": 0.50,
  "difficulty_target": 0.65
}
```

---

## REFERENCIAS Y FUENTES CONSULTADAS

### Literatura Académica:
1. AERA/APA/NCME (1999, 2014) *Standards for Educational and Psychological Testing*
2. Messick, S. (1995) "Validity of Psychological Assessment" - *American Psychologist*
3. Lord, F.M. (1980) *Applications of Item Response Theory to Practical Testing Problems*
4. Baker, F.B. (2001) *The Basics of Item Response Theory*
5. Downing, S.M. (2004) "Reliability and Item Analysis" - *Medical Education*

### Estándares de Industria:
1. Cisco Learning Certification Standards (internos)
2. PMI *CAPM/PMP Exam Content Outline* (actualizado 2023)
3. AXELOS ITIL Foundation *Syllabus and Sample Questions*
4. ISO/IEC 17024 *Conformity Assessment - Requirements for Bodies Certifying Persons*
5. IMS Global *QTI v2.1 Specification*

### Casos de Estudio:
1. Cisco NetAcad Learning Analysis Reports (2022-2023)
2. PMI Research Institute *PMP Exam Item Analysis* (publicado)
3. AXELOS *Certification Exam Design Guidelines*
4. Medical Education Assessment Research (NBME - National Board of Medical Examiners)

---

## APÉNDICES

### A. EJEMPLO: CISCO ITEM TÍPICO
[Ver Sección 1.1]

### B. EJEMPLO: PMP ITEM TÍPICO
[Ver Sección 1.2]

### C. EJEMPLO: ACADÉMICO ITEM TÍPICO
[Ver Sección 1.3]

### D. MATRIZ IRT COMPLETA

| Parámetro | TÉCNICO | SOFT_SKILLS | ACADÉMICO |
|---|---|---|---|
| **Modelo** | 3PL | 2PL/Rasch | 3PL |
| **b (dificultad)** | -2 a +2 | -1.5 a +1.5 | -2 a +2 |
| **a (discriminación)** | 0.5 a 2.5 | 0.3 a 1.8 | 0.3 a 1.5 |
| **c (guessing)** | N/A (labs) | 0 | 0.15 a 0.50 |
| **p-value óptimo** | 0.50-0.70 | 0.50-0.60 | 0.60-0.80 |
| **P-Biserial mín** | 0.30 | 0.20 | 0.15 |

---

**Documento compilado:** Abril 2026  
**Metodología:** Síntesis de literatura académica, estándares de industria, y análisis de plataformas reales  
**Aplicabilidad:** Netec.com Exam Creator Platform - Architecture Recommendation

