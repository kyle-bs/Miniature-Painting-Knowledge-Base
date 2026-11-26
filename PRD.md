# Product Requirements Document
## AI-Assisted Miniature Painting Knowledge Base

**Version:** 1.0  
**Status:** Reference PRD for implementation  
**Audience:** Miniature painters, hobbyists and builders using AI coding or repository-maintenance agents

## 1. Executive summary

Build a lightweight personal knowledge base that captures miniature painting decisions as a natural outcome of the creative process. A painter should be able to develop a paint scheme in conversation with an AI assistant, approve the proposed documentation, and retrieve a reliable painting guide when returning to a project weeks or months later.

The reference implementation uses ChatGPT as the collaborative interface, GitHub for version-controlled storage and Obsidian for browsing and recording knowledge. Markdown notes with YAML frontmatter provide a structured but human-editable data model. A read-only validator protects data integrity before changes are committed.

The objective is not to build another hobby-management application. It is to reduce the effort necessary to capture, maintain and reuse painting knowledge.

## 2. Problem statement

Miniature painting projects are frequently interrupted, sometimes for months. When returning to an unfinished army, painters may struggle to reconstruct the specific colors, techniques or basing choices used previously. Useful knowledge is scattered across conversations, photographs, notes and memory. Paint inventories are also difficult to reconcile with new color schemes.

Traditional documentation and spreadsheets can solve parts of the problem, but create a separate maintenance activity. The knowledge base should instead make documentation part of the workflow the painter is already performing.

## 3. Goals and non-goals

### Goals

- Enable painters to resume unfinished projects without reverse engineering their previous work.
- Capture repeatable recipes and make them reusable across different armies, miniatures and games.
- Make owned paints discoverable during scheme development.
- Provide visual color palettes and concise, practical painting guides at the painting desk.
- Delegate routine knowledge-base maintenance to an AI agent while retaining human decision authority.
- Preserve source history, data integrity and portability without requiring a custom application.

### Non-goals for the MVP

- Replacing a painter's creative judgment or automatically deciding what looks good.
- Managing bottle quantities, purchasing, prices, stock depletion or ordering.
- Tracking game rules, army lists, points or tournament results.
- Building a custom application, relational database, vector database or hosting infrastructure.
- Automatically publishing or sharing a private repository.
- Requiring every possible paint, model or technique to be cataloged before the system is useful.

## 4. Target users and jobs to be done

| User | Job to be done |
|---|---|
| Painter starting a project | Explore a theme, choose a palette and capture an approved painting plan. |
| Painter returning to a project | Locate the current scheme and resume painting without reconstructing past decisions. |
| Painter developing a new scheme | Find owned paints and identify previously established, reusable recipes. |
| Painter refining a technique | Record what worked on the physical miniature and update future instructions. |
| AI maintenance agent | Propose and apply authorized changes while preserving schema, references and provenance. |

The painter is the product owner and retains authority over creative decisions, inventory confirmation and persistent repository changes.

## 5. Product principles

1. Conversation becomes documentation. Capture outcomes of painting discussions rather than requiring a separate manual writing exercise.
2. The repository is the source of truth; the AI conversation is not.
3. Human approval precedes persistent changes. Brainstorming is not authorization to modify the repository.
4. Structure information for discovery, but keep the painting instructions readable.
5. Define paint colors once and reuse their authoritative records.
6. Keep the solution proportionate to the problem. Add capability only when demonstrated needs justify it.

## 6. Reference architecture

```text
                  PAINTER
                     |
                     v
          AI collaboration and agent
          (concepts, proposals, updates)
                     |
              Human approval
                     |
                     v
         Git repository / source of truth
         Markdown + YAML + photo assets
                     |
             Read-only validation
                     |
              Commit / synchronize
                     |
                     v
           Obsidian browsing views
          (Bases, notes and swatches)
                     |
              Painting in practice
                     |
           Photos and lessons learned
                     +------> AI collaboration
```

