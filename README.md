# CH-MindMap

An interactive literature map of clonal hematopoiesis and its links to acute myeloid leukemia. The map covers 43 journal articles and 48 corresponding authors from 2011 to 2026, including studies of **DNMT3A**, **TET2**, inflammatory signaling, clonal fitness, and leukemic progression.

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

This update adds six research articles and three reviews.

- [DNMT3A-R882 clonal hematopoiesis alters neutrophil production and function from human hematopoietic stem cells](https://doi.org/10.1016/j.stem.2026.11.009) · *Cell Stem Cell*, 2026
- [The clonal landscape of human hematopoiesis throughout life](https://doi.org/10.1016/j.devcel.2026.11.002) · *Developmental Cell*, 2026
- [Inflammageing and clonal haematopoiesis interplay and their impact on human disease](https://doi.org/10.1038/s41580-025-00936-y) · *Nature Reviews Molecular Cell Biology*, 2026
- [Novel and emerging therapeutic strategies for clonal hematopoiesis](https://doi.org/10.3324/haematol.2025.287443) · *Haematologica*, 2026
- [Clonal dynamics and somatic evolution of haematopoiesis in mouse](https://doi.org/10.1038/s41586-025-08625-8) · *Nature*, 2025
- [The longitudinal dynamics and natural history of clonal haematopoiesis](https://doi.org/10.1038/s41586-022-04785-z) · *Nature*, 2022
- [Cancer therapy shapes the fitness landscape of clonal hematopoiesis](https://doi.org/10.1038/s41588-020-00710-0) · *Nature Genetics*, 2020
- [Tissue-Biased Expansion of DNMT3A-Mutant Clones in a Mosaic Individual Is Associated with Conserved Epigenetic Erosion](https://doi.org/10.1016/j.stem.2020.06.018) · *Cell Stem Cell*, 2020
- [The evolutionary dynamics and fitness landscape of clonal hematopoiesis](https://doi.org/10.1126/science.aay9333) · *Science*, 2020

## Newest articles

Two papers were first published online from November 13 through December 13, 2026. The map highlights both.

### DNMT3A-R882 clonal hematopoiesis alters neutrophil production and function from human hematopoietic stem cells

- **Publication date** · December 8, 2026, online ahead of the February 2027 issue
- **Authors** · Giovanna Mantica, Aditi Vedi, Amos Tuval, Hector Huerga Encabo, Daniel Hayler, Aleksandra Krzywon, Emily Mitchell, William G. Dunn, Tamir Biezuner, Hugo P. Bastos, Yuran Wang, Giulia Rinaldi, Matthew Williams, Kendig Sham, Antonella Santoro, Joe Lee, Nick Williams, Anthony Y. K. C. Ng, Reiner Schulte, Adi Danin, Noa Chapal, Yoni Moskovitz, Laura Magnani, Andrea Arruda, Edoardo Fiorillo, Valeria Orrù, Michele Marongiu, Eoin McKinney, Francesco Cucca, Matthew Collin, Mark Minden, Andrew Conway Morris, Pedro M. Quiros, Milka Sarris, Peter Campbell, George S. Vassiliou, Margarete A. Fabre, Jyoti Nangalia, Dominique Bonnet, Liran Shlush, and Elisa Laurenti (corresponding author)
- **Journal** · *Cell Stem Cell*. [Article DOI](https://doi.org/10.1016/j.stem.2026.11.009)
- **Abstract summary** · The study compared DNMT3A-R882 mutant and wild-type stem cells from the same individuals to determine how the mutation affects production and function of mature immune cells. It combined single-cell profiling and functional assays with validation in humanized mice.
- **Key findings** · DNMT3A-R882 shifted output toward neutrophils and away from monocytes. Mature mutant neutrophils showed inflammatory transcriptional changes and increased phagocytosis. Carriers also had higher circulating neutrophil counts.

### The clonal landscape of human hematopoiesis throughout life

- **Publication date** · November 28, 2026 online, December 9, 2026 issue
- **Authors** · Laila Barakat Norford and Vijay G. Sankaran (corresponding author)
- **Journal** · *Developmental Cell*. [Article DOI](https://doi.org/10.1016/j.devcel.2026.11.002)
- **Abstract summary** · The review follows how blood stem cell clones compete across the lifespan, considering both inherited and acquired features of the cells and age-related changes in their environment.
- **Key findings** · The authors connect mutation-specific fitness with aging of the marrow environment and changing stem cell population dynamics. They describe limits of current datasets for estimating individual risk of progression.

## Scope and sources

The map uses publication-time affiliations and journal issue years where available. A paper with joint correspondence appears under each named corresponding author and counts once toward the article total. Advance publications are grouped under their online publication year until the assigned issue is published. The one-month highlights always use the first online publication date. A related 2014 meeting abstract is linked from the DOT1L article. Duplicate copies and background research reports are excluded from the journal article count.

Article cards paraphrase findings and link to the original papers through their DOIs. The site consists of one self-contained HTML file with embedded data, styles, and JavaScript.

## Reuse the Biology Mindmap Construction skill

The [v0.2.0 skill](skills/biology-mindmap-construction/SKILL.md) is included for readers who want to build a literature map from their own papers.

> Use $skill-installer to install https://github.com/LinlinZ23/CH-MindMap/tree/main/skills/biology-mindmap-construction.

After installing, give Codex a folder of PDFs, article links, or a bibliography and invoke `$biology-mindmap-construction`. For updates, include your existing map and README.
