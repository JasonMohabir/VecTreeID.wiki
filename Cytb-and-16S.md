## What the two markers reveal about blood meals

In [Table S1](https://pmc-oa-opendata.s3.amazonaws.com/PMC12225702.1/MEN-25-e14088-s001.xlsx), specimen `385-1` is an *Anopheles darlingi* mosquito from Venezuela. Its two blood-meal columns both say *Homo sapiens*. That is **one mosquito with two lines of evidence** for a human blood meal.

The markers read different parts of vertebrate mitochondrial DNA. **cytb** encodes cytochrome b, a protein. **16S** encodes a ribosomal RNA. Both frequently picked up human DNA in the field study. The clearest difference appeared among the other hosts. Chicken signals stood out with cytb, while 16S revealed dogs and a wider range of mammals.

## What each marker detected

![Blood-meal detections by mosquito group, host and marker. The counts from section 3.5 are detailed below.](https://raw.githubusercontent.com/JasonMohabir/VecTreeID/7386537e0d119ba99c270e22e10347452131818a/docs/host-markers.jpg)

[Section 3.5 of Lima-Cordón et al. (2025)](https://doi.org/10.1111/1755-0998.14088) reports the following detections. Where the authors name a host without giving a count, the lists below preserve that distinction.

### *Culex pipiens* complex

- **cytb** detected humans (138) and chickens (*Gallus*, 3).
- **16S** detected humans (100), dogs (*Canis*, 5), cattle (*Bos*), rats (*Rattus*), cats (*Felis*) and pigs (*Sus*).

### *Anopheles darlingi*

- **cytb** detected humans (49).
- **16S** detected humans (54), dogs (9), pigs (3), cattle (2), cats, deer (Cervidae) and a sheath-tailed bat (Emballonuridae).

## Why the counts differ in Figure 5C

The bars in [Figure 5C](https://raw.githubusercontent.com/JasonMohabir/VecTreeID/7386537e0d119ba99c270e22e10347452131818a/docs/study-figure-5.jpg) cover **all reported hosts** for each mosquito group. For example, the *Anopheles* bars cover the whole genus. The 49 and 54 above count only human detections in *An. darlingi*.

| Mosquito group | cytb bar label | 16S bar label |
| --- | ---: | ---: |
| *Culex pipiens* complex | 142 | 109 |
| *Anopheles* species | 56 | 81 |
| Other mosquito taxa | 41 | 60 |

The two named cytb counts for the *Culex pipiens* complex in §3.5 sum to 141, while the plotted label is 142. The article does not explain the difference. We keep the figure and text separate.

One mosquito can also contribute several host names. In Table S1, the cytb entry for `mosquito-474` from Guyana lists both *Gallus gallus* and *Homo sapiens*. Adding host counts or marker totals would double-count some specimens. The [study reports](https://github.com/JasonMohabir/VecTreeID/wiki/Study-notes) a blood-meal signal in **337 of 897 mosquitoes (37.6%)**.

## How specific is the chicken identification?

![A cytb sequence matched Gallus gallus at 98% identity. The selected reference branches also include Gallus sonneratii. The reported identification was Gallus.](https://raw.githubusercontent.com/JasonMohabir/VecTreeID/4657900867990aac4b68e42d9ac2e9464aa66607/docs/gallus-tree.png)

*Selected branches redrawn from [Lima-Cordón et al. (2025), Figure 6B](https://doi.org/10.1111/1755-0998.14088) under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The diamond marks the closest sequence match. Placement weights are omitted. The illustration is AI-generated.*

[Figure 6B](https://raw.githubusercontent.com/JasonMohabir/VecTreeID/7386537e0d119ba99c270e22e10347452131818a/docs/study-figure-6.jpg) illustrates a cytb sequence whose closest match was *Gallus gallus* at **98% sequence identity**. Its [placement on the tree](https://github.com/JasonMohabir/VecTreeID/wiki/Phylogenetic-placement) supported the genus *Gallus*. The percentage describes how closely the sequences match. It gives no probability that the host was a particular species.

[Animals behind the blood-meal names](https://github.com/JasonMohabir/VecTreeID/wiki/Blood-meals) · [Plant DNA and rbcL](https://github.com/JasonMohabir/VecTreeID/wiki/Plant-DNA) · [All field results](https://github.com/JasonMohabir/VecTreeID/wiki/Field-results)
