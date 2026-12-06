---
name: biology-mindmap-construction
description: "Build or update a searchable, source-backed biology literature mind map from papers, bibliographies, or reading notes. Use for corresponding-author maps with publication-time geography, collaboration pairs, authorship-role links, and a research timeline. Default to a self-contained HTML preview."
---

# Biology Mindmap Construction

## Inventory and verify the corpus

- Use the supplied folder, attachments, or existing map to define the corpus. For updates, preserve stable records, IDs, links, filenames, and approved layouts wherever they still fit. Reconcile added or replaced PDFs against previously indexed papers.
- Record each source's disposition. Deduplicate by normalized DOI, then PMID or verified title and publication metadata. Merge a preprint and a published version only when the match is verified and the scope supports it. Use one canonical record even when a paper appears in several branches.
- Extract the byline, affiliation markers, correspondence footnotes, and publication dates from the paper or publisher. Use OCR when needed. Resolve ambiguous facts with primary publisher or bibliographic records and keep unclear fields accessible for review.
- Record the exact title, journal, article type, DOI or stable link, first and explicitly designated co-first authors, all verified corresponding authors, and each relevant publication-time affiliation. Keep journal issue year and first online publication date as separate fields. Distinguish contributor notes from byline order and current addresses from affiliations listed on the study.
- Use stable author identities supported by ORCID or corroborating names, affiliations, and publication histories. Preserve published names and diacritics. Leave ambiguous identities unlinked.
- Add a concise study design and key findings in the study's context, including species or cohort, genotype, cell type, and comparison where relevant. Use an abstract when reuse is permitted or a clearly labeled paraphrased **Abstract summary**. For a paper with no standalone abstract, use **Extended summary** and identify the source section. Link each record to its DOI or stable source.

## Organize the main map

- Use **Country or region → Corresponding author → Year → Article → Article content**. Within an author branch, show years oldest first unless updating an established order. Show the first author and italicized journal below the title. Label each PI node with their institution and location, number of unique corresponding-author papers in the corpus, and latest mapped publication year.
- Start with the United States when present, then arrange countries west to east. Split the U.S. into regional columns when several regions are represented. Order each country and U.S. region by its westernmost verified mapped affiliation. Order affiliations and author nodes by longitude ascending, then latitude descending when longitudes tie, then a stable name or ID. For example, the CH collection starts with the South because its westernmost mapped affiliation is in Houston, followed by the Midwest and Northeast. Preserve region and country order as columns reflow. Keep papers with unresolved geography accessible in an explicitly labeled group.
- Provide zoom in, zoom out, Fit map, and reset for the main map. Zooming out should reflow geographic panels into adjacent columns when space allows. Fit should use the available width and height to choose a readable overview. Keep viewport scrolling usable with keyboard, touch, or a pointer. Verify the order and links at several screen widths and zoom levels.

## Show relationships

- **Co-corresponding authors.** Show the same canonical paper under every verified corresponding author and offer visually consistent paper-to-paper jumps. Use a separate filterable collaboration view grouped by unordered author pair. Give each pair a unique shared-paper count and clickable list of those papers. For a paper with three correspondents, record each of its three pairs once. Keep this view readable as the number of ties grows, using the pair list rather than a dense overlay of lines.
- **First authorship to later correspondence.** Start from an earlier paper listing the person first and a later mapped paper listing the same verified person as a corresponding author. Include co-first authors in role links only when requested and verify their contribution designation. Compare the first author's and each earlier correspondent's publication-time byline affiliation markers on the earlier paper. Require an explicitly shared affiliation or address. A shared city, an affiliation from a different paper, or a present-day position is insufficient. When several earlier corresponding authors qualify, put the arrow under the qualifying correspondent listed last in the earlier paper's byline. Use just that placement for the role relationship.
- Confirm that the later paper postdates the earlier paper, using publication dates to resolve shared years. Render role links as dashed directional arrows with a separate legend key from collaboration links. With branches collapsed, connect the author headings and keep a keyboard-accessible shortcut that can open the linked branches. Retain the earlier paper and shared-affiliation evidence for inspection. Describe the documented authorship change. Report mentorship, training, or lab lineage only when independently supported and requested.

## Add the timeline, publication summary, and recent papers

- Put a research timeline immediately below the main map. Show one entry per canonical paper, grouped by year from oldest to newest, with journal, authorship, a concise finding, and access to article details.
- Place the publication summary by PI before **Scope and layout**. List each corresponding author with their unique article count, latest mapped year, and clickable paper titles. Count one jointly corresponding paper once in the corpus and once for each verified corresponding author.
- Highlight papers first published online within one calendar month ending on the map's update date, inclusive. Use verified publication dates rather than download or file-modification dates. Show the date window and match count. If none qualify, display that result. An optional newest-in-corpus entry should retain its actual date and lack the one-month highlight.
- When a README accompanies the map, synchronize the corpus count and navigation instructions. Add a **Newest articles** section with the date range. Include each qualifying paper's title, publication date, authors, journal, abstract or labeled summary, key findings, and DOI. If no papers qualify, say so and optionally summarize the latest mapped paper under a separate heading.

## Deliver and verify

- Default to self-contained HTML with embedded data, styles, and JavaScript. Search researcher, institution, location, year, title, journal, DOI, and summary text. Keep matching results in context, with a clear empty state and reset. Render paper-derived text as text and use verified source links.
- Reconcile canonical paper totals, author identities, and displayed placements. Verify the publication window boundaries, date ordering, pair counts, geography, same-paper affiliation evidence, and the byline tie-break. Test search and reset, navigation, collapsed role links, collaboration filters, zoom reflow, and Fit map on desktop and narrow widths. Use structural tests when browser testing is unavailable and disclose the limitation.
- Keep the existing delivery destination and public entry URL during updates. When an approved rename would break a public entry URL, preserve it with a small redirect or equivalent route. Publish only when authorized and honor any preview approval step. For a deployment, verify the public URL and the updated files. Report the unique paper and author counts, year range, and any gaps that affect interpretation.
