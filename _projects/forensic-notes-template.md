---
title: "Digital forensics examination notes template"
date: 2026-8-1
category: academic
tags: [digital-forensics, documentation, incident-response]
summary: "A standardized examination notes and chain-of-custody template, now in its second revision and in daily use by around ten analysts at the TN Tech CEROC Student-SOC."
pdf: /files/forensic-notes-template.pdf
pdf_title: "Examination notes template (v2)"
---

I wrote the examination notes template used by analysts at the student SOC to assist in the standardization and process that analysts used during assesments and exercises. It is now on its second revision for my own personal mock investigations but the origional format is still used for real client assessments.

## Why it exists

The goal and motivation for creating the template is simple. At any point during or after an investigation a second examiner should be able to pick up the notes from one examiner and be able to reproduce the work, step for step, without asking the original analyst a single question. A conclusion that can't be traced back to a specific tool, a specific command, and a specific piece of evidence isn't defensible. 


## What it captures

The document walks an examiner or reviewer through four stages that I have outlined within the document.

**Summary information.** Examiner and case agent details, the requestor, and the four dates that bound the engagement: request, items received, evaluation started, and evaluation completed. Every submitted item is logged with a label, a description, and an MD5 hash, alongside a post-evaluation match checkbox. The hardware and software used are also recorded down to version and build.

**Request details.** A short narrative of who asked for what, followed by the request objectives as a numbered list. Writing the objectives out explicitly keeps the examination scoped and gives the final report something concrete to answer against while ensuring that investigative actions stay within the bounds of what would be in the real world, official warrants.

**Pre-examination.** Evidence designations and labeling conventions are agreed and recorded first. Working copy creation is timestamped to the second, and each downloaded or submitted file gets a hash verification before anything is touched.

**Examination.** Each tool, applied to each submitted item, gets its own lab case table with a date, initials, and the steps taken, including screenshots. The rule is that a new tool, or the same tool applied to a different item, starts a new table. Exact shortcuts, commands, navigation paths, and filters are written out rather than summarized. Anything extracted outside a capture session or disk image be it individual packets or exported images is logged by filename.

**Post-examination verification.** Start and finish times recorded as precisely as possible, a closing MD5 hash to prove the evidence was unaltered, and a record of every piece of derivative evidence produced by filename and location. For my mock investigations this recorded evidence storage is just folders and subfolders on a usb drive representing say evidence storage or some more official system.

## Design decisions worth calling out

- **Hash on both ends.** The post-evaluation match checkbox makes integrity a yes/no fact at a glance rather than something a reviewer has to reconstruct.
- **One table per tool, per item.** Tool provenance stays unambiguous even when three tools touch the same drive image.
- **Commands verbatim, not paraphrased.** "Filtered for DNS traffic" is not reproducible. The actual filter string is.
- **Initials and date on every row.** Accountability sits at the line level, not the document level.
- **Derivative evidence tracked explicitly.** Outputs are evidence too, and they need the same location discipline as the originals.

## Current use

Roughly ten analysts work from this template on live client casework, and it is the documentation standard I use for my own mock investigations.

## A note on this copy

The version published here is the blank template. No case data, client information, or real evidence hashes are included.