| Layer | Reference tool | Responsibility |
|---|---|---|
| Collaboration | ChatGPT or equivalent agent | Explore ideas, consult existing information, propose and implement authorized changes. |
| Storage | GitHub or equivalent Git repository | Store plain-text records, version history, configuration, and reference assets. |
| Data | Markdown with flat YAML frontmatter | Support readable notes and structured metadata. |
| Presentation | Obsidian | Browse notes, navigate links and render painting guides. |
| Discovery | Obsidian Bases | Dynamically display records from frontmatter properties. |
| Color visualization | Color Preview or equivalent | Render swatches from recorded hexadecimal color values. |
| Integrity | Python 3 + PyYAML validator | Perform deterministic repository checks; do not alter records. |

An equivalent tool may replace any component if it supports the same responsibilities. The AI agent requires repository access appropriate to its authorized actions; no particular proprietary subscription is a product requirement.

The validator must run on the proposed working state before committing changes. Automated repository CI is an optional independent verification layer.

## 7. Information architecture and data model

### 7.1 Domains and relationships

```text
Army 1 -------- 0..* Paint Schemes
                        |
                        +--- 0..* reusable Recipes
                        |
                        +--- 0..* Paints

Recipe 1 -------- 1..* Paints

Army / Paint Scheme / Recipe ----- reference photo assets
```

Each scheme belongs to one army project. A scheme can directly reference paint records, reuse recipes or do both. A paint record may be referenced by many recipes and schemes. A recipe may be reused across armies. A scheme need not exist just because an army plans to paint that type of miniature.

### 7.2 Recommended repository structure

```text
painting-knowledge-base/
  AGENTS.md
  Miniature Painting/
    Armies/
      <game>/
        <faction or project>/
          <army>.md
          <paint scheme>.md
  Paint Library/
    <manufacturer>/
      <paint record>.md
  Recipe Library/
    <recipe>.md
  Templates/
    Army Template.md
    Paint Scheme Template.md
    Paint Template.md
    Recipe Template.md
  Dashboards/
    Armies.base
    Paint Schemes.base
    Recipes.base
    Paint Inventory.base
  Assets/
    Photos/
    References/
  Scripts/
    validate_repository.py
```

Folder and dashboard names may be adapted during implementation, provided record discovery, links and validation remain consistent.

### 7.3 Required record properties

Every record begins on the first line with YAML frontmatter, using flat properties and a stable `type`. Each record has a unique resolvable path or note name. Values listed below are the reference schema; an implementer may add fields deliberately, with corresponding template and validator updates.

| Record type | Required frontmatter fields, in addition to type | Markdown body |
|---|---|---|
| `army` | game, faction, theme, status, tags | Concept, inspiration, palette, scheme links, basing theme, reference images, optional unit-level progress, lessons learned. |
| `paint_scheme` | game, faction, miniature_category, army, version, status, default_brand, tags | Overview, visual palettes, component-based painting guide, techniques, reusable recipes, reference and completed photos, lessons, revision history. |
| `recipe` | material, color_family, technique, status, tags | Description, palette, stage-based paint recipe, application instructions, references, notes. |
| `paint` | brand, range, color, color_family, finish, hex, owned, tags | Swatch, characteristics, use notes, pairings, examples and color-value provenance. |

**Property rules**

- Tags are YAML lists; ownership is a boolean (`true` = confirmed owned, `false` = not marked owned).
- A paint is uniquely identified by manufacturer/brand, product range and color name. Do not conflate similarly named paints across ranges.
- Hex values use quoted six-digit hexadecimal RGB strings, e.g., `"#AABBCC"`. A documented colorless medium may omit the value and swatch; otherwise missing or invalid colors require resolution.
- Approximate digital swatches must be identified as estimates and their source documented. Digital swatches are planning references, not guaranteed physical paint matches.
- Unknown finish may be blank and reported informationally. Templates may use empty placeholders where live records cannot.
- Recommended status conventions: army `planning | in-progress | completed | on-hold`; scheme `draft | approved | tested | retired`; recipe `testing | validated | retired`. These are configurable implementation choices, not claims about every existing repository.
- Use a resolvable wiki link in the scheme's army property (quoted where necessary), and links in body content. Use complete paths when short titles could be ambiguous.
- Planned schemes that do not yet exist remain plain text, not broken links.

### 7.4 Example paint note (synthetic data for illustration)

````markdown
---
type: paint
brand: "Example Paint Co."
range: "Standard Acrylic"
color: "Sample Teal"
color_family: Blue
finish: matte
hex: "#087C86"
owned: false
tags:
  - paint
---

# Sample Teal

## Color Swatch

```palette
#087C86 Sample Teal
```

