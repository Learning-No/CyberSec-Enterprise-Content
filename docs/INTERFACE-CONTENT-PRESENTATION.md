# EOSP Curriculum Presentation Standards

Status: design reference for frontend presentation and content authoring.
Purpose: keep the learner experience consistent while preserving this repository as the canonical source of curriculum content.

## 1. Curriculum structure

Present the existing four domains in a consistent hierarchy:
1. VAPT
2. Enterprise Offensive Security
3. Red Team Operations
4. AI and LLM Security

Each domain contains ordered modules. Each module may contain lessons, knowledge checks, assignments, and controlled lab briefs according to the actual published content.

Do not create UI counts, lesson titles, durations or completion claims that are not present in the canonical content.

## 2. Domain and module cards

A domain card should display:
- Domain title and concise original description.
- Learning outcome or scope statement.
- Module count only when computed from the content index.
- Learner progress only when returned by the backend.

A module card should display:
- Module identifier and title.
- Short description.
- Prerequisites, if supplied.
- Learning objectives summary.
- Lesson/assessment availability based on published content.
- Completion status only when confirmed by the backend.

## 3. Lesson reader structure

Recommended presentation order:
1. Breadcrumb: domain / module / lesson.
2. Lesson title and short summary.
3. Learning objectives.
4. Prerequisites and estimated effort, when supplied.
5. Main lesson sections with clear headings.
6. Key terms, examples and callouts.
7. Knowledge check or assignment link when available.
8. Previous/next lesson navigation based on the canonical lesson order.

Content must remain readable on mobile and support headings, lists, tables, code samples and callouts without horizontal overflow.

## 4. Lab brief presentation

Every lab brief must communicate:
- Learning purpose.
- Explicit authorization and scope.
- Prerequisites.
- Isolated environment requirement.
- Safe task description.
- Expected evidence or report deliverable.
- Cleanup/teardown expectation, when relevant.

A lab brief is educational content, not permission to test external systems. Do not add instructions that enable attacks against public systems, credential theft, evasion, persistence or deployment of harmful tooling. A launch button must remain unavailable until the platform's isolated lab infrastructure and server-side controls are implemented and approved.

## 5. Assessment presentation

- Render only question prompts and choices before submission.
- Correct answers and grading logic remain server-side.
- Show explanations and results only after the backend returns the graded response.
- Preserve question identifiers and ordering from the assessment definition.
- Do not expose answer keys in static frontend content or client-side bundles.

## 6. Content status and governance

Content lifecycle states must be visually distinct:
- Draft: not visible as published learning material.
- In review: awaiting governance decision.
- Approved proposal: governance approval only; not automatically published.
- Published: available through the canonical release process.
- Archived: retained for history but not presented as current learning material.

The content proposal workflow does not directly modify this repository. A release requires reviewed content changes, validation, synchronized runtime content where applicable, and a coordinated release process.

## 7. Authoring and quality rules

- Use original educational writing.
- Use consistent terminology and plain-English explanations.
- State learning objectives with measurable verbs.
- Identify prerequisites and expected outcomes.
- Include defensive interpretation, safe validation and reporting context.
- Clearly label illustrative data and simulated environments.
- Avoid real credentials, personal records, secrets or private infrastructure details.
- Validate structured content and lesson-index references before release.

## 8. Frontend mapping

| Content artifact | UI presentation |
|---|---|
| Domain metadata | Learning path/domain overview |
| Module metadata | Module card and module detail header |
| Lesson Markdown | Accessible lesson reader |
| Lab brief | Safety-scoped lab detail page |
| Assessment definition | Server-delivered assessment UI |
| Rubric | Instructor review panel |
| Release metadata | Published curriculum version and release context |

The frontend should consume canonical content metadata through the backend or an explicitly versioned static build process. It must not maintain an independent, conflicting copy of curriculum titles or ordering.
