# Content publishing workflow

## Source of truth

This repository is the canonical source for EOSP domains, modules, lesson Markdown, and assessment definitions. The frontend consumes an approved static snapshot in `src/content/lesson-library.json` while the platform is operating in standalone mode.

## Current curriculum snapshot

- Curriculum version: `0.2.0`
- Lesson index version: `0.4.0`
- Modules: 16
- Domains: VAPT, Enterprise Offensive Security, Red Team Operations, AI & LLM Security
- Detailed lesson files: 16

## Updating content

1. Edit the relevant module, lesson, or assessment in this repository.
2. Validate JSON files and check lesson metadata against `curriculum/lesson-index.json`.
3. Review content for clarity, accuracy, accessibility, authorization boundaries, and defensive learning outcomes.
4. Synchronize the approved Markdown lessons into the frontend's static lesson library.
5. Run content validation and the frontend production build.
6. Merge the content and frontend changes after both reviews pass.

The backend repository remains separate and is not updated or connected as part of the current standalone content/frontend phase. When server integration is approved later, assessment grading and learner records can be moved to the backend as a separate coordinated project.

## Assessment handling

Canonical assessment definitions are maintained separately from the frontend. The standalone frontend currently includes small local practice checks for interface demonstration. Their answers and scores are browser-side and are not secure or official assessment results. A future production assessment must use server-side answer storage and grading.

## Safety boundary

Lessons focus on concepts, defensive review, authorized local learning environments, safe validation, governance, and reporting. Red Team material uses synthetic events and tabletop exercises. Do not add instructions for attacking public systems, stealing credentials, evading monitoring, or deploying harmful tooling.

## Review checklist

- Confirm the module and lesson-index references are correct.
- Check technical accuracy, objectives, prerequisites, and estimated study time.
- Check that examples remain limited to authorized, controlled learning.
- Confirm there are no credentials, personal records, or secrets.
- Ensure reporting guidance separates confirmed facts from assumptions.
- Record clear reviewer notes explaining the decision.
