# Content schema

Each module should be a standalone Markdown document with front matter containing:

- `id`: stable kebab-case identifier
- `title`: learner-facing title
- `domain`: one of the domain IDs in `curriculum/domains.json`
- `level`: foundation, intermediate, or advanced
- `prerequisites`: list of module IDs
- `objectives`: measurable learning outcomes
- `estimated_minutes`: realistic estimate
- `assessment`: knowledge-check or reporting task

## Lesson structure

1. Context and learning objectives
2. Concepts and terminology
3. Defensive relevance and common failure patterns
4. Safe, non-deployable examples or isolated-lab exercise brief
5. Verification and expected learning outcomes
6. Reporting and reflection

All exercises must be explicitly authorized and isolated. Do not publish operational instructions for compromising real systems, evading security controls, stealing credentials, or maintaining unauthorized access.
