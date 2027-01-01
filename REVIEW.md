# Review rules

This repository holds the general Windsor documentation. The pages under
`content/` are published at `https://www.windsorcli.dev`, and agents also read
the raw `.md` files one page at a time.

Report as important:

- A command, flag, config field, path, or default that contradicts another page
  or example in this repository. The review cannot read `windsorcli/cli` or
  `windsorcli/core`, so do not report one only because you cannot confirm it.
- A step that fails or loses data when a reader follows the page in order.
- A link that CI does not check and that is broken: a wrong `#anchor`, or a
  renamed or removed heading or page that other pages still link to.
- A link to a page in this repository that is not a relative `.md` path.
- A link to a page outside this repository that is a bare site path, or that
  does not start with `https://www.windsorcli.dev` when it points at the site.
- MDX, JSX, or Astro syntax in a page.

Report as a nit:

- Text that depends on a page or section the reader may not have seen.
- A term that a page uses before it defines it or links to its definition.
- A promise of a feature that does not exist yet, such as "will support".

Do not report what CI checks: frontmatter, spelling, Markdown lint, Vale errors
and warnings, or future-work headings.

The shared workflow that `claude-code-review.yaml` calls sets the job conditions,
permissions, concurrency, and credential scan. Do not report one as missing from
the caller.
