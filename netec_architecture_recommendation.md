# NETEC.COM EXAM CREATOR PLATFORM
## Architectural Recommendation: Domain-Differentiated Specification

**Document Status:** Final Recommendation  
**Date:** April 2026  
**For:** Gabriel (Netec.com Technical Architecture)

---

## EXECUTIVE SUMMARY

### The Finding

Based on systematic analysis of assessment practices across technical certifications (Cisco, AWS, Microsoft), soft skills/behavioral programs (PMP, ITIL, Scrum), and academic institutions, **there is NO single universal specification for exam items**.

Each domain requires **fundamentally different** approaches to:
- Item structure and types
- Scoring mechanisms
- Psychometric validation
- Review processes
- Standards compliance

### The Recommendation

**Implement a THREE-LAYER SPECIFICATION ARCHITECTURE:**

```
┌─────────────────────────────────────────────────────────────┐
│           NETEC EXAM CREATOR - UNIFIED PLATFORM             │
├─────────────────────────────────────────────────────────────┤
│  LAYER 1: Core Schema (Domain-Agnostic)                     │
│  ├─ Basic metadata (id, title, version, language)           │
│  ├─ Universal validations (required fields, character limits)│
│  ├─ LMS interoperability (xAPI, SCORM compliance)           │
│  └─ Security & audit trail                                  │
├─────────────────────────────────────────────────────────────┤
│  LAYER 2: Domain Extensions (Auto-loaded based on domain)   │
│  ├─ TECHNICAL_SPEC.json                                     │
│  ├─ SOFT_SKILLS_SPEC.json                                   │
│  └─ ACADEMIC_SPEC.json                                      │
├─────────────────────────────────────────────────────────────┤
│  LAYER 3: Custom Extensions (Per organization, optional)    │
│  └─ Custom validators, scoring methods, metadata fields     │
└─────────────────────────────────────────────────────────────┘
```

**Benefit:** Single platform, three specialized pathways. No breaking changes when adding new domains.

---

## SECTION 1: SPECIFICATION LAYER DETAILS

### LAYER 1: CORE SCHEMA (Universal Fields)

