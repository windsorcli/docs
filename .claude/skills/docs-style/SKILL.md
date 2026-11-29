---
name: docs-style
description: Apply Windsor's docs writing style — voice, frontmatter, link conventions, structure, mermaid usage. Use before writing or editing any markdown in this repo.
---

# Windsor Docs Style

This skill encodes the editorial contract from
[STYLE.md](../../../STYLE.md). Use it any time you're writing or
editing a page in this repo.

## When to use this skill

- Writing a new page from scratch
- Restructuring an existing page
- Reviewing a draft for tone before opening a PR

For a *pre-PR pass* (check frontmatter, links, terminology, render),
use [`docs-review`](../docs-review/SKILL.md) instead. If the page
describes cli or core behavior, ground the prose first with
[`upstream-history`](../upstream-history/SKILL.md) — docs drift
silently when the code moves underneath them.

## The 30-second model

This repo holds Windsor's **general docs** — concepts, how-tos,
overviews. Reference docs (every flag, every field) live in
`windsorcli/cli` and `windsorcli/core` and get vendored alongside
these pages at build time.

## Page stages and AI drafts

In a release, each page moves through four stages, and the release
charter in the `sdlc` repo records the stage of each chapter. The AI
writes the dossier and a rough draft. The docs owner writes the final
prose.

| Stage | Who | Exit condition |
| --- | --- | --- |
| drafted | AI | A dossier and a rough draft exist. |
| validated | AI | Each claim in the dossier has evidence, and the draft agrees with the dossier. |
| authored | Docs owner | The final prose is on the chapter branch. |
| verified | AI | A second validation run on the final prose passes. Copyedit fixes are in separate commits. |

Mark AI-written text with an `<!-- ai: ... -->` comment on its own
line above it, for example `<!-- ai: rough draft -->`. The website
hides HTML comments, so a missed marker would publish AI prose with no
visible sign. A page MUST NOT merge while it contains a marker. Vale's
`AITells.DraftMarker` rule fails on any marker in `content/`, and the
docs owner removes each one when the authored text replaces the draft.

The `AITells` Vale style checks `content/` for the AI tells that a
pattern can find. CI fails on any Vale warning or error, so the rules
that block a merge are errors: `RunUps`, `Filler`, `ChatResidue`,
`EmDashes`, and `DraftMarker`. `Words`, `NotXButY`, and
`VagueListFiller` are suggestions, because each is weak alone. Vale
hides suggestions by default; run
`vale --minAlertLevel=suggestion content` to see them on a draft.
Vale catches only a part of
the catalog. Check every draft by name against sections A to G of the
`technical-writing` skill, which is the full list.

After each authored pass, compare the rough draft with the final text.
Add each pattern the docs owner removed to this skill. If a pattern can
find it with few false positives, add a rule to `styles/AITells/` too.

## Frontmatter (required)

```yaml
---
title: Sentence-case title
description: One sentence under 160 chars. Used for OG, search, and llms.txt.
---
```

Both fields are required, and `description:` is capped at 160
characters. CI rejects pages missing either, or with overlong
descriptions.

## The textbook register

Write like a good technical book, not a reference manual. These are
the rules to draft against.

- **Problem → example → mechanism → rule.** Open a concept section with
  what the reader can't do without the concept, in one or two sentences
  tied to a real scenario. Show the smallest real listing or command.
  Walk through what Windsor does with the parts that matter. Then state
  the general rule and link to where the rest lives.
- **Paragraphs carry the explanation.** Topic sentence first. Each
  paragraph builds on the last instead of redefining the same thing
  (the circular re-definition tell). A table or list is for lookup
  material only: four or more parallel items the reader scans, like
  modules per platform.
- **Define each term once, at first use, in *italics*.** Plain words,
  one sentence. If the section overview already defines it, link the
  first use to that definition instead.
- **Never use a concept before introducing it.** Read the draft top to
  bottom and check that every term, key, or file is introduced before
  a sentence depends on it.
- **Sections read like chapters.** The section `overview.md` introduces
  the core terms in the order the child pages build on them. A child
  page may assume those terms. Pages still stand alone through links,
  never through "as we saw."
- **One running example per section** where it fits: the same context
  name, platform, and values on every page that refers to it. Take it
  from `core` or a validated run.
