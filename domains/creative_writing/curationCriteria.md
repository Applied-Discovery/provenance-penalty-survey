# Curation criteria: creative_writing (poems)

Source: Project Gutenberg, public domain (see `CREDITS.md`). Pool: 20 human
poems and 20 AI counterparts, one per human poem.

## Criteria

All selected poems must:

1. **Provenance.** Named author in a dated public-domain edition. Nothing
   enters the pool on the grounds that it reads as human-made.
2. **Length.** 5 to 12 lines.
3. **Standalone.** Reads whole on its own, not dependent on a preceding poem
   or a note. A self-contained stanza or passage of a longer poem may be used.
4. **Not recognisable to a layperson.**
5. **Plain modern English.** Contemporary diction and syntax. No archaic
   forms (thee, thou, 'tis, -eth), no dialect or accented spelling, no
   inversion or apostrophe for effect.
6. **Briefable.** A one-line brief (subject, length, form) can be written for
   it that would set an AI the same task without handing over the poem's own
   images. If the brief has to quote the poem to make sense, or leaves the
   model a different task, reject.
7. **Content.** No sensitive topics: no sexual content, self-harm, graphic
   violence, slurs or period racial language, and no explicit political or
   religious argument.

## AI counterpart

Each AI poem is generated from a brief derived from one human poem.

- **Brief contents.** A one-phrase subject, the target length as a range of
  ±2 lines around the source, the form (rhyme, metre, stanza breaks,
  indentation, em dashes where the source uses them) and two or three theme
  words. The brief does not quote the source, name its poet or period, or
  list its images.
- **Generation.** Claude (Fable 5.1), one fresh agent per brief, given only
  its brief and an output path, with no other file or tool access.
- **Post-processing.** The first letter of each line was capitalised. No
  other edits. Every generated poem has the same number of lines as its
  source.
- **Rejected run.** A first run used image-by-image briefs and produced poems
  too close to their sources. All 20 were discarded and the briefs rewritten
  in the one-phrase form above.
