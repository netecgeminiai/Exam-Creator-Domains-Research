# Exam Creator: Domains Research

Investigación especializada sobre cómo diseñar items (reactivos) de evaluación según el dominio: técnico, soft skills, y académico.

## 📚 Contenido

- **EXECUTIVE_SUMMARY.md** — Hallazgos clave en 5 páginas (comienza aquí)
- **research_assessment_domains.md** — Investigación profunda (30 páginas)
- **ejemplos_reales_items.md** — Items reales: Cisco, PMP, ITIL, Universidades (24 páginas)
- **netec_architecture_recommendation.md** — Arquitectura de tres capas con schemas JSON (40 páginas)
- **DECISION_MATRIX.md** — Árbol de decisión para seleccionar dominio
- **RECOMMENDATIONS_AT_A_GLANCE.txt** — Resumen accionable
- **INDEX.md** — Guía de navegación

## 🎯 Hallazgo Central

**No existe especificación universal.**

Items para **Cisco** (técnico) vs **PMP** (soft skills) vs **Académico** son fundamentalmente diferentes:

| Aspecto | TÉCNICO | SOFT SKILLS | ACADÉMICO |
|---------|---------|-------------|-----------|
| Discriminación | a > 0.60 | a > 0.40 | a > 0.30+ |
| Dificultad | p=0.50-0.70 | p=0.50-0.60 | p=0.60-0.80 |
| Modelo IRT | 3PL | Rasch/2PL | 3PL |
| Review | SME | SME + Psicólogo | Peer |
| Tipos | Labs, troubleshooting | Scenarios, SJT | MCQ, essays |

## 🏗️ Recomendación: Arquitectura de Tres Capas

```
Layer 1: CORE (Universal)
    ↓
Layer 2: DOMAIN EXTENSIONS (Técnico, Soft Skills, Académico)
    ↓
Layer 3: CUSTOM (Por organización: Cisco, PMI, etc)
```

## 📅 Roadmap (8-10 semanas)

- **Fase 1:** Core + Técnico
- **Fase 2:** Soft Skills + Académico  
- **Fase 3:** QA Workflow + Auto-detección
- **Fase 4:** Documentación + Launch

---

**Especialmente relevante para Netec.com** — que maneja Cisco, AWS, Microsoft (técnico) + PMP, ITIL, SCRUM (soft skills).

Generado: abril 2026
