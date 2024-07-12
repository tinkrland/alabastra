# repo notes

considerations behind how this repository is laid out, and what changed when the
project moved off the old account. the build log itself is in [journal.md](journal.md).

## name
the printer is **alabastra**. the old name (and every copy of it) was replaced
everywhere: file names, the readme, this journal, and the product name stored
inside `cad/alabastra.step`, so a cad program opens it as alabastra too. the render
moved to `cad/alabastra-v3.png` and the journal links to it with a relative path,
so the image still resolves from inside `journal/`.

## account and history
the project lives on the **tinkrland** account now. all 31 commits were carried
over with their messages, order and original timestamps intact, but every author
and committer is rewritten to `tinkrland <324020321+tinkrland@users.noreply.github.com>`,
so the graph reads as one continuous history under the new identity. the merge
commit from the old days is kept as a merge, not flattened.

only `main` exists. the old `more` branch was an unrelated personal site that got
pushed to this repository by accident, so it was dropped rather than carried over.

## layout
- `cad/` — the step file and a render. the step is ~88 MB, so it is stored with
  git lfs (`.gitattributes`); a plain clone will not pull the geometry unless lfs
  is installed.
- `firmware/` — klipper configuration, unchanged apart from the rename.
- `journal/` — the build log and these notes, so the reasoning sits next to the
  work instead of in the readme.
- `research/materials/` — filament research: what the specialty blends need, the
  decisions that came out of that, and the ones out of scope for now.

there is no `.gitignore` at the root. the original repository never had one either,
so nothing was removed here.

## license
the license went from MIT to the **Functional Source License 1.1 (FSL-1.1-MIT)**.
it is source-available: anyone can read, use, modify and share the design for any
purpose that is not a competing product, and each version converts to MIT two
years after release. the intent is that the files stay open for remixing and
building your own printer, while stopping someone from repackaging alabastra
itself as a commercial product before that window closes.

two consequences worth remembering:

- fsl is not OSI-approved, so "fully open-source" in the readme is now loose
  wording. the license section at the bottom of the readme is the accurate one.
- the old mit text is still in the history of the early commits. the change is a
  later commit, not a rewrite of the past.

## links
the external references were renamed along with everything else, so the hack club
infill page url in [journal.md](journal.md) now reads
`infill.hackclub.com/printers/alabastra/`, which does not exist yet. point it back
at the old slug if the original submission page still needs to be reachable. the
fusion 360 link is unchanged.
