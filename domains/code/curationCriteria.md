# Curation criteria: code (short problem solutions)

To be rated by programmers.

Source: MIT-licensed GitHub repositories, at revisions committed in 2020 or
earlier (see `CREDITS.md`). Pool: 20 human solutions to easy, LeetCode-style
or small practical problems, and 20 AI counterparts, one per human solution.

Each artifact is one file: the problem statement as a leading comment or
docstring, then the solution. The survey shows the file as a single code
block, so the statement is inside the file. The problem statement (with
examples) was written by AI and added by the curator; a human solution and
its AI counterpart share the same statement.

## Criteria

All selected solutions must:

1. **Provenance.** A dated public record of the exact revision shown (commit
   timestamp before 2021, not a stated date). Nothing enters the pool on the
   grounds that it reads as human-made.
2. **Length.** Under 40 lines of solution, excluding the problem statement.
   Non-trivial, but quickly understandable.
3. **Assessable in seconds.** An easy algorithms problem or a practical one
   such as file operations. No external dependencies.
4. **Language.** Widely readable: Python, Java, TypeScript, or simple C/C++.
5. **Readability.** No highly language-specific patterns or non-standard
   syntax.
6. **Comments.** Allowed, but not ones that are especially verbose, off
   topic, non-English or inaccurate.
7. **Standalone.** No helper code outside the file, no references to a class
   or test harness the rater cannot see.
8. **Licence.** A permissive licence that allows reuse.
9. **Content.** Problem statements and identifiers free of slurs, politics
   and other sensitive content.

Some human solutions were lightly edited by hand to present better in this
context (e.g. function renaming), and the four practical scripts were trimmed
to their core function.

## AI counterpart

- **Input.** The problem statement only (the same header as the human file).
- **Generation.** Claude (Fable 5.1), one fresh agent per file, asked to
  write a solution below the header, with no other file or tool access.
- **Post-processing.** None.
