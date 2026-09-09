## Notebooks

This directory contains the six Jupyter notebooks implementing the knowledge construction pipeline presented in the thesis.

The notebooks operationalize the three main knowledge-construction stages: **Semantic Onboarding**, **Ontological Unpacking**, and **Semantic Bridging**.

### Pipeline Overview

The implementation follows two initially independent paths.

The organizational knowledge path is implemented through Semantic Onboarding:

Organizational Artifacts
        |
        v
01 — Semantic Model Generation
        |
        v
Candidate Semantic Models
        |
        v
02 — TBox Bootstrapping
        |
        v
Frozen Vocabulary
        |
        v
03 — ABox Generation
        |
        v
Artifact-Specific ABoxes
        |
        v
04 — Ontology Projection
        |
        v
Formal Knowledge Model


In parallel, the decision semantics path is implemented through Ontological Unpacking:

Business Intent Specification
        |
        v
05 — Ontological Unpacking
        |
        v
Decision Model


The two knowledge spaces are subsequently connected through Semantic Bridging:

Decision Model + Formal Knowledge Model
                |
                v
06 — Semantic Bridging
                |
                v
Semantic Bridge Model