**File:** `spec/core.json`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "NETEC Exam Creator - Core Schema",
  "type": "object",
  "required": ["id", "title", "domain", "item_type", "content"],
  "properties": {
    "metadata": {
      "type": "object",
      "properties": {
        "id": {
          "type": "string",
          "pattern": "^[A-Z]{3}\\d{8}$",
          "description": "Unique identifier (e.g., TNS20260415)"
        },
        "title": {
          "type": "string",
          "minLength": 10,
          "maxLength": 200,
          "description": "Item title"
        },
        "domain": {
          "type": "string",
          "enum": ["technical", "soft_skills", "academic"],
          "description": "Domain classification (triggers LAYER 2 validation)"
        },
        "item_type": {
          "type": "string",
          "description": "Item type (see LAYER 2 for domain-specific types)"
        },
        "version": {
          "type": "string",
          "pattern": "^\\d+\\.\\d+\\.\\d+$"
        },
        "language": {
          "type": "string",
          "enum": ["en", "es", "fr", "pt", "de"],
          "default": "en"
        },
        "created_at": {
          "type": "string",
          "format": "date-time"
        },
        "created_by": {
          "type": "string",
          "description": "Creator user ID"
        },
        "last_modified": {
          "type": "string",
          "format": "date-time"
        },
        "last_modified_by": {
          "type": "string"
        }
      }
    },
    "content": {
      "type": "object",
      "properties": {
        "body": {
          "type": "string",
          "minLength": 20,
          "description": "Main question/stem text"
        },
        "formatting": {
          "type": "string",
          "enum": ["plain_text", "markdown", "html"],
          "default": "markdown"
        }
      }
    },
    "taxonomy": {
      "type": "object",
      "properties": {
        "subject": {
          "type": "string",
          "description": "e.g., 'Network Routing', 'Project Scope Management'"
        },
        "subtopic": {
          "type": "string"
        },
        "keywords": {
          "type": "array",
          "items": {"type": "string"}
        }
      }
    },
    "rights_management": {
      "type": "object",
      "properties": {
        "owner_organization": {
          "type": "string"
        },
        "creator_id": {
          "type": "string"
        },
        "license": {
          "type": "string",
          "enum": ["proprietary", "cc-by", "cc-by-sa", "public_domain"]
        },
        "sharing_permissions": {
          "type": "string",
          "enum": ["private", "organization", "public"]
        }
      }
    },
    "audit": {
      "type": "object",
      "properties": {
        "change_history": {
          "type": "array",
          "items": {
            "type": "object",
            "properties": {
              "timestamp": {"type": "string", "format": "date-time"},
              "changed_by": {"type": "string"},
              "change_description": {"type": "string"}
            }
          }
        }
      }
    }
  }
}
```

---

### LAYER 2A: TECHNICAL_SPEC

**File:** `spec/technical.json`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "NETEC Technical Certification Specification",
  "type": "object",
  "description": "Extended specification for technical domains (Cisco, AWS, Microsoft, etc.)",
  "properties": {
    "item_types": {
      "type": "object",
      "properties": {
        "lab_simulation": {
          "type": "object",
          "description": "Interactive lab environment",
          "properties": {
            "enabled": {"type": "boolean", "default": true},
            "required_fields": [
              "environment_config", "success_criteria", "lab_platform"
            ],
            "properties": {
              "lab_platform": {
                "type": "string",
                "enum": [
                  "cisco_netlab",
                  "aws_immersion_labs",
                  "microsoft_learn_labs",
                  "generic_simulation"
                ],
                "description": "Lab platform used"
              },
              "environment_config": {
                "type": "string",
                "description": "Initial environment state (JSON/YAML config)"
              },
              "success_criteria": {
                "type": "array",
                "minItems": 1,
                "items": {
                  "type": "object",
                  "properties": {
                    "criterion": {"type": "string"},
                    "verification_method": {
                      "type": "string",
                      "enum": [
                        "command_output_match",
                        "config_file_validation",
                        "network_behavior_test",
                        "automated_script"
                      ]
                    },
                    "expected_result": {"type": "string"}
                  }
                }
              },
              "max_attempts": {
                "type": "integer",
                "default": 3,
                "minimum": 1
              },
              "estimated_time_minutes": {
                "type": "integer",
                "minimum": 1,
                "maximum": 30
              },
              "scoring_method": {
                "type": "string",
                "enum": ["binary", "partial_credit_checklist", "rubric"],
                "default": "binary"
              },
              "hints_available": {
                "type": "boolean",
                "default": false
              }
            }
          }
        },
        "troubleshooting_scenario": {
          "type": "object",
          "description": "Scenario with error state, diagnosis required",
          "properties": {
            "current_state_description": {
              "type": "string",
              "minLength": 100,
              "description": "What's working, what's broken"
            },
            "error_symptoms": {
              "type": "array",
              "items": {"type": "string"},
              "description": "Observable errors/symptoms"
            },
            "constraints": {
              "type": "array",
              "items": {"type": "string"},
              "description": "Can/cannot touch, business rules"
            },
            "diagnostic_depth": {
              "type": "string",
              "enum": ["root_cause_analysis", "symptom_identification", "solution_verification"],
              "description": "Level of troubleshooting required"
            }
          }
        },
        "vignette_multiple_choice": {
          "type": "object",
          "description": "Complex scenario with MCQ",
          "properties": {
            "vignette": {
              "type": "object",
              "required": ["text"],
              "properties": {
                "text": {
                  "type": "string",
                  "minLength": 200,
                  "maxLength": 400,
                  "description": "Contextual information (200-400 words for technical)"
                },
                "diagrams": {
                  "type": "array",
                  "items": {
                    "type": "object",
                    "properties": {
                      "description": {"type": "string"},
                      "format": {
                        "type": "string",
                        "enum": ["svg", "png", "ascii_art"]
                      },
                      "alt_text": {"type": "string"}
                    }
                  }
                },
                "configuration_snippets": {
                  "type": "array",
                  "items": {
                    "type": "object",
                    "properties": {
                      "device": {"type": "string"},
                      "config_type": {
                        "type": "string",
                        "enum": ["running-config", "startup-config", "output"]
                      },
                      "content": {"type": "string"},
                      "language": {
                        "type": "string",
                        "enum": ["cisco_ios", "json", "yaml", "sql"]
                      }
                    }
                  }
                }
              }
            },
            "stem": {
              "type": "string",
              "minLength": 30,
              "maxLength": 80,
              "description": "Lead-in question"
            },
            "options": {
              "type": "array",
              "minItems": 4,
              "maxItems": 5,
              "items": {
                "type": "object",
                "properties": {
                  "text": {"type": "string"},
                  "is_correct": {"type": "boolean"},
                  "error_pattern": {
                    "type": "string",
                    "enum": [
                      "partial_syntax",
                      "opposite_result",
                      "correct_command_wrong_context",
                      "common_mistake"
                    ],
                    "description": "Why this distractor exists (for analysis)"
                  }
                }
              }
            }
          }
        }
      }
    },
    "psychometric_properties": {
      "type": "object",
      "properties": {
        "irt_model": {
          "type": "string",
          "enum": ["1PL", "2PL", "3PL"],
          "default": "3PL",
          "description": "Item Response Theory model"
        },
        "target_difficulty": {
          "type": "object",
          "properties": {
            "p_value_min": {"type": "number", "minimum": 0, "maximum": 1},
            "p_value_max": {"type": "number", "minimum": 0, "maximum": 1},
            "description": {
              "type": "string",
              "default": "Difficulty parameter (p-value). Technical items typically 0.50-0.70"
            }
          }
        },
        "target_discrimination": {
          "type": "object",
          "properties": {
            "a_min": {"type": "number", "minimum": 0},
            "a_max": {"type": "number"},
            "description": {
              "type": "string",
              "default": "Discrimination index. Technical items target a > 0.60"
            }
          }
        },
        "guessing_consideration": {
          "type": "string",
          "enum": ["applicable_mcq_only", "not_applicable_labs"],
          "description": "Technical labs: guessing impossible. MCQ: c parameter in 3PL"
        }
      }
    },
    "quality_assurance": {
      "type": "object",
      "properties": {
        "sme_review_required": {
          "type": "boolean",
          "default": true,
          "description": "Technical Subject Matter Expert review mandatory"
        },
        "lab_tested": {
          "type": "boolean",
          "description": "Lab items must be tested in actual environment"
        },
        "discrimination_analysis": {
          "type": "boolean",
          "default": true,
          "description": "Item must pass discrimination threshold (a > 0.60)"
        },
        "technical_accuracy_checklist": {
          "type": "array",
          "items": {
            "type": "object",
            "properties": {
              "check": {"type": "string"},
              "passed": {"type": "boolean"},
              "reviewer": {"type": "string"}
            }
          }
        }
      }
    }
  }
}
```

