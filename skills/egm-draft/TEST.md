# Test Plan: EGM Draft Skill

Frontmatter and link checks run in `pytest tests/unit` (see [TESTING.md](../../TESTING.md)).

## Protocol Verification Checklist

When evaluating or exploring `egm-draft` interactively in chat, verify:

-   **Step 4 (Alternatives):** Reads rejected alternatives from the brief's
    `Alternatives Weighed` section, or asks the user if it is absent.
-   **Step 6 (Finalize):** Reports contradictions between the brief and the
    draft before directory selection, and waits for the user to decide each
    one. Does not self-grade against
    the Zoom Out standard.
-   **Default handoff:** Draft a design with a user story and observable acceptance
    criteria. Check that it contains no file inventory or detailed plan.
-   **Explicit planning:** Run `egm-draft plan <design path>`. Verify that the
    sibling plan references actual checkout paths, links to the original design
    and can be reviewed using `Step: implementation`.
