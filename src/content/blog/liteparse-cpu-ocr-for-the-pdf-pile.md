---
title: "LiteParse: CPU OCR for the PDF pile"
date: 2026-11-28
tags:
  - ai
  - programming
summary: "Scanned PDFs have no text layer to extract. On an M1 Pro, LiteParse with OCRia-nano-1 turned a three-page CC0 scan into structured Markdown about 3× faster than its bundled Tesseract path, with a real table instead of a word salad."
---

A lot of “PDFs” in a local RAG pile are still page images: no text layer, so `pypdf` returns empty and a hosted OCR call means the file leaves the machine. Classical Tesseract still works, but tables and reading order are where agents trip when they try to index the result. [LiteParse](https://developers.llamaindex.ai/liteparse/) (Apache 2.0, from the LlamaIndex folks) is a local parser with bounding boxes and selective OCR. [OCRia-nano-1](https://x.com/jerryjliu0/status/2124909031999553926) is their 8.1M-parameter open-weight first pass that runs on CPU. I timed both OCR backends on the same scanned fixture on a laptop.

I used LiteParse **2.21.4** with `ocria-nano@1.0.0` (~75 MB under `~/.cache/liteparse/models/`) on an Apple M1 Pro. The headline fixture is [Filedone’s three-page scanned library report](https://filedone.ai/sample-files/sample-multi-page-scanned-pdf) (CC0, image-only, 150 dpi, each page skewed a little differently, with invented numbers and a published answer key). Native extraction finds zero characters. `lit is-complex` marks every page `needs_ocr: true` with reason `scanned`. With `--no-ocr`, Markdown is empty page placeholders. Enabling OCR is what makes the file usable.

<img
  src="/me/images/blog/liteparse-scanned-report-page1.webp"
  alt="First page of a fictional scanned library annual report: headings, paragraphs, and a visits-by-quarter table, marked SPECIMEN."
  width="905"
  height="1280"
  decoding="async"
  fetchpriority="high"
/>

*Page 1 of the CC0 fixture (Filedone). No text layer; OCR is required.*

## End-to-end parse times on the same three pages

I timed `lit parse … --format markdown --ocr-backend {tesseract|ocria-nano}` five times after a warm run and kept the median. Times are wall clock for the full CLI parse on this machine.

| Backend | Median (s) | Pages/s | ms/page | Notes on this file |
| ------- | ---------- | ------- | ------- | ------------------ |
| `--no-ocr` | 0.056 | — | — | No usable text |
| Tesseract (bundled) | **1.175** | 2.55 | 392 | Missed `Apr - Jun 2025`; table flattened |
| OCRia-nano-1 | **0.402** | 7.47 | 134 | Quarter label + Markdown table intact |

That is about **2.9×** faster end-to-end for OCRia-nano on this fixture (1.175 / 0.402). Jerry’s launch note quoted ~426 ms per page on CPU for the model path; my median works out nearer **134 ms/page** amortized across three pages of this particular scan on an M1 Pro at LiteParse’s default DPI for the nano backend. Treat that as a machine-and-file number.

A one-page CC0 maintenance notice from the same series showed the same shape in a paired run: Tesseract **1.079 s**, OCRia-nano **0.367 s**. On the three-page report, the Markdown quality gap was as useful as the timing gap.

## What the Markdown actually looked like

I checked Filedone’s answer-key strings in the Markdown (library name, visits heading, `Apr - Jun 2025`, `9,620`, `41,280`, `Council grant`, `62,000`, `73,570`). Tesseract missed the hyphenated quarter label (`Apr Jun 2025`) and scrambled the opening prose into out-of-order fragments. OCRia-nano kept those strings and kept paragraphs readable. The page-footer `SPECIMEN` stamps showed up in OCRia’s JSON boxes; the Markdown export dropped them (Tesseract kept them in Markdown).

The visits table shows the gap. Tesseract returned a column salad:

```text
2. Visits by quarter

Quarter

Apr Jun 2025
Jul Sep 2025
…
Days open
76 302
Visits Per day 9,620 130
```

OCRia-nano returned a Markdown table the answer key can grade against:

```md
## 2. Visits by quarter

| Quarter | Days open | Visits | Per day |
|---|---|---|---|
| Apr - Jun 2025 | 74 | 9,620 | 130 |
| Jul - Sep 2025 | 75 | 9,975 | 133 |
| Oct - Dec 2025 | 77 | 11,165 | 145 |
| Jan - Mar 2026 | 76 | 10,520 | 138 |
| Year | 302 | 41,280 | 137 |
```

Word counts were close (about 556 vs 513). For an agent that chunks Markdown into a local index, a real table beats a longer bag of misplaced numbers.

## How LiteParse decides to OCR

LiteParse’s pitch is spatial parsing first: PDFium for born-digital text with boxes, then OCR only where native extraction did not find text (or on embedded images). That matched the control run: `--no-ocr` finishes almost instantly and yields nothing; OCR is the difference between an empty document and something you can feed a retriever. After `lit models pull ocria-nano`, the default `--ocr-backend` becomes `ocria-nano`; `--ocr-backend tesseract` forces the bundled engine for a fair A/B on the same CLI.

OCRia-nano is a small ONNX package (detector, script router, recognizers, layout/table model) aimed at high-volume first passes. The LiteParse docs still point larger or nastier pages at heavier VLMs when you need more visual accuracy. The weights use a modified OpenRAIL-style model licence; LiteParse itself stays Apache 2.0. The launch post invites a conversation for commercial use.

## What I would wire next

For a laptop ingestion path I would keep born-digital conversion on a layout extractor when `needs_ocr` is false, and route scanned pages through `lit parse --format markdown` with OCRia-nano as the default first pass, storing Markdown plus JSON boxes beside the original PDF. Hard pages (dense forms, handwriting, bad scans) get a second tool call to a larger vision model. Complexity detection up front is useful for cost and latency estimates before you chew a whole directory.

I already wrapped a local born-digital PDF GUI in [openChecker](/me/blog/openchecker-a-local-pdf-gui/) and left OCR off on purpose because a second model stack was not something I wanted to boot casually. An 8M-parameter CPU package that installs with `lit models pull` changes that for scanned pages, as long as you treat it as a first pass with measured failure modes.

This is one CC0 fixture and a couple of siblings on one Mac, not ParseBench. Tables looked good here; forms and stamps will need their own samples. Quality for agents still depends on what you do after Markdown lands—chunking, ACL, and retrieval are separate problems.

## Sources

- [Jerry Liu on OCRia-nano-1](https://x.com/jerryjliu0/status/2124909031999553926) · [LiteParse docs](https://developers.llamaindex.ai/liteparse/) · [OCR guide](https://developers.llamaindex.ai/liteparse/guides/ocr/)
- [Filedone multi-page scanned PDF (CC0)](https://filedone.ai/sample-files/sample-multi-page-scanned-pdf)
- Related: [openChecker: a local PDF GUI](/me/blog/openchecker-a-local-pdf-gui/), [LEANN: 97% less vector storage on a laptop](/me/blog/leann-low-storage-local-rag/)