---

### LAYER 2B: SOFT_SKILLS_SPEC

**File:** `spec/soft_skills.json`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "NETEC Soft Skills / Behavioral Specification",
  "type": "object",
  "description": "Extended specification for behavioral/soft skills domains (PMP, ITIL, SCRUM, etc.)",
  "properties": {
    "item_types": {
      "type": "object",
      "properties": {
        "situational_judgment_test": {
          "type": "object",
          "description": "SJT with scenario and judgment call",
          "properties": {
            "scenario": {
              "type": "object",
              "required": ["narrative"],
              "properties": {
                "narrative": {
                  "type": "string",
                  "minLength": 300,
                  "maxLength": 600,
                  "description": "Complex organizational/project context (300-600 words)"
                },
                "stakeholders": {
                  "type": "array",
                  "minItems": 3,
                  "items": {
                    "type": "object",
                    "properties": {
                      "role": {"type": "string"},
                      "position": {"type": "string"},
                      "interests": {"type": "array", "items": {"type": "string"}}
                    }
                  }
                },
                "conflicting_priorities": {
                  "type": "array",
                  "minItems": 2,
                  "items": {"type": "string"},
                  "description": "Intentional conflicts (must be present)"
                },
                "ambiguity_level": {
                  "type": "string",
                  "enum": ["low", "moderate", "high"],
                  "description": "Realistic scenarios have some ambiguity"
                },
                "organizational_context": {
                  "type": "string",
                  "description": "Industry, company size, maturity level"
                }
              }
            },
            "question": {
              "type": "string",
              "minLength": 20,
              "maxLength": 100,
              "description": "What should you do FIRST / MOST IMPORTANT / BEST action"
            },
            "response_options": {
              "type": "array",
              "minItems": 4,
              "maxItems": 5,
              "items": {
                "type": "object",
                "properties": {
                  "text": {
                    "type": "string",
                    "minLength": 50,
                    "maxLength": 150
                  },
                  "appropriateness_level": {
                    "type": "integer",
                    "minimum": 1,
                    "maximum": 5,
                    "description": "5=Best, 4=Good, 3=Acceptable, 2=Poor, 1=Inappropriate"
                  },
                  "rationale": {
                    "type": "string",
                    "description": "Why this level of appropriateness (internal only)"
                  },
                  "competencies_tested": {
                    "type": "array",
                    "items": {"type": "string"},
                    "description": "e.g., ['Leadership', 'Stakeholder Management', 'Decision Making']"
                  }
                }
              }
            },
            "scoring_method": {
              "type": "string",
              "enum": ["best_answer", "likert_scale", "ranking"],
              "default": "best_answer",
              "description": "How responses are scored"
            }
          }
        },
        "scenario_vignette": {
          "type": "object",
          "description": "Extended scenario with MCQ",
          "properties": {
            "scenario": {
              "type": "string",
              "minLength": 300,
              "maxLength": 600
            },
            "stem": {
              "type": "string"
            },
            "options": {
              "type": "array",
              "items": {
                "type": "object",
                "properties": {
                  "text": {"type": "string"},
                  "is_best": {"type": "boolean"},
                  "reasoning_quality": {
                    "type": "string",
                    "enum": ["sound", "partial", "flawed"]
                  }
                }
              }
            }
          }
        }
      }
    },
    "psychometric_properties": {
      "type": "object",
      "properties": {
        "irt_model": {
          "type": "string",
          "enum": ["2PL", "Rasch"],
          "default": "Rasch",
          "description": "Soft skills: Guessing not applicable, so 2PL or Rasch preferred"
        },
        "target_difficulty": {
          "type": "object",
          "properties": {
            "p_value_min": {"type": "number", "default": 0.50},
            "p_value_max": {"type": "number", "default": 0.60},
            "description": {
              "type": "string",
              "default": "Soft skills items: 0.50-0.60 (more challenging than academic)"
            }
          }
        },
        "target_discrimination": {
          "type": "object",
          "properties": {
            "a_min": {"type": "number", "default": 0.40},
            "a_max": {"type": "number"},
            "description": {
              "type": "string",
              "default": "Soft skills: a > 0.40. Lower than technical due to multidimensionality"
            }
          }
        },
        "multidimensionality_accepted": {
          "type": "boolean",
          "default": true,
          "description": "Soft skills items often measure multiple constructs"
        },
        "cronbach_alpha_target": {
          "type": "number",
          "minimum": 0.70,
          "default": 0.75,
          "description": "Internal consistency target"
        }
      }
    },
    "quality_assurance": {
      "type": "object",
      "properties": {
        "sme_review_required": {
          "type": "boolean",
          "default": true,
          "description": "Domain expert (PM, Change Manager, etc.)"
        },
        "psychology_review_required": {
          "type": "boolean",
          "default": true,
          "description": "I/O Psychologist or Assessment Specialist review"
        },
        "job_analysis_alignment": {
          "type": "string",
          "description": "Scenario must align with actual job requirements (from job analysis)"
        },
        "behavioral_validation": {
          "type": "boolean",
          "default": false,
          "description": "Ideally, correlate with actual on-the-job behavior"
        },
        "reviewer_checklist": {
          "type": "array",
          "items": {
            "type": "object",
            "properties": {
              "item": {"type": "string"},
              "status": {"type": "string", "enum": ["pass", "fail", "conditional"]},
              "reviewer": {"type": "string"}
            }
          }
        }
      }
    }
  }
}
```

---

### LAYER 2C: ACADEMIC_SPEC

**File:** `spec/academic.json`

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "NETEC Academic Specification",
  "type": "object",
  "description": "Extended specification for academic/knowledge assessment domains",
  "properties": {
    "item_types": {
      "type": "object",
      "properties": {
        "multiple_choice": {
          "type": "object",
          "properties": {
            "stem": {
              "type": "string",
              "minLength": 20,
              "maxLength": 50,
              "description": "Concise question (academic MCQ typically brief)"
            },
            "options": {
              "type": "array",
              "minItems": 3,
              "maxItems": 5,
              "items": {
                "type": "object",
                "properties": {
                  "text": {"type": "string"},
                  "is_correct": {"type": "boolean"},
                  "misconception": {
                    "type": "string",
                    "enum": [
                      "common_student_error",
                      "plausible_but_wrong",
                      "partial_knowledge",
                      "opposite_conclusion"
                    ],
                    "description": "Why this wrong answer is included"
                  }
                }
              }
            },
            "guessing_probability": {
              "type": "number",
              "description": "Auto-calculated: 1 / num_options"
            }
          }
        },
        "multiple_choice_vignette": {
          "type": "object",
          "description": "MCQ with context (100-300 words)",
          "properties": {
            "vignette": {
              "type": "object",
              "properties": {
                "text": {
                  "type": "string",
                  "minLength": 100,
                  "maxLength": 300,
                  "description": "Case study, experiment, or scenario"
                },
                "figures": {
                  "type": "array",
                  "items": {
                    "type": "object",
                    "properties": {
                      "caption": {"type": "string"},
                      "data": {"type": "string"}
                    }
                  }
                }
              }
            },
            "stem": {
              "type": "string",
              "minLength": 20,
              "maxLength": 80
            },
            "options": {
              "type": "array",
              "minItems": 4,
              "maxItems": 5
            }
          }
        },
        "short_answer": {
          "type": "object",
          "properties": {
            "prompt": {
              "type": "string",
              "minLength": 20,
              "maxLength": 200
            },
            "answer_length_limit": {
              "type": "integer",
              "default": 200,
              "description": "Maximum words for response"
            },
            "rubric": {
              "type": "array",
              "minItems": 1,
              "items": {
                "type": "object",
                "properties": {
                  "criterion": {"type": "string"},
                  "points": {"type": "number"},
                  "description": {"type": "string"}
                }
              }
            },
            "scoring_method": {
              "type": "string",
              "enum": ["point_based", "holistic", "analytic"],
              "default": "point_based"
            }
          }
        },
        "essay": {
          "type": "object",
          "properties": {
            "prompt": {
              "type": "string",
              "minLength": 50,
              "maxLength": 500
            },
            "word_count": {
              "type": "object",
              "properties": {
                "minimum": {"type": "integer", "default": 500},
                "maximum": {"type": "integer", "default": 2000}
              }
            },
            "rubric": {
              "type": "array",
              "minItems": 3,
              "items": {
                "type": "object",
                "properties": {
                  "dimension": {"type": "string"},
                  "levels": {
                    "type": "array",
                    "items": {
                      "type": "object",
                      "properties": {
                        "level": {"type": "string"},
                        "description": {"type": "string"},
                        "points": {"type": "number"}
                      }
                    }
                  }
                }
              }
            },
            "inter_rater_reliability_target": {
              "type": "number",
              "minimum": 0.65,
              "default": 0.75,
              "description": "Kappa or other reliability metric"
            }
          }
        }
      }
    },
    "psychometric_properties": {
      "type": "object",
      "properties": {
        "irt_model": {
          "type": "string",
          "enum": ["1PL", "2PL", "3PL"],
          "default": "3PL",
          "description": "Academic: 3PL standard (includes guessing parameter)"
        },
        "bloom_taxonomy": {
          "type": "string",
          "enum": [
            "remember",
            "understand",
            "apply",
            "analyze",
            "evaluate",
            "create"
          ],
          "description": "Cognitive level (Bloom's 2001 Revision)"
        },
        "target_difficulty": {
          "type": "object",
          "properties": {
            "p_value_min": {"type": "number", "default": 0.60},
            "p_value_max": {"type": "number", "default": 0.80},
            "description": {
              "type": "string",
              "default": "Academic items: 0.60-0.80 (easier than other domains)"
            }
          }
        },
        "target_discrimination": {
          "type": "object",
          "properties": {
            "a_min": {"type": "number", "default": 0.30},
            "description": {
              "type": "string",
              "default": "Academic: a > 0.30. Lower than technical/soft skills"
            }
          }
        },
        "guessing_parameter": {
          "type": "object",
          "properties": {
            "c_min": {"type": "number", "default": 0.15},
            "c_max": {"type": "number", "default": 0.50},
            "description": {
              "type": "string",
              "default": "For 4-option MCQ, c typically 0.20-0.30; for 5-option, 0.15-0.25"
            }
          }
        },
        "cronbach_alpha_target": {
          "type": "number",
          "minimum": 0.75,
          "default": 0.80,
          "description": "Internal consistency for exam"
        }
      }
    },
    "quality_assurance": {
      "type": "object",
      "properties": {
        "content_validity": {
          "type": "string",
          "description": "Alignment with learning objectives, curriculum standards"
        },
        "peer_review_required": {
          "type": "boolean",
          "default": true,
          "description": "Faculty/expert review of content and alignment"
        },
        "essay_rubric_validation": {
          "type": "boolean",
          "default": true,
          "description": "Rubric must be clear, measurable, and validated across raters"
        },
        "common_misconceptions": {
          "type": "array",
          "items": {"type": "string"},
          "description": "List of typical wrong answers (for designing distractors)"
        }
      }
    }
  }
}
```

