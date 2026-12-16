# Design-to-print PDF pipeline (without desktop publishing software)

**Type:** Claude Code workflow on a local machine (scripts + PDFs), run as a test.

## Problem
The team was deciding whether it still needed paid desktop publishing licences, which were used mainly to turn design files into print-ready PDFs. Someone had to show whether a design tool export + Claude could produce a file a print shop would accept.

## What it does
Takes a large-format artwork (a 600 × 1500 mm banner with photos, a coloured background and text) and produces:
- a full-size print PDF in CMYK, with bleed;
- a 1:1 crop on A3, so a real section can be test-printed in the office.

## Steps
1. **Read the reference:** the PDF the print shop currently receives, to copy size, bleed and colour values.
2. **Rebuild the artwork** from the design file's assets.
3. **Colour:** convert to CMYK using the **official values from the master file** (not automatic conversion: auto-converted yellow came out wrong in the first version). Version 2 used the official CMYK table.
4. **Resolution check:** measure the effective ppi of every placed image at final size. Report which ones fall under the usual ~300 ppi target.
5. **Upscale where needed:** when larger originals did not exist, run an open-source AI upscaler on the low-resolution images only, and keep a before / after crop for review. Version 3 roughly doubled the effective ppi of the weakest images; everything else stayed identical.
6. **Deliver** both PDFs plus before / after crops in the thread where the production lead asked for the test. Nothing in the team's shared files is modified (read-only).

## Versioning
Each version in its own folder (`v1`, `v2-cmyk-master`, `v3`), scripts kept next to the output so the run can be repeated.

## Status
Test delivered; waiting for a physical test print. Turning it into a step of the production pipeline is parked until the print result, an official CMYK table for every colour token, and a rule to keep original-resolution photos in the design file.

## Lessons
- Chat previews may not render a print PDF correctly; check the downloaded file.
- Do not repeat measurements from memory: re-measure before sending numbers.
