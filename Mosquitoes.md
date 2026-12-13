## When a perfect match leaves several species plausible

**Would you report a species if its barcode matched perfectly?** In a field sample from the VecTreeID study, every aligned COX1 base matched a reference labeled *Culex quinquefasciatus*. The decisive question was whether the same stretch of DNA distinguished that species from its relatives.

## Read Figure 6A from right to left

![Original Figure 6. A Culex top hit resolves to a complex, a chicken hit to the genus Gallus, and three plant matches to the genus Passiflora.](https://raw.githubusercontent.com/JasonMohabir/VecTreeID/7386537e0d119ba99c270e22e10347452131818a/docs/study-figure-6.jpg)

*Figure 6 from [Lima-Cordón et al. (2025)](https://doi.org/10.1111/1755-0998.14088), reproduced unchanged under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). [Open the figure](https://raw.githubusercontent.com/JasonMohabir/VecTreeID/7386537e0d119ba99c270e22e10347452131818a/docs/study-figure-6.jpg).*

1. **Start in the green box.** BLAST reports 100% identity across the alignment. This measures agreement between two strings over the region compared. Other species can carry the same sequence.
2. **Follow the green arrow.** It marks one top reference. Read the neighboring tips. Several carry different names within the *Culex pipiens* complex.
3. **Follow the purple circles.** Their sizes encode relative support for attaching the query to different branches. All those circles refer to one query sequence.
4. **Read the purple bar.** It spans the references used to summarize the placement. The supported shared label is the ***Culex pipiens* complex**. Calling this individual *C. quinquefasciatus* would add precision the marker did not establish.

## Three placements from the paper

[View the three simplified phylogenies together](https://github.com/JasonMohabir/VecTreeID/wiki/Phylogenetic-placement#three-barcodes-from-the-field). Each diagram shows four reference tips alongside the name that the authors reported.

| Panel | Question | Similarity result | Placement summary |
| --- | --- | --- | --- |
| A · COX1 | Which mosquito? | *Culex quinquefasciatus*, 100% | *Culex pipiens* complex |
| B · cytb | Which vertebrate? | *Gallus gallus*, 98% | *Gallus*, genus |
| C · rbcL | Which plant? | Three *Passiflora* hits, 99% | *Passiflora*, genus |

In panel B, adding the word *gallus* would turn a genus claim into a species claim. Panel C has several competing top hits. In both cases the broader label preserves the agreement among the alternatives.

[Look up the cytb and 16S counts](https://github.com/JasonMohabir/VecTreeID/wiki/Cytb-and-16S) · [Explore the rbcL plant labels](https://github.com/JasonMohabir/VecTreeID/wiki/Plant-DNA)

## What was found in the field?

The authors studied mosquitoes from Colombia, Guyana and Venezuela. The three large categories shown below come from [§3.5 and Figure 5A](https://doi.org/10.1111/1755-0998.14088). The first combines closely related taxa. The next two are species labels.

![Selected assignments. Culex pipiens complex 1,533, Anopheles darlingi 210 and Aedes aegypti 8.](https://raw.githubusercontent.com/JasonMohabir/VecTreeID/85d053b02121a9f13d896220987e0031a9124611/docs/mosquitoes.jpg)

The [sampling map and country comparison](https://github.com/JasonMohabir/VecTreeID/wiki/Biogeography) show how often the *Anopheles darlingi* label appears in each of the three collections.

The study also reports 17 other anophelines, including *Anopheles marajoara*, *A. costai*, *A. intermedius*, *A. konderi*, *A. nuneztovari* and *A. triannulatus*. These are the names used in the article. A drawing of a representative mosquito cannot resolve the differences between these taxa.

![Representatives of Aedeomyia, Coquillettidia, Mansonia and Culex, four genera in the study’s other mosquito records.](https://raw.githubusercontent.com/JasonMohabir/VecTreeID/85d053b02121a9f13d896220987e0031a9124611/docs/genera.jpg)

*Original AI-generated illustrations for this guide. The drawings represent groups, are not to scale and should not be used as identification keys. [Count and naming notes](https://github.com/JasonMohabir/VecTreeID/wiki/Study-notes).*

## How to read two markers together

The study compared mitochondrial COX1 with nuclear ribosomal ITS2. A complex-level label at one marker and a member of that same complex at the other can be compatible. A disagreement between genera deserves closer examination of sample identity and reference labels. Different gene histories are another possible explanation. A disagreement by itself cannot identify a hybrid.

The extension reports one marker per run. Keep the two results side by side, including their ranks. For the Figure 6A case, a concise record would read *COX1 supported the Culex pipiens complex. Its best similarity match was C. quinquefasciatus at 100% identity.*

[Watch a placement](https://github.com/JasonMohabir/VecTreeID/wiki/Phylogenetic-placement) · [Why species can share barcodes](https://github.com/JasonMohabir/VecTreeID/wiki/Species-concepts) · [Explore the vertebrates](https://github.com/JasonMohabir/VecTreeID/wiki/Blood-meals)
