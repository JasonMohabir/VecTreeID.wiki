<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/JasonMohabir/VecTreeID/01f9effead3144e05159884d24ef1821b52c2d01/docs/brand/vectreeid-dark.png">
  <img alt="VecTreeID" src="https://raw.githubusercontent.com/JasonMohabir/VecTreeID/01f9effead3144e05159884d24ef1821b52c2d01/docs/brand/vectreeid.png" width="317">
</picture>

## A field guide to DNA barcodes

[Download v0.2.2 (.zip)](https://github.com/JasonMohabir/VecTreeID/releases/download/v0.2.2/VecTreeID-0.2.2.zip) · [Quick start](https://github.com/JasonMohabir/VecTreeID/wiki/Getting-started) · [Read a report](https://github.com/JasonMohabir/VecTreeID/wiki/Reading-results) · [Field results](https://github.com/JasonMohabir/VecTreeID/wiki/Field-results) · [Sampling map](https://github.com/JasonMohabir/VecTreeID/wiki/Biogeography)

**What does a perfect match tell us?** It tells us that every aligned base agrees. To name a species, we also need to know whether that stretch of DNA separates it from its closest relatives.

![In an invented alignment, species A and B differ on either side of the sequenced fragment. Both match all eight sample bases.](https://raw.githubusercontent.com/JasonMohabir/VecTreeID/01f9effead3144e05159884d24ef1821b52c2d01/docs/fragment.gif)

[Still image](https://raw.githubusercontent.com/JasonMohabir/VecTreeID/01f9effead3144e05159884d24ef1821b52c2d01/docs/fragment.png) · *The sequences and fragment length are invented for illustration.*

In [Figure 6A of the study](https://github.com/JasonMohabir/VecTreeID/wiki/Mosquitoes#read-figure-6a-from-right-to-left), the closest COX1 match was *Culex quinquefasciatus* at 100% identity. Several placements remained plausible. The researchers could identify **the *Culex pipiens* complex** while the species remained uncertain.

[Why amplicon length matters](https://github.com/JasonMohabir/VecTreeID/wiki/Mosquitoes#what-a-short-fragment-can-miss) · [Compare the three field phylogenies](https://github.com/JasonMohabir/VecTreeID/wiki/Phylogenetic-placement#three-barcodes-from-the-field)

## Read length, information and equity

- [What do 100 more bases per read tell us?](https://github.com/JasonMohabir/VecTreeID/wiki/Amplicon-information) Compare iSeq 100 and MiSeq examples, then change the positions of informative sites in the offline explorer.
- [How much can any classifier learn?](https://github.com/JasonMohabir/VecTreeID/wiki/Information-limits) Find the best possible accuracy when several labels share a sequence.
- [Who gets a usable result?](https://github.com/JasonMohabir/VecTreeID/wiki/Genomic-equity) Compare sequencing options and examine how locally led surveillance can work in Guyana, Colombia and Venezuela.

## Use the software

The extension supports COX1 placement and ITS2 similarity searches, one marker per run. The demo uses fictional counts. The field study below covers additional markers.

1. [Install VecTreeID](https://github.com/JasonMohabir/VecTreeID/wiki/Getting-started) and run the eight-sample demo.
2. [Try the examples](https://github.com/JasonMohabir/VecTreeID/wiki/Examples) to explore missing labels and multiple sequences in one sample.
3. [Read a result](https://github.com/JasonMohabir/VecTreeID/wiki/Reading-results) and trace a label back to its evidence.

[Technical reference](https://github.com/JasonMohabir/VecTreeID/wiki/Technical-reference) · [Troubleshooting](https://github.com/JasonMohabir/VecTreeID/wiki/Technical-reference#troubleshooting) · [Changes from upstream](https://github.com/JasonMohabir/VecTreeID/wiki/Technical-reference#what-changed)

## Understand the biology

| Question | Guide |
| --- | --- |
| Why could a perfect match identify only a complex? | [Mosquito identification](https://github.com/JasonMohabir/VecTreeID/wiki/Mosquitoes) |
| How does a sequence fit a tree? | [Phylogenetic placement](https://github.com/JasonMohabir/VecTreeID/wiki/Phylogenetic-placement) |
| Why might two species share the same barcode? | [Species concepts and gene histories](https://github.com/JasonMohabir/VecTreeID/wiki/Species-concepts) |

## Explore the field study

| Question | Guide |
| --- | --- |
| What did the authors find? | [Field results in one figure](https://github.com/JasonMohabir/VecTreeID/wiki/Field-results) |
| Where did the samples come from? | [Sampling map and mosquito tree](https://github.com/JasonMohabir/VecTreeID/wiki/Biogeography) |
| Which animals appeared in blood meals? | [Illustrated vertebrate guide](https://github.com/JasonMohabir/VecTreeID/wiki/Blood-meals) |
| Why do chicken and dog detections differ? | [Blood meals by marker](https://github.com/JasonMohabir/VecTreeID/wiki/Cytb-and-16S) |
| What can the plant marker tell us? | [Plant DNA and rbcL](https://github.com/JasonMohabir/VecTreeID/wiki/Plant-DNA) |

[Study notes and citation](https://github.com/JasonMohabir/VecTreeID/wiki/Study-notes) explain the counts and distinguish the published study from the software release.
