---
title: "Datasets"
description: "Handwriting recognition and writer retrieval datasets from AIBEX and the former FKI collection at the University of Bern."
previews:
  bullinger:
    - src: theses/peer-wa1.png
      alt: Handwritten line from the Bullinger correspondence
      width: 768
      height: 172
    - src: theses/peer-wa2.png
      alt: Handwritten line by a different writer in the Bullinger correspondence
      width: 768
      height: 60
    - src: datasets/bullinger-6_00_r1l43.webp
      alt: German handwriting from Bullinger letter 6
      width: 820
      height: 65
    - src: datasets/bullinger-9_01_r1l10.webp
      alt: German handwriting from Bullinger letter 9
      width: 820
      height: 63
    - src: datasets/bullinger-6_00_r1l12.webp
      alt: Latin handwriting from Bullinger letter 6
      width: 820
      height: 52
  iam-histdb:
    - src: datasets/iam-histdb.webp
      alt: Latin text with a red initial from the Saint Gall collection
      width: 720
      height: 137
---

# Datasets

{{< dataset "bullinger" >}}
## BullingerDB

Marco Peer, Anna Scius-Bertrand, Patricia Scheurer, and Andreas Fischer · 2026

A benchmark for handwritten text recognition and writer retrieval based on Heinrich Bullinger’s correspondence. It includes manuscript pages, transcribed lines, and writer and date metadata.

- [Download BullingerDB on Zenodo](https://zenodo.org/records/19728926)
- [Read the paper](https://arxiv.org/abs/2605.30235)
{{< /dataset >}}

## FKI dataset

The IAM Historical Document Database was previously hosted by the FKI, the Research Group on Computer Vision and Artificial Intelligence at [INF](https://www.inf.unibe.ch/), [University of Bern](https://www.unibe.ch/) (© FKI).

{{< dataset "iam-histdb" >}}
### IAM Historical Document Database (IAM-HistDB)

Andreas Fischer, Volkmar Frinken, Andreas Keller, Alicia Fornes, and Horst Bunke · 2010

Handwritten historical manuscripts and reference transcriptions from the Saint Gall, Parzival, and Washington collections.

**Coming soon on Zenodo.**

- [IAM-HistDB information from FKI](https://fki.tic.heia-fr.ch/databases/iam-historical-document-database)
{{< /dataset >}}
