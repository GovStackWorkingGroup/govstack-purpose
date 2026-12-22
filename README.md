# GovStack Purpose Document

This repository contains the GovStack Purpose Document (`govstack:purpose`, proposed). It states why GovStack exists, who it is and whom it serves, what it offers and the value each offering delivers, and how GovStack measures its success.

It was converted from the [Purpose Document](https://govstack-global.atlassian.net/wiki/spaces/~626a8754a32183006f25335c/pages/2513960962/Purpose+Document) on Confluence (version 11, 2026-11-19). The repository follows the layout set in the GovStack Process, chapter *Compiling Publications*.

## Contents

| Chapter | File |
|---|---|
| How a country builds a service with GovStack (story) | [`introduction/story.md`](introduction/story.md) |
| Why GovStack exists | [`chapters/why_govstack_exists.md`](chapters/why_govstack_exists.md) |
| Who we are | [`chapters/who_we_are.md`](chapters/who_we_are.md) |
| Who we serve | [`chapters/who_we_serve.md`](chapters/who_we_serve.md) |
| What we offer | [`chapters/what_we_offer.md`](chapters/what_we_offer.md) |
| How we measure success | [`chapters/how_we_measure_success.md`](chapters/how_we_measure_success.md) |
| Get involved | [`chapters/get_involved.md`](chapters/get_involved.md) |
| Remarks and open questions | [`chapters/remarks_and_open_questions.md`](chapters/remarks_and_open_questions.md) |

The document is written in British English (centre, organisation, programme, fulfilment).

Conventions used in the chapters:

- Each chapter opens with a one-sentence summary, also stored as `abstract` in its front matter.
- Sections that are not written yet carry the tag `{% status value="in-development" %}`. It only triggers an *In development* info box: it stands alone on its line, has no closing tag and holds no text. Any explanation follows as normal text. The open work itself is listed in [`chapters/remarks_and_open_questions.md`](chapters/remarks_and_open_questions.md), not in the text.
- Promises are wrapped in `{% hint style="success" label="Our promise" %}`, the story uses `{% stepper %}`, and myths and facts use `{% myths %}` and `{% myth %}`. `status`, `myths` and the `label` of `hint` are proposed additions to the publications compiler.
- "Stack" is the term for the set of components a country combines; "architecture/stack" is not used.
- In the publications table *How to unlock the value proposition*, the column "using …" lists offerings by name, without links. Each name carries its identifier in a `data-urn` attribute, for example `<span data-urn="govstack:spec:cfr">Cross-Functional Requirements</span>`. Readers see only the name; the renderer uses the identifier to fetch the link, and AI agents read it in the source. A part after `#` names a chapter or part of a publication. `<name>` in an identifier is a placeholder: the entry stands for all publications of that kind.
- Until the `govstack-index` repository is live, [`resources/mock_index.yml`](resources/mock_index.yml) resolves the identifiers of offerings and publications to names and dummy links. It also holds the promise of each offering; where a chapter differs, the index applies. It is a temporary file for rendering, and its identifiers are proposals.

The value propositions are defined in [`resources/value_propositions.yml`](resources/value_propositions.yml): it is the single source for their identifiers, labels and statements. `chapters/what_we_offer.md` presents them in context and links to them. When a value proposition changes, change the register first and the chapter after it.

## Identifiers

Identifiers follow the GovStack Process, chapter *GovStack Namespaces*: `govstack:<class>[:<node>]:<name>`, with singular class segments and names in lowercase letters, digits and hyphens.

| Object | Identifier | Why this form |
|---|---|---|
| This document | `govstack:purpose` | A bare class that is a publication in its own right, like `govstack:process` (rule 3). It is not a specification, reference architecture or guide, so it sits in none of those namespaces |
| A value proposition | `govstack:value:<name>` | A value proposition is an object other publications refer to, like a Working Group or a person, so it gets its own class. It is not a publication, so it is not a node under `govstack:purpose` (rule 5: node identifiers name publications) |
| An offering | `govstack:offering:<name>` | The marketplace, the demo environment and the learning community are not publications, so no publication class fits them. "Publications" is also listed as an offering, so that every publication can name the offering it belongs to |

A value proposition's name describes the value, not its position, so that the identifier survives reordering and new entries. The numbers used on Confluence (Value1 to Value 8) are not carried over.

A value proposition's identifier resolves to the anchor of the same name in `chapters/what_we_offer.md`, for example `govstack:value:technical-interoperability` → `chapters/what_we_offer.md#technical-interoperability`. The register therefore does not store the location.

### Before these identifiers are issued

These classes are new. A new class is a change to *GovStack Namespaces* and follows the publication track of the GovStack Process. Until the Technical Committee approves them:

- [ ] Open a *Publication Proposal* for `govstack:purpose`, naming the owning team.
- [ ] Propose `govstack:purpose`, `govstack:value:` and `govstack:offering:` as additions to *GovStack Namespaces*, and say who maintains `govstack:value:` and `govstack:offering:` in GovStack Records.
- [ ] Fill in `owner_group`, `url` and `repository` in `metadata.yml`.