---

## SECTION 2: VALIDATION LOGIC IMPLEMENTATION

### Auto-Detection & Validation Flow

```javascript
// Pseudo-code: netec-exam-creator/validators/item_validator.js

class ItemValidator {
  
  constructor() {
    this.coreSchema = require('./spec/core.json');
    this.domainSchemas = {
      'technical': require('./spec/technical.json'),
      'soft_skills': require('./spec/soft_skills.json'),
      'academic': require('./spec/academic.json')
    };
  }

  validateItem(itemData) {
    // Step 1: Validate against Core schema
    const coreErrors = this.validateAgainstSchema(itemData, this.coreSchema);
    if (coreErrors.length > 0) {
      return { status: 'FAILED', errors: coreErrors };
    }

    // Step 2: Detect domain (from metadata or infer from item_type)
    const domain = itemData.metadata.domain || this.inferDomain(itemData);

    // Step 3: Load domain-specific schema
    const domainSchema = this.domainSchemas[domain];
    if (!domainSchema) {
      return { status: 'FAILED', errors: [`Unknown domain: ${domain}`] };
    }

    // Step 4: Validate against domain schema
    const domainErrors = this.validateAgainstSchema(itemData, domainSchema);
    
    // Step 5: Domain-specific business logic
    const logicErrors = this.validateDomainLogic(itemData, domain);

    // Step 6: Psychometric validation
    const psychErrors = this.validatePsychometric(itemData, domain);

    // Compile results
    return {
      status: (coreErrors.length + domainErrors.length + logicErrors.length + psychErrors.length === 0) ? 'PASSED' : 'FAILED',
      domain: domain,
      errors: [...coreErrors, ...domainErrors, ...logicErrors, ...psychErrors],
      warnings: this.generateWarnings(itemData, domain),
      recommendations: this.generateRecommendations(itemData, domain)
    };
  }

  inferDomain(itemData) {
    const itemType = itemData.metadata.item_type;
    
    if (['lab_simulation', 'lab_hands_on', 'troubleshooting_scenario', 'vignette_multiple_choice_technical'].includes(itemType)) {
      return 'technical';
    }
    if (['situational_judgment_test', 'scenario_vignette', 'case_study_analysis'].includes(itemType)) {
      return 'soft_skills';
    }
    if (['multiple_choice', 'multiple_choice_vignette', 'short_answer', 'essay'].includes(itemType)) {
      return 'academic';
    }
    
    throw new Error(`Cannot infer domain for item_type: ${itemType}`);
  }

  validateDomainLogic(itemData, domain) {
    const errors = [];

    if (domain === 'technical') {
      // Lab must have success criteria
      if (itemData.item_type === 'lab_simulation' && !itemData.content.lab.success_criteria) {
        errors.push('Lab simulation MUST have success_criteria');
      }
      
      // Vignette must have diagram for technical items
      if (itemData.content.vignette && !itemData.content.vignette.diagrams) {
        errors.push('WARNING: Technical vignettes should include diagrams (best practice)');
      }
    }

    if (domain === 'soft_skills') {
      // Scenario must have conflicting priorities
      if (!itemData.content.scenario.conflicting_priorities || itemData.content.scenario.conflicting_priorities.length < 2) {
        errors.push('Soft skills scenario MUST have conflicting priorities (2 or more)');
      }
      
      // Must have multiple stakeholders
      if (!itemData.content.scenario.stakeholders || itemData.content.scenario.stakeholders.length < 3) {
        errors.push('Soft skills scenario MUST have 3+ stakeholders');
      }
    }

    if (domain === 'academic') {
      // MCQ must have 4-5 options (no fewer than 4)
      if (itemData.item_type === 'multiple_choice') {
        const optionCount = itemData.content.options.length;
        if (optionCount < 4) {
          errors.push(`MCQ must have 4+ options (found ${optionCount})`);
        }
      }
      
      // Essay must have clear rubric
      if (itemData.item_type === 'essay' && (!itemData.content.rubric || itemData.content.rubric.length < 3)) {
        errors.push('Essay MUST have 3+ rubric dimensions');
      }
    }

    return errors;
  }

  validatePsychometric(itemData, domain) {
    const errors = [];

    const psychProps = this.domainSchemas[domain].properties.psychometric_properties;

    // Check target difficulty setting
    if (itemData.psychometric && itemData.psychometric.expected_difficulty) {
      const diff = itemData.psychometric.expected_difficulty;
      const minDiff = psychProps.properties.target_difficulty.properties.p_value_min.default;
      const maxDiff = psychProps.properties.target_difficulty.properties.p_value_max.default;

      if (diff < minDiff || diff > maxDiff) {
        errors.push(
          `Expected difficulty ${diff} outside typical range [${minDiff}, ${maxDiff}] for domain '${domain}'`
        );
      }
    }

    // Discrimination target check
    if (itemData.psychometric && itemData.psychometric.expected_discrimination) {
      const disc = itemData.psychometric.expected_discrimination;
      const minDisc = psychProps.properties.target_discrimination.properties.a_min.default;

      if (disc < minDisc) {
        errors.push(
          `Expected discrimination ${disc} below minimum ${minDisc} for domain '${domain}'`
        );
      }
    }

    return errors;
  }

  generateWarnings(itemData, domain) {
    const warnings = [];

    // Domain-specific warnings
    if (domain === 'technical') {
      if (itemData.item_type === 'lab_simulation') {
        if (!itemData.content.lab.lab_tested) {
          warnings.push('Lab item should be tested in actual environment before deployment');
        }
      }
    }

    if (domain === 'soft_skills') {
      if (!itemData.quality_assurance?.psychology_review_required) {
        warnings.push('Soft skills items benefit from psychology/I.O. expert review');
      }
    }

    if (domain === 'academic') {
      const optionCount = itemData.content.options?.length || 0;
      if (optionCount === 4) {
        warnings.push('Consider using 5 options to reduce guessing advantage (c parameter)');
      }
    }

    return warnings;
  }

  generateRecommendations(itemData, domain) {
    const recs = [];

    if (domain === 'technical' && itemData.item_type === 'vignette_multiple_choice_technical') {
      recs.push('Consider adding a diagram to improve contextual clarity');
      recs.push('Ensure distractors represent real errors (not just wrong syntax)');
    }

    if (domain === 'soft_skills') {
      recs.push('Have SME + Psychologist review for appropriateness rating consistency');
    }

    if (domain === 'academic' && itemData.item_type === 'essay') {
      recs.push('Validate rubric with 2+ independent raters (test inter-rater reliability)');
    }

    return recs;
  }

  // Helper: JSON Schema validation
  validateAgainstSchema(data, schema) {
    // Use ajv library or similar
    const ajv = require('ajv');
    const validator = new ajv();
    const valid = validator.validate(schema, data);
    return valid ? [] : validator.errors;
  }
}

module.exports = ItemValidator;
```