- **Introduce every listing with a full sentence** that names what it
  shows, not a bare colon or "the following." Afterward, explain the
  lines that matter by naming the key. Never "the code above."
- **"You" for the reader; no authorial "we."**
- **Callouts for asides.** An aside that would interrupt the main line
  goes in a GitHub alert (see [Callouts](#callouts)), not a
  parenthetical or a trailing clause.

## Pages stand alone

Agents and search results fetch single pages, not whole sections.
Three rules that follow from that:

- **No forward references.** `As we'll see below` or `as discussed
  above` assume the reader is reading top-to-bottom. They probably
  aren't. Vale's `Windsor.ForwardReferences` flags these.
- **Restate context at each section start.** Which command? Which
  context? Which layer? A reader who deep-linked to `#troubleshooting`
  shouldn't have to scroll up to know what's being troubleshot.
- **Link, don't cross-reference.** If a concept lives elsewhere,
  link to it. Don't write `the schema (covered earlier)`.

## Plain markdown only

This repo's pages are vendored into Astro, which supports MDX
components. But raw `.md` fetches don't get the renderer. Stick
to portable syntax: CommonMark, GFM tables, fenced code blocks,
mermaid, frontmatter, GitHub alerts, and the small HTML set
markdownlint allows (`<details>`, `<kbd>`, `<sup>`, `<br>`, `<img>`).

If a section *only* renders on the website, the agent reading it
sees broken markup.

## Voice rules

- **Direct.** Active voice. Subject does the verb.
- **Calm.** No exclamation points. No marketing words.
- **Specific.** Numbers, paths, command names, real timings.
- **Honest about scope.** Workstation-only? Say so in the lead.

Banned words (Vale enforces — `styles/Windsor/MarketingWords.yml`):
`seamless`, `powerful`, `simple`, `simply`, `leverages`, `robust`,
`magical`, `cutting-edge`, `world-class`, `blazingly`, `effortless`,
`next-generation`.

Hedges to drop: `basically`, `just`, `really`, `simply`,
`essentially`, `obviously`, `clearly`, `of course`.

## Reader baseline

Write for a power user who can `sudo`. Assume the reader:

- is fluent in a shell: editing `~/.zshrc`, running `sudo`, reading
  command output. Don't explain a shell hook or an environment variable.
- can run `kubectl` and read its output. Still explain Flux, Kustomize,
  and Talos specifics.
- understands a container but has never built one. Explain image
  builds, runtimes, and anything Windsor does to a container that the
  reader wouldn't predict.
- has probably not written Terraform. Explain state, modules, and the
  generated module shims when a page depends on them.

This tells you where to stop explaining. It is not an audience label to
repeat in prose.

## Page types

Name what a page is for before you structure it. This repo carries
three types; reference, the fourth, lives in `windsorcli/cli` and
`windsorcli/core`.

- **Tutorial**: learning by guided doing (`getting-started/`).
- **How-to**: getting a task done when the reader already understands
  it (`deployment/`, most of `workstation/`).
- **Explanation**: the why and the bigger picture (`overview.md`
  pages, concept pages).

Each page serves one primary type. A page that is really an
input-by-input reference table belongs in `core`; flag it instead of
restyling it.

### Two-tier pages

A page that is both how-to and explanation has two tiers at one URL.
The guide tier comes first and carries every command the reader runs.
Then a `## Under the hood` heading, with that exact text, starts the
mechanism: flags, environment variables, control flow, file layout. A
reader who stops at the seam already has what they came for. The
under-the-hood tier restates which command or context it covers so a
deep link to it still makes sense. Short pure how-tos skip the seam.

## Voice persona

Pick the voice before you pick the words. Write as one experienced
engineer explaining something to another — a competent peer who can
`sudo`, not a stranger you're selling to or a beginner you're
lecturing. That archetype, not any particular writer, is the persona.
Its qualities are concrete and checkable:

- **Plain.** Short sentences, ordinary words. If a shorter word works,
  use it.
- **Concrete.** Real commands, paths, numbers, outcomes — never an
  abstraction where an example would do.
- **Calm and economical.** No hype, no padding. Every sentence earns
  its place.
- **Curious about the machine, not showing off.** Explain how it works
  because that's useful, not to impress.

For documented conventions to lean on, cite reusable style guides
rather than a personality — they're built to be adopted, they don't go
stale, and a new contributor can actually read them. This repo already
extends the **Microsoft Writing Style Guide** (see `.vale.ini`); the
**Google developer documentation style guide** and plain-language
government guides like **GOV.UK** are good public references for the
same register.

The register shifts by [page type](#page-types):

- **Guide tier — how-to and tutorial.** Second person, present tense,
  the task in the verb: "You run `windsor up`, and the cluster comes
  up." The reader is mid-task; keep them moving.
- **Under the hood — explanation.** Third-person about the *system*,
  mechanism first: "Windsor walks up the tree looking for
  `windsor.yaml`." Precise and unhurried, no second-person
  hand-holding.
- **Section overviews — explanation.** These are chapter
  introductions. Lead with the problem the section solves, then
  introduce the section's terms in the order its pages build on them,
  each with a short example. End with links to the child pages.

### The anti-voice — don't write like an LLM

The fastest way to sound wrong is to sound like generic AI prose. If a
sentence could open a thousand blog posts, cut it. Tells to delete on
sight:

- **Inflated vocabulary:** `delve`, `tapestry`, `testament to`,
  `realm`, `landscape`, `boasts`, `pivotal`, `vibrant` (and the
  banned marketing words above).
- **The word "shape."** A lazy stand-in for whatever's actually meant:
  structure, layout, format, schema, signature, outline. Name the
  real one.
- **Throat-clearing:** `it's worth noting that`, `it's important to
  understand`, `in today's fast-paced world`, `when it comes to`,
  `let's dive in`.
- **Hollow structure:** the rule of three on every list; "not just X,
  but Y" / "it's not about X, it's about Y"; a present-participle tail
  clause tacked on to sound profound (`, further enhancing reliability`).
- **The "verb *for you* — comma list — qualifier tail" cadence:**
  "Windsor runs Terraform for you — `init`, `plan`, `apply`, and
  `destroy`, in dependency order." One em-dash into a tidy list into a
  trailing qualifier, all in a single breath. Split it: a short
  declarative, then one concrete sentence. Drop the "for you" / "by
  hand" reassurance tags while you're at it.
- **Balanced negative parallelism:** "you don't X, and you don't Y" —
  two negations hung symmetrically on `and you don't`. Same family as
  "not just X, but Y." Say what the reader *does*, once.
- **Reassurance tails:** "for you," "yourself," "so you don't have to,"
  "the right/correct X." They flatter the tool instead of stating what
  it does. "`KUBECONFIG` is set for you" → "set automatically";
  "targets the right cluster" → "targets the new context's cluster."
- **Vague list filler:** a trailing `and the rest`, `and more`, `and
  other …`, `and so on`. Name the items or bound the set — don't wave
  at it. "your `KUBECONFIG`, cloud profile, and the rest" → list them,
  or "the per-context variables."
- **Definition-thesis openers:** opening a page or section by *defining
  its subject* ("Windsor wraps Terraform," "X is a Y that …") instead
  of stating what it does or the one fact the reader needs. Concept and
  `overview.md` leads are the exception — they're meant to define.
- **Em-dashes in prose.** Avoid them. Swapping the dash for a colon or
  semicolon in the same spot isn't a fix — it keeps the exact same
  two-clauses-glued-together cadence and just changes the punctuation
  mark. Restructure instead: split into two sentences, reorder so the
  aside isn't an aside anymore, or cut it if it wasn't carrying its
  weight. `X — appositive — Y` becomes `X. Y is appositive.` or folds
  the appositive into `X`'s own clause, not `X (appositive) Y`. A
  glossary-style label list (`**Term**: definition`) is a different,
  sanctioned pattern, not a dash rewritten. The only em-dashes that
  stay are `[Page — Section]` link labels and text inside code fences.
  In **YAML frontmatter** use a comma or parentheses, never a colon —
  an unquoted `key: value` colon breaks the parse.

### What the docs owner cuts from a draft

The docs owner rewrote the Contexts rough drafts. These are the changes
the owner made over and over. Draft against them. Vale's
`Windsor.DraftTells` catches the fixed phrases.

<!-- vale Windsor.DraftTells = NO -->

- **Justifying a fact the page already states.** "`ONLY_LOCAL` is
  gone, because `production` does not define it" became "`ONLY_LOCAL`
  is gone." Cut the "because" clause when the setup paragraph already
  gave the reason.
- **Selling the fact after stating it.** "Nothing carries over from one
  context to the next." and "That makes the file the place for
  credentials that Terraform needs and nothing else should see." were
  both cut. The paragraph before each one already said it.
- **Correcting a mistake nobody made.** "the directory that holds
  `windsor.yaml`, not the directory you ran the command in" became "the
  directory that holds `windsor.yaml`."
<!-- vale Windsor.DraftTells = YES -->

- **Stakes in the lead.** "or a command meant for your laptop lands on
  production" was replaced with the environments a reader actually runs:
  development, staging, production, and ephemeral QA.
- **Exit codes and exact counts in prose.** "prints the same two lines
  and exits 1" became "prints an error and exits." The listing already
  shows the lines. Put an exit code in prose only when the reader
  scripts against it.
- **Internal jargon.** "gated" became "blocked" or "protected" for
  trust. Use the word the reader would use.
- **Vague verbs.** "keeps them current at every prompt" became "injects
  context variables into every prompt." "the ones it can work out"
  became "default values and those you pass with `--set`."
- **"What …" headings for a task.** "What changes when you switch"
  became "Switch contexts to change environment variables." Existing
  headings stay as they are, because their anchors are public.
- **Precedence in a sentence.** An ordered override chain is a numbered
  list, lowest first, after a lead sentence that says a later item wins.
  A table is too heavy for two or three items.
- **Reader motive first.** "To remove trust, delete …" and "To see
  every variable Windsor sets for a context, run …" start with what the
  reader wants.

The point isn't a banned-word list — it's that this register is vague
and unearned, the opposite of the specific, calm voice above.
[Wikipedia's "Signs of AI writing"](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing)
is a good running catalog of the tells.

### What the docs owner writes from an outline

The docs owner wrote the three Secrets pages from a dossier outline,
with no draft. These are the moves the owner made. A verify pass keeps them
and changes only facts, links, spelling, and lint.

- **"You can" for a capability.** "You can reference secrets from most
  Windsor managed files." "You can map secrets from a provider directly
  to a Kubernetes secret on a flux system."
- **A colon lead-in right before each block.** "The form of the
  secrets reference is as follows:" "include the following:"
- **The result after the example, tied to a command.** "When a
  `windsor apply` command applies Terraform's `example/my-app`
  component, it passes `TF_VAR_api_token=<unencrypted value>` to the Terraform process."
- **Advice stated outright, in a callout.** "Injecting secrets as
  environment variables is not recommended. Where possible, use more
  direct methods such as Terraform inputs or Kubernetes secrets."
- **A principle before the mechanism.** "Windsor decrypts sensitive
  values conservatively and only in moments when they are needed"
  opens the section on when Windsor decrypts.
- **Troubleshooting as conditions.** "If secrets fail to render
  properly, this is indicated at runtime." "If you fail to encrypt a
  file, you will also receive an error."
- **Choosing as decision rules.** "If you would like a quick and cheap
  way to securely store secrets in git, look into SOPS. If you are
  already a 1Password user, it's the one to use."
- **The reader and a prerequisite in the lead.** "Teams who use
  1Password may rely on it as their central secrets store." "Before
  reading the following you should familiarize yourself with the
  basics of secrets management."
- **A fork framed as the project's life.** "Windsor projects may be
  built initially from a local workstation. As a project matures, and
  you begin managing production infrastructure, these contexts tend to
  be managed from a CI/CD environment."
- **A limit as what you cannot do, against where you can.** "you will
  not be able to pull secrets from multiple 1Password accounts as you
  can in a context you deploy from a local workstation."
- **Cost, then the fix.** "Retrieving a secret from a remote provider
  is an expensive operation." Then the cache, then how to break it.
- **The case for the tool in the lead.** "SOPS allows for storing
  encrypted secrets directly in a git repository. This approach is
  easy to operate, and removes the need for a third party."
- **The tool's own docs for its setup.** "Follow the SOPS
  documentation to establish your encryption option." The page covers
  only the Windsor side.
- **A table where a list would repeat itself.** The owner asked for a
  table of file names and of error messages, not prose.
- **Fewer facts than the outline.** The owner left out about a third of
  the outline: the PowerShell search, `--verbose`, cache coverage, the
  masking length floor. Outline facts are a menu. A verify pass does
  not add them back.

## Techniques worth stealing

The anti-voice list says what to cut. These are the moves the best
slightly technical docs — Django's tutorial, Stripe's quickstarts,
the Rails getting-started guide — actually make. They're checkable:

- **Show the payoff before the prose.** Lead with the command that
  produces a result, then explain it. The page structure template's
  "minimal example up front" is this rule.
- **Predict the reader's next question and answer it in the same
  sentence.** "which `up` does not request on its own" pre-empts "why
  not?" without a digression.
- **Be honest about scope and the ugly parts.** "There is no
  `--force`." "It does not touch live cloud resources." A named limit
  reads as competence; a glossed one reads as marketing.
- **Concrete, memorable example values over `foo`/`bar`.** Real
  context names (`local`, `staging`), real paths, real output.
- **Vary sentence length on purpose.** A long sentence that carries
  the mechanism, then a short one that lands it. A run of uniform
  medium-length sentences is the deepest AI tell — deeper than any
  single word.
- **One idea per page; link out for the rest.** Don't fold reference
  detail into a how-to. The [two-tier seam](#two-tier-pages) is where
  the extra detail goes.

## Calibration samples

Rules tell you what to avoid; samples tell you what to hit. These
three excerpts are one per register in [page types](#page-types). Read the
matching one before you write that page type, and match the *rhythm*,
not the content. The overview lead below is the docs owner's own
writing — when a generated draft and these samples disagree, the
owner's prose wins.

These samples calibrate the sentence. For whole sections, read the
Contexts chapter: [`contexts/overview.md`](../../../content/contexts/overview.md),
[`contexts/environment-injection.md`](../../../content/contexts/environment-injection.md),
and [`contexts/trusted-folders.md`](../../../content/contexts/trusted-folders.md).
The docs owner authored it in the
[textbook register](#the-textbook-register), and it is the voice
sample for every drafting session. Read it before you draft a chapter.

### Guide tier (how-to) — [`contexts/lifecycle.md`](../../../content/contexts/lifecycle.md)

> Host networking and DNS need elevation, which `up` does not request
> on its own. It hands that to `configure network` instead: sudo on
> macOS/Linux, an Administrator PowerShell on Windows.

Why it works:

- **Varied rhythm.** A long sentence carries the mechanism; a short
  colon-clause names the three cases. Not two uniform sentences.
- **Concrete, not abstract.** Names the exact command and the exact
  elevation per OS — never "the appropriate permissions."
- **Answers the next question inline.** "which `up` does not request
  on its own" pre-empts "why doesn't `up` just do it?" without a
  digression.

### Under the hood (explanation) — [`contexts/trusted-folders.md`](../../../content/contexts/trusted-folders.md)

> Before a protected command reads the project, Windsor finds the
> project root by walking up from the current directory, up to 10
> levels, looking for `windsor.yaml` or `windsor.yml`. The project is
> trusted when its root, or a directory above it, is in the trust file.
> Windsor compares whole path components, so a listed `/work/proj` does
> not trust `/work/proj-other`.

Why it works:

- **Mechanism first, third person about the system.** The subject is
  Windsor and the verb is what it does: "finds," "compares." No
  second-person hand-holding.
- **Plain words for a precise idea.** "Walking up… looking for" beats
  "performs an upward traversal in search of."
- **A real limit and a real counterexample.** "Up to 10 levels" and
  "`/work/proj` does not trust `/work/proj-other`" answer the two
  questions a careful reader asks next.

### Section / overview lead (explanation) — [`components/terraform.md`](../../../content/components/terraform.md)

> Windsor builds the stack sequentially, threading each component's
> Terraform output values to the input values of the components that
> depend on it.

Why it works:

- **States what the system does, no windup.** No "X is a Y that…"
  definition-thesis, no analogy, no "for you." Subject, verb, object.
- **Dense with real nouns.** "threading output values to input values
  according to the facet definition" carries the mechanism; the work is
  in the nouns, not the adjectives.
- **No em-dash, no flourish list, no trailing reassurance clause.** Two
  plain declarative sentences. This is the truest target here: the docs
  owner wrote it, not a model.

## Page structure

````markdown
---
title: ...
description: ...
---

Lead paragraph — 2-3 sentences. What this page covers, who it's
for, what the reader can do after.

```bash
# Minimal example up front (how-to pages)
windsor init local
```

## Anatomy

What the moving parts are. Table or mermaid if relationships are
non-obvious.

## Walkthrough

Sequential steps. One command + one paragraph each. Not the other
way around.

## Troubleshooting

Symptom · cause · fix. Three to five entries max — link reference
for the full list.

## Where to next

- [Related page](../section/related.md)
- [Reference](https://www.windsorcli.dev/reference/cli/...)
````

Drop a section if a page genuinely doesn't need it. Don't pad. The
skeleton is a menu of headings, not a form: a concept page can be a
lead plus a few concept sections written in the
[textbook register](#the-textbook-register).

## Link conventions

- **Target in this repo → relative `.md` path**: `[schema](../blueprints/schema.md)`,
  `[first project](../getting-started/first-project.md)`. They resolve in
  GitHub's raw view and for agents fetching the raw page; the website
  rewrites them to clean routes (`/blueprints/schema`) when it vendors the
  docs. Don't use bare site paths (`/blueprints/schema`) — they're dead when
  the raw `.md` is read on its own.
- **Target not in this repo → `windsorcli.dev` URL**: `cli`/`core` reference
  or anything off-repo, e.g.
  `[the up command](https://www.windsorcli.dev/reference/cli/commands/up)`.
  There's no local file to reach with a relative path; the URL works on
  GitHub and the website localizes it to a root-relative path at vendor time.
- External links: `[label](https://...)`. Bare URLs only inside code
  blocks.
- Every link should pay rent — what does the reader learn by
  following it?

## Code fences

- Always declare a language: `bash`, `yaml`, `terraform`, `mermaid`,
  `text` for plain output.
- Prefer copy-pasteable. Placeholders use angle brackets:
  `windsor init <context>`.
- Show output when output is the point. Hide it otherwise.
- Long output goes in `<details>` with a one-line `<summary>`.
- Introduce each listing with a sentence that names what it shows. A
  trimmed listing says so and links to the full file.

## Callouts

GitHub alerts hold asides. Raw markdown shows them as a blockquote,
GitHub renders them natively, and the website renders them through
`src/lib/remark-github-alerts.mjs`.

```markdown
> [!NOTE]
> `backend/s3` only appears when Windsor manages the state bucket.
```

- `NOTE`: context the reader can skip without going wrong.
- `TIP`: a faster way to do what the text just described.
- `IMPORTANT`: a requirement the step depends on.
- `WARNING`: destroys data or breaks a running cluster.
- `CAUTION`: cannot be undone.

The `[!TYPE]` marker sits alone on the first line. One point per
callout, never two back to back, and rarely more than two or three on
a page.

## Media placeholders

Where a page calls for a recording or screenshot that doesn't exist
yet, use the shared placeholder image so the gap shows in review.
This image line marks a missing recording of `windsor up --wait`, and
its alt text tells whoever records it what to capture.

```markdown
![windsor up --wait bringing the local stack to ready](../assets/media-placeholder.svg)
```

Every section sits one directory under `content/`, so the path is
always `../assets/media-placeholder.svg`. To fill a gap, change the
image target; `grep -r media-placeholder.svg content` lists the open
ones.

## Mermaid

Use when spatial relationships matter (host / container / cluster
boundaries). Don't use as a fancy bullet list.

```mermaid
flowchart TB
    subgraph Host["Host machine"]
        Shell["Shell + hook"]
    end
    subgraph Docker["Docker daemon"]
        DNS["dns.test · 10.5.0.3<br/>CoreDNS for *.test"]
    end
```

Conventions:

- One `subgraph` per boundary
- `TB` for hierarchy, `LR` for pipelines
- Each node has a name and a one-line role
- Reference: `content/workstation/overview.md`

## Terminology

| Use         | Not                          |
|-------------|------------------------------|
| Windsor CLI | `windsorcli`, `WindsorCLI`   |
| Kubernetes  | `K8s`, `k8s`                 |
| GitHub      | `Github` (lowercase `github` is fine in URLs/paths) |
| macOS       | `MacOS`, `Mac OS`            |
| open-source (adj.) | `open source` (adj.)  |

Vale's `Windsor.Spelling` rule auto-swaps these.

## File naming and IA

- All pages live under `content/` — for example,
  `content/workstation/overview.md`
- Filenames: kebab-case (`first-project.md`)
- Each section has an `overview.md` that establishes scope and links
  to children
- Don't duplicate filenames across sections without a section prefix
  in the title
