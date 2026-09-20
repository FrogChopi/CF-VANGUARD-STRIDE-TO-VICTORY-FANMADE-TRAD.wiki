# CF Vanguard: Stride to Victory — Fan Translation

Wiki of the Japanese-to-English fan translation of **Cardfight!! Vanguard: Stride to Victory!!** (3DS, FuRyu). It documents the reverse-engineering work on the ROM (extraction, file formats, patching), the tools that go with it, and the translation progress.

The documentation follows the [Diátaxis](https://diataxis.fr/) framework: four kinds of pages, each with one job.

| | **Learning** | **Working** |
|---|---|---|
| **Practical** | [Tutorials](#tutorials): follow along to learn | [How-to guides](#how-to-guides): solve a specific task |
| **Theoretical** | [Explanation](#explanation): understand why | [Reference](#reference): look things up |

The scripts in `scripts/` and the steps they implement are the source of truth; the pages describe them.

## Where to start?

- **New here?** Do the tutorial: [Build-your-first-patched-ROM](Build-your-first-patched-ROM)
- **Have a task?** Pick a how-to guide below
- **Need an exact option, format or address?** See the reference
- **Want to know why it works this way?** See the explanation pages

## Tutorials

| Page | You will |
|---|---|
| [Build-your-first-patched-ROM](Build-your-first-patched-ROM) | go from a `.cia` to a patched `.3ds` running in Citra, and change one string |

## How-to guides

| Page | Goal |
|---|---|
| [Extract-the-ROM](Extract-the-ROM) | unpack a `.cia` or `.3ds` |
| [Rebuild-the-ROM](Rebuild-the-ROM) | produce a `.3ds` after changing strings or textures |
| [Translate-with-a-local-LLM](Translate-with-a-local-LLM) | machine-translate the CSV files with Ollama |
| [Extract-and-reinject-rtz-strings](Extract-and-reinject-rtz-strings) | get the `.rtz` text out and back in |
| [Edit-textures-ctpk](Edit-textures-ctpk) | redraw the images that contain Japanese |
| [Find-and-validate-strings-in-code-bin](Find-and-validate-strings-in-code-bin) | locate the strings and pointers of `code.bin` |
| [Adapt-the-scripts-to-another-game](Adapt-the-scripts-to-another-game) | reuse the pipeline on another FuRyu game |

## Reference

| Page | Content |
|---|---|
| [Scripts](Scripts) | every script: arguments, constants, inputs, outputs |
| [Data-files](Data-files) | CSV and JSON files, their columns and rules |
| [code-bin-layout](code-bin-layout) | `code.bin` sections, addresses, string zone |
| [RTZ-format](RTZ-format) | `.rtz` container and text table |
| [CTPK-format](CTPK-format) | `.ctpk` container, list of textures to translate |
| [Translation-conventions](Translation-conventions) | tags, punctuation, keyword tokens, placeholders |
| [Tools-and-requirements](Tools-and-requirements) | software needed and where to get it |

## Explanation

| Page | Topic |
|---|---|
| [Project-architecture](Project-architecture) | the game's files, the three tracks, the pipeline |
| [code-bin-patching-strategy](code-bin-patching-strategy) | why strings are appended and pointers redirected |
| [RTZ-scenes](RTZ-scenes) | how scenes are rewritten, what is still unknown |

## Project status

- [Tracking](Tracking): global status by component
- [RTZ-file-status](RTZ-file-status): status of each `.rtz` file

## Notes

GitHub wikis address pages by file name only: folders (`Tutorials/`, `How-to/`, `Reference/`, `Explanation/`, `Tracking/`) only organise the underlying git repository and do not appear in page URLs. Page names are therefore unique across the whole wiki.
