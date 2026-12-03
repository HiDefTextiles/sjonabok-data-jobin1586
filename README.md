# New kuenstlichs Modelbuch von allerhand artlichen und gerechten Moedeln auff der Laden zuwircken oder mit der Zopffnot Creutz und Judenstich und anderer gewonlicher weisz zumachen (1586)

The [draft TXT gallery](https://hideftextiles.github.io/sjonabok-data-jobin1586/) contains 145 draft grids from 45 pages. The first-pass report covers all 105 scan pages. Candidate grid fit and motif boundaries still need review.

The BnF dates this copy to 1586. The Internet Archive date field says 1596. Jobin is credited as printer or publisher. Compare with Jobin 1600.

[Scan and copy IDs](books/scans.csv) identify each physical copy and its scan. [Chart source links](books/chart_sources.csv) attach readings to the source page. Future scans of this edition can be added to the same tables using a different scan ID.

We read the [Internet Archive scan](https://archive.org/details/jobin-1586-new-kuenstlichs-bpt-6k-1510853j) through its page download endpoint, generally requesting scale 2. The [coverage ledger](metadata/coverage.json) records actual resolutions, exclusions and reader results. The [Sjónabók woodcut reader](https://github.com/HiDefTextiles/Sjonabok/tree/b4368ee4e7b0c33dd8102c4bd26c2a6f9b82f720/books/woodcut.py) produced counted-grid candidates. Where used, the line-drawing reader sampled outlines onto a 120-cell-wide grid, which is an approximation. The chart ledger identifies the layout per grid.

Public-domain designs. Source scans linked only. [Holding institution record](https://gallica.bnf.fr/ark:/12148/bpt6k1510853j).

## CEPR reconstruction matches

The [plate index](books/cepr-plate-index.csv) lists every plate in *Design Elements of Renaissance Embroidery*, vol. 1 with a `[J]` label and links visually verified matches in the 1586 and 1600 editions to their source scans. The creator label can occur several times on one plate. Each match describes the region checked. The CEPR bibliography cites Jobin witnesses from other years as well, so these correspondences establish shared designs across editions. The specific copy CEPR used for each design is unverified.

The [shape shortlist](books/cepr-shape-candidates.csv) ranks local windows by correlation after blurring and reducing the grids to about half resolution. The search samples 28 × 36 windows near Jobin labels and allows rotation, reflection, polarity changes, and scale factors of 0.8, 1, and 1.25. It searches both editions and keeps the twelve highest-scoring charts per CEPR plate before splitting the results by edition. Gallery scores describe the verified aligned excerpt. Green is 90% or above, yellow is 80–89.9%, and red is below 80%. These are similarity bands. Historical match status comes from visual review. The [retrieval check](books/cepr-shape-check.csv) uses the four previously verified excerpts in this edition.

The [wider shape search](books/cepr-shape-wide-candidates.csv) checked all 18 plates left open after the initial pass. It sampled 18 × 40, 32 × 34, and 24 × 48 cell windows around the Jobin marks. It retained up to 12 candidates per plate across both editions with scores above 77%. The plate index includes reviewed excerpt matches. When a historical grid matches more than one CEPR excerpt, its gallery card shows the highest-scoring reviewed excerpt from this pass.

The [follow-up shortlist](books/cepr-shape-followup.csv) records a focused search of the seven plates left open after the wider pass. It compares narrow and medium windows with the 1586 and 1600 grids and checks draft reads from the [1589 Clark witness](https://archive.org/details/MAB.31962000791859Images). Plate 79 has one verified floral-ribbon excerpt in both dataset editions. The six other plates remain open.

## Licence

The grids, previews and metadata in this repository are released under the
[Creative Commons Attribution 4.0 International licence (CC BY 4.0)](LICENSE).
Credit: *Helga Ingimundardóttir, Háskóli Íslands (HiDef Textiles)*, and name the
source shown above.

The source manuscript or book is in the public domain. Photographs and scans of it
are not covered by this licence: they keep the terms of the institution that holds
them, as stated above.
