# Additive-manufacturing degree-thesis profile (`am-thesis`)

## Activation and scope

Apply this profile when the user requests mechanical/additive-manufacturing degree-thesis work, explicitly invokes `am-thesis-adapter`, or project instructions select `am-thesis`. It governs domain-specific defaults for the current task. Explicit user and project requirements remain authoritative. Keep the family's Humanization -> Common preflight, factual accuracy, permissions and specialist responsibilities.

Read the actual thesis project's AGENTS.md and supplied materials. Work from the established project root and canonical artifacts. Do not infer an entire thesis, school template, machine configuration or experimental result from the topic alone. Do not copy private project facts into this public skill repository.

## Thesis argument and review

Distinguish degree thesis from journal/conference manuscripts. Explain the thesis-wide question, each chapter's question, method, evidence, established conclusion and its relationship to the next chapter. Preserve necessary derivation and scientific explanation. Do not impose a CCF conference outline, page limit, leaderboard criterion, acceptance score or requirement that every chapter independently meet a top-conference novelty threshold. For thesis review, report scientific soundness, evidence, chapter coherence, terminology and actual school requirements, with located actionable findings. If a school template is absent, assess the supported content without claiming school-format compliance.

## Engineering evidence

Adapt evidence design to the real process, geometry, material, algorithm or numerical model. For overhangs distinguish geometric criteria from process/material printability. For slicing and toolpaths define representations, tolerances, continuity, constraints and comparable inputs. For simulation preserve model assumptions, material parameters, loads/boundaries, discretization and solver conditions. Distinguish numerical verification, calibration, independent physical validation and uncertainty; require only the checks relevant to the claim. Record true independent experimental units and repetitions. Repeated measurements of one specimen do not create independent specimens. Algorithmic ablation alone does not prove a physical mechanism. Keep actual units, uncertainty and conditions; never fabricate missing numbers or establish physical validity from a plausible contour plot.

## Literature coverage and Zotero

For this profile, replace the generic CCF source/venue preference and blanket publisher exclusion with the project's actual source policy and content-based assessment. CCF rank is not an engineering relevance metric. A publisher's identity alone neither excludes a relevant paper nor establishes quality. Verify claims in original passages and preserve publication/version status. Use materials/manufacturing/mechanics publishers, DOI records and available scholarly databases as appropriate; include computing papers when relevant to the actual method.

Use exactly these four top-level Zotero categories: `01_悬垂区域`, `02_切片`, `03_路径规划`, `04_仿真`. Infer second-level topics from actual papers. Search for existing DOI/title/version matches before creating items; one item can belong to multiple collections.

For legitimate OA full text, retrieve the actual PDF and import/attach it to the correct item through the connected Zotero workflow, preserving the project's NAS convention. For inaccessible/non-OA full text, import verified title, authors, year, DOI, abstract and publication fields when available; leave PDF completion to the user. Do not fabricate unavailable fields or claim import without a returned item/attachment identity. If the host lacks writes or downloads, provide an explicit pending queue instead of claiming completion.

Every numbered reference in a reading/research note has two independent links. The following is syntax guidance; actual delivered note links must be rendered without a code fence:

```text
[reference-id](<actual-percent-encoded-file-URI-or-DOI>) ([Zotero](zotero://select/library/items/<actual-key>))
```
 Resolve the actual existing PDF under the NAS `ZoteroAttachments/Resources` root specified by the project, and use a standard percent-encoded `file:///` URI. Do not derive filenames from paper titles. If PDF is not in the library, link to the verified DOI. Obtain missing identities rather than inventing links. Do not wrap Markdown links in multiple backticks or code fences. This note convention does not change a university's manuscript citation style.

Discover the host's actual Zotero capabilities rather than assuming connector names. Inspect attachment metadata, the file, and paper identity before asserting a verified local reading link. In the companion personal adapter, `scripts/zotero_links.py` can format links from verified values; its presence is optional and must not be assumed on other machines.

## Thesis-outline versioning

Use `01-outline/04_第四章写法/03_大论文准备/` under the established thesis root. Inspect the latest relevant outline before editing. New major versions use `YYYYMMDD_<主题>_vXX.md`, with the user's local date and a verified next version number. Small wording edits, subsection adjustments, added citations or parameters update the current latest file. Substantial chapter restructuring, core validation logic or experimental storyline changes create a new version while preserving the previous one. Put one short date/change line at the beginning. Apply this outline-specific rule instead of the generic CCFA working-directory default; other artifacts keep their existing canonical locations.