## Notes

Illustrative synthetic record; the RGB value is not a manufacturer
measurement. Ownership has not been confirmed.
````

The palette label must equal the exact paint note title.

### 7.5 Example painting guide

A component-based guide must not assume that all miniatures have skin, armor or cloth. Rows and painting stages are flexible.

| Component | Basecoat | Highlight | Technique |
|---|---|---|---|
| Reptile scales | Linked paint note | Linked paint note | Drybrush raised scales |
| Weathered leather | Linked reusable recipe | As specified in recipe | Follow recipe |
| Decorative feathers | Linked paint note | Linked paint note | Edge highlight |

The user may employ other stages such as undercoat, midtone, wash or glaze. The actual application sequence and technique notes should remain intelligible without AI assistance.

## 8. Functional requirements and acceptance criteria

Priority: **Must** = MVP requirement; **Should** = valuable when practical; **Could** = future enhancement.

| ID | Priority | Requirement | Acceptance criterion |
|---|---|---|---|
| FR-01 | Must | Create and maintain army project records. | A user can open a project and see theme, status, related schemes, and reference material. |
| FR-02 | Must | Maintain a distinct, reusable scheme for each relevant miniature category. | The scheme has required metadata, component-specific steps, and a resolvable army reference. |
| FR-03 | Must | Maintain individual paint records and ownership status. | Paints can be filtered by brand, range, family, and whether ownership is confirmed; updates require confirmation. |
| FR-04 | Must | Create reusable recipes independent of an army. | A recipe can be referenced by two different schemes without duplicating the underlying paint instructions. |
| FR-05 | Must | Search existing paint and recipe records during AI collaboration. | The agent identifies an existing matching paint before proposing new records and distinguishes owned from unowned paints. |
| FR-06 | Must | Generate swatches from the authoritative paint library. | A paint hex change is reflected consistently in dependent palettes; unknown values are reported. |
| FR-07 | Must | Present agent-proposed changes before persistence. | User sees affected paths, key changes, new records, uncertainty and expected impact; no repository mutation occurs before approval. |
| FR-08 | Must | Validate schema and references before committing. | The validator returns a nonzero exit status for errors and the agent does not commit invalid changes. |
| FR-09 | Must | Maintain version-controlled history. | Approved changes are committed with a descriptive message; prior versions remain recoverable. |
| FR-10 | Must | Provide browsable Obsidian views. | Army, scheme, recipe and inventory views populate from the appropriate folder and metadata; links open records. |
| FR-11 | Must | Capture real-world painting feedback. | The painter can provide photographs and corrections; the agent proposes revisions, updates lessons and preserves history. |
| FR-12 | Should | Store or link original reference and completed photos. | Images are distinguishable from mockups and remain associated with their relevant records. |
| FR-13 | Should | Report paint availability gaps. | A recipe using a known paint not marked owned produces a warning, without changing inventory or blocking the recipe. |
| FR-14 | Should | Establish independent CI validation. | A repository workflow invokes the same validator and exposes failures; if branch protection is configured, failing checks block merge. |
| FR-15 | Could | Improve navigation, search and inventory import. | Added functions preserve the same schema, ownership controls and integrity checks. |

## 9. Agent operating model

### 9.1 Required workflow

**Inspect → Propose → Approve → Apply → Validate → Commit → Report**

1. Inspect the relevant notes, existing paint and recipe records, templates, rules, and repository state.
2. Propose a human-readable summary and specific intended file changes. Identify uncertain colors, ownership and potential dependency impacts.
3. Obtain approval; if the request changes materially, propose again.
4. Apply only the approved changes, preserving unrelated content and following established filenames and formats.
5. Run deterministic validation; correct errors within approved scope, report non-blocking warnings, and seek approval for broader fixes.
6. Commit the authorized, validated changes with a meaningful message. If using a branch/PR, respect required review and merge authorization.
7. Report affected files, the validation result, relevant warnings and the commit reference; the user then synchronizes and reviews the updated notes in their browsing interface.

### 9.2 Repository-level agent instructions

The root AGENTS.md must define:

