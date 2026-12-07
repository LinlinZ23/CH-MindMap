# CH-MindMap

An interactive literature map of clonal hematopoiesis and its links to acute myeloid leukemia. The map covers 34 journal articles and 37 corresponding authors from 2011 to 2026, including studies of **DNMT3A**, **TET2**, inflammatory signaling, clonal fitness, and leukemic progression.

## Browse the map

Open [CH-MindMap](https://linlinz23.github.io/CH-MindMap/CH-MindMap.html), or open [`CH-MindMap.html`](CH-MindMap.html) locally in a web browser.

- Expand a corresponding author's branch to browse papers from oldest to newest. Zoom out to see more columns, ordered west to east from the U.S. to Japan. The mapped U.S. regions begin with the South, then the Midwest and Northeast. Within each column, authors are ordered by longitude, then north to south when longitudes tie. **Fit map** adapts the layout to the screen.
- Search by author, institution, location, year, title, journal, DOI, gene, or a term from the study summary. Try `Trowbridge 2022`, `TET2 IL-1`, or `metformin`.
- Follow a teal **Co-corresponding** link to the same article under a collaborator's branch. The **Collaborations** view lists each author pair, its shared papers, and a filter by author.
- Dashed amber arrows connect earlier first authorship to later correspondence when the earlier paper lists a shared affiliation. If several corresponding authors qualify, the arrow starts under the one listed last in the byline. In **Collapse all**, the arrows run between author headings, and the role shortcut above the map still opens the linked articles.
- Use the **Research timeline** to browse findings by year. Each author branch and the **Publication summary by PI** table show the number of corresponding-author papers in the map and the latest mapped year.
- Open **Article content** to see the study design, findings, author affiliations, and publisher link.
- Open the **Article index** to browse one list of publisher links.

## Newly indexed papers

This update adds six research articles and two peer-reviewed reviews.

- [Clonal hematopoiesis and its progression to myeloid neoplasms: insights into risk, biology, and therapeutic strategies](https://doi.org/10.3324/haematol.2025.287488) · *Haematologica*, 2026
- [Stromal cell senescence augments haematopoietic cell fitness in clonal haematopoiesis](https://doi.org/10.1038/s41556-026-02025-4) · *Nature Cell Biology*, 2026
- [Single-cell multi-omics of human clonal hematopoiesis reveals that DNMT3A R882 mutations perturb early progenitor states through selective hypomethylation](https://doi.org/10.1038/s41588-022-01179-9) · *Nature Genetics*, 2022
- [Systematic Profiling of DNMT3A Variants Reveals Protein Instability Mediated by the DCAF8 E3 Ubiquitin Ligase Adaptor](https://doi.org/10.1158/2159-8290.CD-21-0560) · *Cancer Discovery*, 2022
- [Alterations to DNMT3A in Hematologic Malignancies](https://doi.org/10.1158/0008-5472.CAN-20-3033) · *Cancer Research*, 2021
- [Hotspot DNMT3A mutations in clonal hematopoiesis and acute myeloid leukemia sensitize cells to azacytidine via viral mimicry response](https://doi.org/10.1038/s43018-021-00213-9) · *Nature Cancer*, 2021
- [The R882H DNMT3A hot spot mutation stabilizes the formation of large DNMT3A oligomers with low DNA methyltransferase activity](https://doi.org/10.1074/jbc.RA119.010126) · *Journal of Biological Chemistry*, 2019
- [Haploinsufficiency for DNA methyltransferase 3A predisposes hematopoietic cells to myeloid malignancies](https://doi.org/10.1172/JCI93041) · *Journal of Clinical Investigation*, 2017

## Newest articles

No papers in the collection were published online from November 6 through December 6, 2026. The most recently published paper in the map is summarized below.

### Neutrophil-derived S100A8/A9 is associated with inflammation that supports Dnmt3a-mutant hematopoiesis

- **Publication date** · October 8, 2026, online ahead of print
- **Authors** · Jayna J. Mistry, Natalie R. Fournier, Griffin J. Nye, Rongbao Zhao, Amit Verma, and Jennifer J. Trowbridge (corresponding author)
- **Journal** · *Haematologica*. [Article DOI](https://doi.org/10.3324/haematol.2026.301476)
- **Abstract summary** · The advance publication has no standalone abstract. Using a mouse transplantation model and bone marrow cell assays, the authors examined how neutrophil-derived S100A8/A9 contributes to inflammatory signals that may favor Dnmt3a-mutant hematopoiesis.
- **Key findings** · Bone marrow from mice with mutant hematopoiesis showed elevated neutrophil-associated S100A8/A9. In mutant cultures, inhibiting S100A8/A9 signaling reduced TNFα and IL-6 production. The results support a role for neutrophils in shaping the inflammatory environment of the mutant clone.

## Scope and sources

The map uses publication-time affiliations and journal issue years where available. A paper with joint correspondence appears under each named corresponding author and counts once toward the article total. The corpus includes the peer-reviewed 2026 advance publication by Mistry and colleagues. A related 2014 meeting abstract is linked from the DOT1L article. Duplicate copies and background research reports are excluded from the journal article count.

Article cards paraphrase findings and link to the original papers through their DOIs. The site consists of one self-contained HTML file with embedded data, styles, and JavaScript.

## Reuse the Biology Mindmap Construction skill

The [v0.2.0 skill](skills/biology-mindmap-construction/SKILL.md) is included for readers who want to build a literature map from their own papers.

> Use $skill-installer to install https://github.com/LinlinZ23/CH-MindMap/tree/main/skills/biology-mindmap-construction.

After installing, give Codex a folder of PDFs, article links, or a bibliography and invoke `$biology-mindmap-construction`. For updates, include your existing map and README.