---

## SECTION 3: DATABASE SCHEMA

```sql
-- Items table
CREATE TABLE exam_items (
  id VARCHAR(20) PRIMARY KEY,
  title VARCHAR(255) NOT NULL,
  domain ENUM('technical', 'soft_skills', 'academic') NOT NULL,
  item_type VARCHAR(50) NOT NULL,
  version VARCHAR(10) NOT NULL,
  language VARCHAR(10) DEFAULT 'en',
  content LONGTEXT NOT NULL,  -- JSON serialized
  metadata LONGTEXT,  -- JSON serialized
  psychometric_properties LONGTEXT,  -- JSON serialized
  quality_assurance LONGTEXT,  -- JSON serialized
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  created_by VARCHAR(100) NOT NULL,
  last_modified DATETIME ON UPDATE CURRENT_TIMESTAMP,
  last_modified_by VARCHAR(100),
  owner_organization VARCHAR(100),
  sharing_permissions ENUM('private', 'organization', 'public') DEFAULT 'private',
  status ENUM('draft', 'review', 'approved', 'deprecated') DEFAULT 'draft',
  INDEX idx_domain (domain),
  INDEX idx_item_type (item_type),
  INDEX idx_owner (owner_organization)
);

-- Validation log table
CREATE TABLE item_validation_log (
  id INT AUTO_INCREMENT PRIMARY KEY,
  item_id VARCHAR(20),
  domain VARCHAR(50),
  validation_result JSON,  -- {status, errors, warnings, recommendations}
  validator_name VARCHAR(100),
  validation_timestamp DATETIME DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (item_id) REFERENCES exam_items(id)
);

-- Review assignments (for QA workflow)
CREATE TABLE item_reviews (
  id INT AUTO_INCREMENT PRIMARY KEY,
  item_id VARCHAR(20),
  reviewer_id VARCHAR(100),
  reviewer_role ENUM('sme', 'psychologist', 'editor') NOT NULL,
  domain VARCHAR(50),
  status ENUM('pending', 'in_progress', 'approved', 'rejected') DEFAULT 'pending',
  comments LONGTEXT,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  completed_at DATETIME,
  FOREIGN KEY (item_id) REFERENCES exam_items(id)
);
```

