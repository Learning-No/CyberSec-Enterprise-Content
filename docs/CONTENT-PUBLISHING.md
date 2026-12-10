# Content publishing workflow

## Source of truth

This repository is the canonical source for EOSP domains, modules, lesson Markdown, and assessment definitions. The backend currently contains a versioned runtime snapshot in `app/content/` so the API can serve content without depending on a live GitHub request.

## Current published snapshot

- Curriculum version: `0.2.0`
- Modules: 16
- Domains: VAPT, Enterprise Offensive Security, Red Team Operations, AI & LLM Security
- Lessons: 16
- Published knowledge checks: web security foundations

## Updating content

1. Edit the relevant module, lesson, or assessment in this repository.
2. Validate JSON files and check lesson metadata against `curriculum/lesson-index.json`.
3. Review content for clarity, accuracy, authorization boundaries, and defensive learning outcomes.
4. Update the backend runtime snapshot in the same release.
5. Run backend tests and content validation.
6. Merge the content and backend pull requests together as one coordinated release.

## Learner assessment handling

Correct answers and explanations are stored server-side. The API returns only question IDs, prompts, and choices before submission. The server calculates the score and returns explanations after grading.

## Safety boundary

Lessons focus on concepts, defensive review, authorized local learning environments, safe validation, and reporting. Do not add instructions for attacking public systems, stealing credentials, evading monitoring, or deploying harmful tooling.

## Administrative approval gate

Instructor and administrator accounts can submit a content change proposal through the EOSP instructor workspace. A proposal records the module, proposed version, title, and change notes. Administrators can approve, reject, or request changes; each decision is recorded in the platform audit log.

Approval is a governance decision only. It does not modify this repository, merge a pull request, update the backend runtime snapshot, or publish a lesson automatically. The actual release still requires a reviewed change in this repository, synchronized backend content, validation, and a coordinated merge.

## Review checklist

- Confirm the module and proposed version are correct.
- Check technical accuracy and learning objectives.
- Check that examples remain limited to authorized, controlled learning.
- Confirm there are no credentials, personal records, or secrets in the proposal.
- Record clear reviewer notes explaining the decision.
