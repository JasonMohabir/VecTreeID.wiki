<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/JasonMohabir/VecTreeID/03a0db5ced6c4dc8f23cdffc6413d02cfb042ae5/docs/brand/vectreeid-dark.png">
  <img alt="VecTreeID" src="https://raw.githubusercontent.com/JasonMohabir/VecTreeID/03a0db5ced6c4dc8f23cdffc6413d02cfb042ae5/docs/brand/vectreeid.png" width="317">
</picture>

## A field guide to DNA barcodes

[Download v0.2.2 (.zip)](https://github.com/JasonMohabir/VecTreeID/releases/download/v0.2.2/VecTreeID-0.2.2.zip) · [Quick start](https://github.com/JasonMohabir/VecTreeID/wiki/Getting-started) · [Read a report](https://github.com/JasonMohabir/VecTreeID/wiki/Reading-results) · [Field results](https://github.com/JasonMohabir/VecTreeID/wiki/Field-results) · [Sampling map](https://github.com/JasonMohabir/VecTreeID/wiki/Biogeography)

**Can two species both match a sample perfectly?** A DNA **barcode** is a stretch of DNA used to identify an organism. In the animation, compare the sample with species A and B. Count only the eight green positions the sample covers.

![In an invented alignment, species A and B differ on either side of the sequenced fragment. Both match all eight sample bases.](https://raw.githubusercontent.com/JasonMohabir/VecTreeID/03a0db5ced6c4dc8f23cdffc6413d02cfb042ae5/docs/fragment.gif)

[Still image](https://raw.githubusercontent.com/JasonMohabir/VecTreeID/03a0db5ced6c4dc8f23cdffc6413d02cfb042ae5/docs/fragment.png) · *The sequences in this example are invented.*

**Both references match 8 of 8 positions.** The two red positions lie outside the sequenced region. A perfect match answers “Do the letters agree?” To identify a species, we also need to ask “Which other species could fit?”

In [the field study](https://github.com/JasonMohabir/VecTreeID/wiki/Mosquitoes#read-figure-6a-from-right-to-left), a mosquito matched a *Culex quinquefasciatus* reference perfectly. Its DNA still fit several branches of the tree. The authors could identify a group of close relatives, **the *Culex pipiens* complex**. The study leaves open whether more bases would have identified that mosquito to species.

[Why amplicon length matters](https://github.com/JasonMohabir/VecTreeID/wiki/Mosquitoes#what-a-short-fragment-can-miss) · [Compare the three field phylogenies](https://github.com/JasonMohabir/VecTreeID/wiki/Phylogenetic-placement#three-barcodes-from-the-field)

## Read length, information and equity

1. [Which bases can we see?](https://github.com/JasonMohabir/VecTreeID/wiki/Amplicon-information) Compare paired reads of 150 and 250 bases. In the [offline explorer](https://github.com/JasonMohabir/VecTreeID/wiki/Amplicon-information#try-the-comparison), move one difference from the middle of a fragment to its end.
2. [Which names can we tell apart?](https://github.com/JasonMohabir/VecTreeID/wiki/Information-limits) Find the best possible accuracy when four names give just two distinct observations. The proofs are optional.
3. [Who gets a usable result?](https://github.com/JasonMohabir/VecTreeID/wiki/Genomic-equity) Compare two programs that return the same number of results. See why scientists in one district might receive none.

## Use the software

VecTreeID places **COX1** sequences on a reference tree or compares **ITS2** sequences with labeled references. Each run uses one of these two markers.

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

The survey in Guyana, Colombia and Venezuela also used three other markers to look for animal and plant DNA. The pages below explain the published findings. The software demo uses fictional counts.

| Question | Guide |
| --- | --- |
| What did the authors find? | [Field results in one figure](https://github.com/JasonMohabir/VecTreeID/wiki/Field-results) |
| Where did the samples come from? | [Sampling map and mosquito tree](https://github.com/JasonMohabir/VecTreeID/wiki/Biogeography) |
| Which animals appeared in blood meals? | [Illustrated vertebrate guide](https://github.com/JasonMohabir/VecTreeID/wiki/Blood-meals) |
| Why do chicken and dog detections differ? | [Blood meals by marker](https://github.com/JasonMohabir/VecTreeID/wiki/Cytb-and-16S) |
| What can the plant marker tell us? | [Plant DNA and rbcL](https://github.com/JasonMohabir/VecTreeID/wiki/Plant-DNA) |

[Study notes and citation](https://github.com/JasonMohabir/VecTreeID/wiki/Study-notes) explain the counts and distinguish the published study from the software release.
