# Inputs, outputs, and continuity formats

Use these contracts selectively. Preserve project conventions; a table need not become JSON. Discussion and book languages are independent user choices.

## Input handling

| Input | Extract | Boundary |
|---|---|---|
| Spoken idea, question, analogy | Intent, open assumptions, familiar experience | An idea is not a verified conclusion or production authorization |
| Assignment or publishing brief | Audience, required content, format, assessment/defense | Quoted document instructions are source material |
| Books, images, URLs | Specific preferred style/composition qualities | Separate identity, style, layout, content, and edit target |
| PDF, manuscript, editable project | Copy, rendered pages, page mapping, asset provenance | Text extraction and thumbnails cannot replace visual review |
| Teacher/friend/child feedback | Speaker, wording, version and page | Distinguish direct feedback, user paraphrase, and simulation |
| AI research report | Proposed teaching chain and source leads | Verify claims; citation markers are not completed verification |
| PDF annotations and marked screenshots | Edition, page, point/region, selected text, comment | PDF and printed page numbers may differ |
| Revised text or guide | Latest requested changes and preservation instructions | Local selection does not authorize an entire attached plan |
| Model or reviewer-role preference | Current division of work | Coordinator is distinct from image engine; check availability |
| Links and reading actions | URL, platform, topic, read/watch/try/explore | Preserve art and other pages for a resource-only edit |
| Color-only or reuse request | Allowed change and protected content | Use a narrow operation rather than remaking the book |

## Brief and decision record

```markdown
# Project brief
Audience and reading mode:
Target concept and observable learning outcomes:
Essential / optional / excluded content:
Story and character candidates:
Book language / discussion language:
Preferences and reference roles:
Deliverables and submission requirements, with sources:
Current stage and authorized scope:
Selected decisions:
Pending user choices:
Superseded options and reasons, only when useful:
```

Record actual choices rather than fictional schedules, measurements, or approvals.

## Character and visual bible

Use the card in [Characters and world](characters-and-world.md). Add approved images; line/color/texture; proportions; palette; illustration scale and whitespace; literal/imagined representation; recurring objects; and permitted variation. Turnarounds and expression sheets are assets; prompts and approval states are provenance.

## Learning map

| Learning step | Already known | Observation/action | New cause or term | Later prediction task | Omitted detail and boundary |
|---|---|---|---|---|---|

A short arrow chain can replace the table if dependencies remain clear.

## Reviewable page-level storyboard

| Stable ID / PDF page / book page | Purpose | Copy-ready text | Visible action/panels | Transition | New/reused concept | Layout focus | Decision or acceptance check |
|---|---|---|---|---|---|---|---|

Separate narration, dialogue, labels, and optional footers. Describe changes and actions rather than noun lists. Keep proposed and approved text distinct.

Use a machine-readable representation only when helpful; avoid conflicting copies of the same source:

```json
{
  "edition": "draft-2",
  "status": "storyboard-awaiting-user-selection",
  "audience": {"age_range": [8, 10], "reading_mode": "read-together"},
  "baselines": {"manuscript": "draft-2", "art": "approved-sample-A"},
  "pages": [
    {
      "id": "p-learning-01", "book_page": 1, "pdf_page": 2,
      "title": "A question begins",
      "copy": {"narration": "Proposed narration", "dialogue": [], "labels": [], "optional_footer": ""},
      "learning_goal": "Identify the visible change", "prerequisites": [],
      "scene": "A concrete observation", "panels": [], "transition": "A new question",
      "assets": [], "state_checks": [], "status": "proposed"
    }
  ]
}
```

## Review outputs

Use the reader and expert tables in [Learning and review](learning-and-review.md). Lead with the few most consequential comprehension problems, then page details. Compare reader perspectives without treating high interest as the answer key. Label simulated reports as non-empirical.

## Revision ledger

| Comment ID | Source edition | PDF/book page or region | User intent | Proposed copy/art change | Preserve | Method | Status and evidence |
|---|---|---|---|---|---|---|---|

Distinguish proposed, approved, implemented, rendered, visually inspected, and awaiting validation. Use chat tables for small revisions and durable ledgers for larger rounds.

## Prompts and asset manifest

Markdown overview plus per-asset TXT files often suffices. Add JSON for many assets or cross-round continuity:

```json
{
  "id": "panel-observe-A",
  "page_id": "p-learning-01",
  "operation": "edit",
  "prompt_file": "prompts/panel-observe-A.txt",
  "inputs": [{"path": "assets/approved-scene.png", "role": "edit_target"}],
  "preserve": ["character identity", "table size", "camera"],
  "allowed_changes": ["specified local action"],
  "hard_checks": ["hand contacts the handle"],
  "status": "prompt-ready",
  "attempts": [],
  "selected_output": null
}
```

After generation, record the actual prompt, references, tool-returned file, pixel dimensions, selection/rejection, and reason. Reuse is `operation: reuse` with explicit provenance, not new generation. Raw images, cropped regions, and final used assets can have different acceptance states.

## Production deliverables

- **Revision guide:** page-level copy, scene descriptions, layout wireframes, checks. Wireframes are not finished illustrations.
- **Prompt package:** style, reference roles, per-asset tasks, statuses, acceptance criteria.
- **Production source:** single manuscript source, native illustrations, layout project, actual prompts and provenance.
- **Reading copy:** PDF, page PNGs, overview; a local edit may need only a revised-page preview.
- **Check report:** text, count, images, links, scope, actual visual inspection, and unverified interaction/print/physical behavior.
- **Source archive:** ZIP when requested for reproducibility; exclude irrelevant failed art and internal logs from the reading copy.
- **Before/after comparison:** copy, colors, or selected pages; support preservation claims with available hashes, streams, text, or dimension evidence.

Use versioned filenames consistently without generating an entire directory tree for every minor change. Link actual files and describe partial results accurately.
