---
name: ts-vue-comment-rules
description: Rules for writing or editing comments in TypeScript and Vue code. Use whenever adding, changing or reviewing comments in .ts or .vue files.
---

# TS / Vue comment rules

Default: no comment. Comment only what the code cannot say.

- **Do**: why (reason, constraint, firmware/ticket reference), surprising code, exported names.
- **Don't**: restate code or name, change history ("now uses X", "fixed Y"), obvious behavior, every parameter.
- **Style**: `//` line comments only, no JSDoc `/** */` blocks.
- **Width**: wrap at the repo's Prettier `printWidth`, indentation included; Prettier does not wrap comments. When `.editorconfig` and the Prettier config differ, follow Prettier.
- **Declarations (exported functions, types, components)**: comment above, starting with what it does, full sentence. Only when the name does not say it all.
- **Vue**: `<!-- -->` in the template only for non-obvious rendering (v-if reason, slot use); `//` in `<style>` only for non-obvious values.
- **Lint directives**: `// eslint-disable-next-line <rule> -- reason` (or the repo linter's own prefix, e.g. `oxlint-disable-next-line`), one named rule, never file-wide. `// @ts-expect-error: reason`, never `@ts-ignore`.
- **In-body, end-of-line**: no format rule, follow the file's style.
- **Language**: write comments in ASD-STE100 Simplified Technical English.
- **No em dashes**: write the sentence again with a colon, commas or parentheses, or make two sentences.
- **Existing code**: don't touch comments out of scope; when fixing one, keep the original wording; remove stale ones.