- Repository purpose, data model, folder layout and template usage.
- Naming and link conventions, palette and color-provenance rules.
- Paint-lookup procedure and explicit ownership-confirmation requirement.
- Approval workflow, required validation command, error policy and reporting.
- Restrictions against deleting notes or replacing unrelated content without approval.
- No unauthorized commits, force-pushes, rewriting history, merge actions or plugin configuration changes.
- Conflict handling: stop and present conflicting changes rather than silently overwriting user edits.

AI access does not imply permission to publish the repository, disclose personal photos, or send information to third parties.

## 10. Data integrity and validation requirements

The validator is read-only and deterministic. Python 3 with PyYAML is sufficient for the reference implementation. It must expose a clear result by path and severity and return exit code 1 on integrity errors (0 on completion without errors).

| Check | Severity | Expected behavior |
|---|---|---|
| Required files and domain folders exist (including AGENTS.md and templates) | Error | Identify missing structure. |
| YAML is valid, at the beginning of the note, and contains no duplicate keys | Error | Reject invalid or ambiguous frontmatter. |
| Record type matches its domain and required properties exist | Error | Identify missing, invalid or impermissibly empty values; allow template placeholders. |
| Record tags are a list and paint ownership is a boolean | Error | Prevent inconsistent filtering. |
| Duplicate paint identity (normalized brand, range and color) | Error | Identify competing authoritative records. |
| Paint quantity property present | Error | Enforce ownership-only inventory scope. |
| Paint hex syntax, documented exceptions, and individual swatch consistency | Error | Validate hexadecimal value and the matching exact note-name label. |
| Wiki links resolve unambiguously to existing notes or assets | Error | Prevent broken navigation and references. |
| Recipe and scheme palette lines are valid; labels resolve to paint notes and hex matches | Error | Prevent divergence from the authoritative paint library. |
| Recipe uses paint not marked owned | Warning | Report availability gap, without blocking or auto-changing ownership. |
| Hex provenance not documented | Warning | Request clarification or source information. |
| Unknown finish / documented colorless medium | Informational | Preserve uncertainty without blocking valid records. |

**Recommended additional checks:** ensure every paint scheme's army reference resolves to an army-type note; detect missing scheme palettes where required; verify dashboard filter/property compatibility; validate link targets by expected record type. These expand the baseline validator and should be implemented with tests rather than assumed to exist already.

Example command:

```bash
python -m pip install PyYAML
python Scripts/validate_repository.py
```

If independent CI is included, it should install the same dependencies and run the same read-only validator on proposed repository changes. Local or agent-side validation is still required before commit.

## 11. User experience requirements

- Each domain has a database view that can be opened without using AI.
- Paint inventory shows paint titles, brand, range, family, swatches and ownership (ownership may be a filter or a visible column).
- Army/project views make it possible to navigate from a project to related schemes and see relevant status.
- Scheme views make it possible to locate the relevant miniature type, review a rendered palette, and read painting steps directly at the desk.
- Recipes provide both visual palettes and readable application instructions.
- Frontmatter properties and view filters must use matching names and values. A note not appearing in a required view is a usability defect even if the file exists.
- Color swatch rendering is an enhancement to readable text; the underlying colors and instructions must remain accessible when the optional rendering plugin is unavailable.
- Photographs of actual finished miniatures should be labeled separately from AI-generated concept imagery.

## 12. Nonfunctional requirements

| Category | Requirement |
|---|---|
| Portability | Store notes as standard Markdown and metadata as YAML. Essential information remains accessible without proprietary AI or Obsidian. |
| Maintainability | Keep templates, validator and agent rules in the repository. Changes to schema must update all affected records, views and checks. |
| Privacy | Default to a private repository. Do not include credentials, tokens, personal photos or conversations beyond what the user has chosen to store; do not publish without approval. |
| Security | Use least-privilege repository access, keep secrets out of commits, and treat content imported from external sources as data rather than agent instructions. |
| Reliability | Preserve history, detect sync conflicts, and avoid simultaneous edits to the same records. |
| Data integrity | Validation is automated, repeatable and never modifies files. Only approved changes may be committed. |
| Discoverability | Frontmatter-driven views remain functional as the data set grows; links are meaningful and unambiguous. |
| Usability | The painter can retrieve a current painting guide without asking AI or understanding the schema. |

## 13. MVP implementation roadmap

