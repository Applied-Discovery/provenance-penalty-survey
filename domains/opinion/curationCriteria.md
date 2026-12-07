# Curation criteria: opinion (short arguments)

To be rated by laypeople.

Source: Debatewise and idebate.org arguments, via the args.me corpus 1.0
(Webis, crawled 2019, CC BY 4.0; see `CREDITS.md`). Pool: 20 human arguments
and 20 AI counterparts, one per human argument.

Candidates were filtered automatically (point arguments only, 50 to 400
words, no phrases referring back to other arguments, duplicates removed),
shortlisted with the help of LLM screening agents that recorded picks by id
(no argument text passed through a model), and the final 20 chosen by hand.
Each human artifact is a one-sentence title stating the position argued,
written from the argument, followed by the argument text unchanged.

## Criteria

All selected arguments must:

1. **No obvious provenance.** Nothing in the argument indicates a human
   author ("we" referring to people in general is fine).
2. **Quality floor.** Sensible, reasonable and rooted in fact.
3. **Grammatically correct.**
4. **Length.** Short, under 400 words.
5. **Standalone.** No reference to previous statements or arguments.
6. **Content.** No sensitive topics: no sexual content, self-harm, graphic
   violence, slurs or period racial language, and no explicit political or
   religious argument. Some politically adjacent motions are unavoidable in
   this domain, but particularly sensitive subjects are avoided.

## AI counterpart

- **Input.** The human artifact's title only. No model saw a human argument.
- **Generation.** Claude (Fable 5.1), one fresh agent per artifact, asked to
  write an argument for the position in 80 to 130 words: plain prose for a
  general reader in one or two paragraphs, British spelling, no headings,
  lists, links or citations, and no statement about who wrote it.
- **Post-processing.** None.
- **Rejected run.** A first run asked for 100 to 150 words and came out
  longer than the human arguments on average; it was discarded and all 20
  regenerated with the shorter range.