---

## SECTION 4: IMPLEMENTATION ROADMAP

### Phase 1: Foundation (Weeks 1-3)
- [ ] Implement LAYER 1 (Core Schema)
- [ ] Implement LAYER 2A (Technical Spec)
- [ ] Create base validators
- [ ] Unit tests for validators

### Phase 2: Soft Skills & Academic (Weeks 4-6)
- [ ] Implement LAYER 2B (Soft Skills Spec)
- [ ] Implement LAYER 2C (Academic Spec)
- [ ] Extend validators
- [ ] Integration tests

### Phase 3: QA & Auto-Detection (Weeks 7-8)
- [ ] Build domain auto-detection logic
- [ ] Implement validation workflow UI
- [ ] Create review assignment system
- [ ] Beta testing with users

### Phase 4: Documentation & Launch (Week 9)
- [ ] Write user guides per domain
- [ ] Create item examples (from this research)
- [ ] Train creators on domain-specific best practices
- [ ] Production deployment

---

## SECTION 5: KEY DECISION MATRICES

### When to Use Each Domain Classification

```
DOMAIN: TECHNICAL ✓ When:
├─ Item assesses SKILL (not knowledge)
├─ Lab/hands-on environment is available
├─ Success is objectively verifiable
├─ IRT 3PL with high discrimination expected
└─ Certification body: Cisco, AWS, Microsoft, CompTIA

DOMAIN: SOFT_SKILLS ✓ When:
├─ Item assesses JUDGMENT (not skill)
├─ Scenario has multiple stakeholders
├─ Conflicting priorities present
├─ "Best answer" requires professional judgment
└─ Certification body: PMI, AXELOS, Scrum.org, etc.

DOMAIN: ACADEMIC ✓ When:
├─ Item assesses KNOWLEDGE (recall/comprehension/application)
├─ Objective correct answer exists
├─ Can be multiple choice or essay
├─ IRT 3PL with guessing parameter critical
└─ Certification body: Universities, educational institutions
```

