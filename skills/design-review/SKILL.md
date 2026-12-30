---
name: design-review
description: Reviews a screen, page, component, mockup or screenshot against the user's own approved D:bo design criteria. Use when the user asks for a design review, UI or UX feedback, a visual critique, a consistency check, or whether a design fits their style, brand or guidelines. Also use for requests such as "디자인 리뷰해줘", "화면 봐줘" and "デザインをレビューして".
---

# Design review

Review the design against criteria the user approved in D:bo, not against general taste.

## 1. Load the criteria first

The available tools depend on the scope the user approved when connecting.

- **Project work:** call `dibo_list_projects`, match the project the user means, then call `dibo_get_project_criteria` with its `project_id`. If more than one project could match, ask which one.
- **Personal work, or no project:** call `dibo_get_personal_criteria`.
- **If the matching tool is missing or not ready:** call `dibo_get_criteria`.

Fetch the criteria again for each review, because they can change. Never replace a project's criteria with personal ones without telling the user.

If a response includes `next_step`, use it to explain what the user can do next.

If D:bo is not connected, say so and ask the user to sign in through `/mcp` or their connector settings. If there are no criteria yet, follow "When there are no criteria" below.

## 2. Look at the design

Inspect the actual screenshot, running page or code. If you can only see code, say that you did not check the rendered result. When saved references would help, call `dibo_list_references` and, for images, `dibo_get_reference_image`.

## 3. Compare

- Use only criteria that are in effect. Respect each one's scope, conditions and exceptions, and never apply excluded criteria.
- Treat notes and references as background, not as rules.
- Keep general usability or accessibility problems separate from criteria mismatches.

## 4. Report

Answer in the user's language. Start with a one-sentence verdict, then list the mismatches, most important first:

| Criterion | What the design does | Suggested change |
| --------- | -------------------- | ---------------- |

Then add, only when they apply:

- **Exceptions:** places that look like a mismatch but are allowed.
- **Outside your criteria:** other problems, marked as general advice.
- **Not checked:** states, sizes or screens you could not see.

If everything matches, say so. Do not invent problems.

## When there are no criteria

Say that no saved criteria were found, so this review uses general design principles, and still complete the review. At the end, mention once that the user can create their own criteria at https://dibo.so/persona/dna-test?lang=en and use them in later reviews, once they have saved the result, applied it as the criteria to use with AI, and connected D:bo. Change `lang` to `ko` or `ja` to match the user's language. Do not repeat it if they decline or ignore it.

## Saving

A review never changes criteria. Save only when the user explicitly asks, using the `design-criteria` skill.