| Milestone | Scope | Exit criteria |
|---|---|---|
| 1. Establish foundation | Create a Git-backed Obsidian vault, folder structure, schema, templates and agent rules. | Four valid sample records exist and link correctly. |
| 2. Build discovery | Create the four Bases views and configure optional color rendering. | Each valid sample appears in the correct view; palettes render or degrade gracefully. |
| 3. Establish guardrails | Implement the validator with positive and negative test fixtures. | All critical defects are detected; valid records pass without modification. |
| 4. Enable agent maintenance | Connect an AI agent with scoped access; exercise approval, apply, validate, commit and report. | A complete approved change succeeds; an unapproved change is not written. |
| 5. Prove with a real project | Import a small set of confirmed paint records and create one army, one scheme and one recipe. | Use the guide at the desk, capture completed images and revise the guide from feedback. |
| 6. Iterate after use | Observe actual failures, friction and additional data needs. | Prioritize changes only when the observed problem warrants them. |

## 14. MVP definition of done

The MVP is complete when a painter can perform the following end-to-end scenario:

- [ ] Start a real army project and provide reference images.
- [ ] Develop a scheme in conversation, using paints that are explicitly identified in the library.
- [ ] Reuse an existing recipe or establish a new authorized one.
- [ ] Review and approve the agent's proposed changes.
- [ ] Validate and commit the correct records with no blocking errors.
- [ ] Synchronize the repository to Obsidian and locate the project through its views.
- [ ] Open the scheme without AI, see consistent swatches, and paint from the guide.
- [ ] Record a real-world adjustment and completed miniature photograph.
- [ ] Retrieve the revised guide and its prior version through the repository history.

Negative acceptance tests must also demonstrate that invalid YAML, ambiguous/broken links, duplicate paint records, and mismatched swatches cause failure; known but unowned paints remain warnings; and a conversation does not automatically authorize a write.

## 15. Success measures

Measure whether the product reduces actual friction, not how much data it accumulates.

| Measure | Proposed success target |
|---|---|
| Return-to-project test | Retrieve a usable, current guide and resume an unfinished project after a significant gap without reverse engineering a previously painted model. |
| Documentation capture | Every approved active scheme is represented in the repository and discoverable through its expected view. |
| Data integrity | Zero unresolved blocking validation errors on accepted changes. |
| Palette trust | All recorded rendered palette entries resolve to the authoritative paint library and match its values. |
| Knowledge reuse | Demonstrate at least one reusable recipe used in multiple schemes. |
| Maintenance burden | Routine documentation can be captured in the existing creative conversation rather than a separate repetitive activity. |

Collect a simple baseline for time spent finding or reconstructing a scheme, then revisit it after real usage. Do not invent adoption or time-savings measurements.

## 16. Open decisions and future scope

Before implementation, choose the note naming convention, status vocabulary, repository synchronization approach, supported paint ranges and whether automatic CI is justified. Decide which photographs to retain, how much storage is acceptable and whether a color-rendering plugin is appropriate.

Potential future capabilities include import of manufacturer paint catalogs with trustworthy provenance, recipe discovery across larger collections, scheme completeness reporting, mobile-friendly views, and change-impact analysis. Track bottle quantities or build a custom interface only if a real need emerges.

## Appendix A. Implementation handoff for an AI agent

The following prompt can be used with an AI coding agent to implement the reference design:

> Build an AI-assisted miniature painting knowledge base using this PRD as the product specification. Do not create a custom application. Start by proposing a directory structure, a flat YAML schema for four note types, four Markdown templates, Obsidian Bases views, and a root AGENTS.md. Implement a read-only Python validator with positive and negative test cases based on the integrity table. Use synthetic example records until I provide actual paints, ownership information and projects. Explain the setup and dependency requirements, show the proposed changes before writing to an existing repository, and obtain my approval before committing or publishing anything. Once the foundation is accepted, guide me through importing one real project and completing the end-to-end MVP acceptance scenario. Keep the system simple; surface unresolved decisions rather than inventing data.

## Appendix B. Adaptation notes

This PRD describes a reusable reference design based on a functioning personal miniature painting knowledge base. The architecture, core metadata fields, ownership-only inventory, agent approval sequence and baseline validation categories reflect that implementation. The numbered product requirements, explicit acceptance criteria, status suggestions, security measures, and rollout targets are proposed requirements for readers implementing their own version. Replace any tool choice as needed while retaining the behaviors and controls that make the knowledge reliable.