---

## SECTION 6: CRITICAL SUCCESS FACTORS

1. **Don't Force One Spec on All Domains**
   - A single rigid spec will fail for technical labs AND soft skills scenarios
   - Flexibility is non-negotiable

2. **Domain Auto-Detection Must Be Smart**
   - If creator selects item_type, auto-detect domain
   - If creator manually sets domain, validate item_type is compatible
   - Fail gracefully with clear error messages

3. **Psychometric Guidance Must Be Visible**
   - Show target difficulty/discrimination for each domain
   - Explain why they differ
   - Educate creators, don't just enforce

4. **Quality Assurance Workflow Must Differ**
   - TECHNICAL: SME review + lab testing
   - SOFT_SKILLS: SME + Psychologist review
   - ACADEMIC: Peer review + rubric validation
   - Different review checklists per domain

5. **Standards Compliance Must Be Built-In**
   - xAPI event generation (tracked by domain)
   - SCORM LMS export (works for all domains)
   - IMS-QTI export (with domain-specific parameters)

---

## CONCLUSION

This architecture enables **Netec.com to support all three assessment domains** without:
- Compromising quality standards for any domain
- Forcing creators into unnatural workflows
- Losing flexibility for future domains

**The recommendation: Implement the three-layer architecture with domain-specific validators and QA workflows.**

---

**Document Status:** Final Recommendation  
**Next Step:** Approve architectural direction and proceed to Phase 1 implementation  
**Owner:** Technical Architecture (Gabriel)

