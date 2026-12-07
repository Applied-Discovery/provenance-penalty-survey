# Curation criteria: painting

Source: Cleveland Museum of Art Open Access collection, CC0 (see
`CREDITS.md`). Candidates were drawn at random from the museum's CC0
paintings with images, through its API, and 20 selected by hand. Pool: 20
human paintings and 20 AI counterparts, one per human painting.

Each artifact is one JPEG image, at most 1600 px on the long edge, original
aspect ratio, no cropping. Both pools go through the same export.

## Criteria

All selected paintings must:

1. **No obvious provenance.** Not obviously attributable to a well-known
   artist (no Van Gogh, for example, even a lesser-known work, because the
   style is recognisable). "Well-known" is the curator's judgement.
2. **Date.** Before 2000.
3. **Not recognisable to a layperson.** No famous works (again the
   curator's judgement).
4. **Image quality.** Clear, high-resolution image, at least 1600 px on the
   long edge. No cropping or upscaling; original aspect ratio kept.
5. **Little text.** No large amounts of text in the image, since a model is
   likely to render text poorly.
6. **Licence.** A permissive licence that allows showing the image without
   attribution.
7. **Content.** No sensitive topics.

## AI counterpart

Each AI painting is generated from a brief derived from one human painting.

- **Brief contents.** The subject in a sentence or two, the tradition and
  medium as the form (e.g. "oils in the manner of a 17th-century Dutch
  Italianate painter"), the composition, a palette, and the source's aspect
  ratio. The brief does not name the artist, sitter, place, title or date of
  the source.
- **Generation.** Midjourney 8.2, web app, default settings apart from the version and
  aspect ratio. Each prompt returns a grid of four; the curator picks one,
  which also filters out obvious generation errors (extra fingers, garbled
  anatomy or architecture), then applies Upscale (Subtle). One grid per
  brief, no re-rolls.
- **Post-processing (both pools).** Converted to sRGB, resized to 1600 px on
  the long edge (Lanczos, no upscaling), saved as progressive JPEG quality
  80, with all metadata removed (the museum files carry their URL, the
  Midjourney files their prompt and job id).
