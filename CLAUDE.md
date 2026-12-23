# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A research repository, not a software project: there is no build, lint or test step. It evaluates the **City of Brooksville, Florida** Building Division: permit fees, inspection fees, yearly volume and budget. Hernando County's separate building department is out of scope.

## How the pieces relate

- `docs/` holds unmodified city PDFs, the source of every figure. Don't edit them.
- `README.md` is the report. Figures cite a source file and **PDF page numbers**, not printed page numbers, and the Documents table maps each file to its city URL.
- `reports/*.pdf` is a rendered snapshot of `README.md`. It does not update itself, so regenerate it when the README changes.
- `records-requests/` holds draft public records requests for data the city does not publish. The README's "Gaps and caveats" section links to them.

A new source document needs the file in `docs/`, a row in the README's Documents table, and a regenerated PDF.

## Data pitfalls

- The city's fiscal year runs October 1 to September 30; FY 2027 starts October 1, 2026.
- `permits-2024-02-posted-as-feb-2025.pdf` holds February **2024** data that the city posted as February 2025. The real February 2025 log is missing, and its count is inferred from the adjacent months.
- Count applications from the span of application numbers (`24-1767` to `24-1854`), not printed rows, because some logs omit rows.
- Permits issued per year (about 775) is an estimate, and inspections per year is unknown. Keep the README's distinction between published, derived and estimated figures.
- `fee-resolution-2026-17-fy2026-27.pdf` is the current fee schedule. The other files in `docs/fees/` are older.
- The permit logs contain names and addresses of applicants and property owners, and the GitHub repository is public. Don't copy those details into the README or reports.

## Commands

Extract text from a PDF with macOS PDFKit (no `pdftotext` needed). Output is split by `=====PAGE n` markers that match the README's PDF page citations. Columns often come out jumbled, so check table values against the page itself.

```bash
osascript -l JavaScript -e 'ObjC.import("PDFKit"); function run(a){var d=$.PDFDocument.alloc.initWithURL($.NSURL.fileURLWithPath(a[0])),o="";for(var i=0;i<d.pageCount;i++){var s=d.pageAtIndex(i).string;o+="\n=====PAGE "+(i+1)+"\n"+(s.isNil()?"":ObjC.unwrap(s))}return o}' "$PWD/docs/budgets/budget-fy2027.pdf" > /tmp/out.txt
```

Regenerate the report PDF by converting the README to HTML, then printing it with headless Chrome:

```bash
uv run --no-project --with markdown python -m markdown -x tables -x toc -x sane_lists README.md > /tmp/report.html
```

```bash
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless --user-data-dir=/tmp/chrome-report --no-pdf-header-footer --print-to-pdf="$PWD/reports/brooksville-building-department-evaluation.pdf" file:///tmp/report.html
```

Before printing, edit the HTML so that it:

- has `<!doctype html>`, `<meta charset=utf-8>`, a title, and print CSS (Letter page, bordered tables, repeated table headers)
- drops the README's "PDF version of this report" line
- points `docs/...` links to their city URLs from the Documents table, and turns other relative links into plain text, because relative links would become local `file://` paths

Look at the rendered pages afterward.

## Git

The default branch is `master`. Do not create or rename to `main`.
