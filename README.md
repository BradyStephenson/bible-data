# BibleData

**Structured data from the Holy Bible** — turning millennia of Scripture into clean, queryable, machine-readable datasets.

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.19539955.svg)](https://doi.org/10.5281/zenodo.19539955)

© 2021–2026 Brady Stephenson  
These datasets are also available on [data.world](https://data.world/bradys).

**How to cite this work:**

Brady Stephenson. (2026). *BibleData: Structured Datasets from the Holy Bible* (Version 2.0.0) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.19539955

---

## Why BibleData?

For thousands of years the Bible has been the most translated, most widely published, and most examined text in human history.  
Yet the information inside it has largely remained unstructured — difficult to parse, analyze, or enrich with modern tools.

BibleData addresses this need by providing carefully structured datasets drawn from Scripture.

Whether you wish to trace every descendant of Aaron, count the generations between Adam and King David, calculate the years between the Flood and Solomon’s Temple, or identify every event associated with a specific location, these datasets make such inquiries straightforward.

## Table of Contents
- [Datasets](#datasets)
- [How to Use the Data](#how-to-use-the-data)
- [Contributing](#contributing)
- [License](#license)

## Datasets

### ✅ Completed
- **The Alamo Polyglot** — A single parallel view of Scripture texts including:  
  World English Bible (WEB), King James Version (KJV), Leningrad Codex (BHS), Jewish Publication Society (JPS 1917), Codex Alexandrinus, Brenton's English Translation of Alexandrinus (BET), Samaritan Pentateuch (SP), Samaritan Pentateuch in English (SPE), Targum Onkelos, and Targum Onkelos in English (TOE).
- BibleData-Commandments — The traditionally enumerated 613 commandments given in Scripture
- BibleData-Person — Every named individual in the Bible
- BibleData-PersonLabel — Names and titles with Hebrew or Greek originals, related Strong’s numbers, and meanings
- BibleData-PersonRelationship — Family and other relationships (father, mother, son, daughter, killer, concubine, and more)
- BibleData-PersonVerse — Every person mentioned in every verse of the Bible
- BibleData-PersonVerseApostolic — Person-verse data for the New Testament (Apostolic Writings)
- BibleData-PersonVerseTanakh — Person-verse data for the Old Testament (Tanakh)
- BibleData-Reference — Every book, chapter, and verse reference
- HebrewStrongs — Strong’s Hebrew Concordance as structured data
- Hitchcock’s Bible Names Dictionary
- Naves Topical Dictionary
- Ussher’s Annals of the World

### 🚧 In Progress
- BibleData-Book — Books of the Bible, including number of chapters and verses, traditional authorship, location, and date
- BibleData-Epoch — Time periods such as lifetimes of individuals and reigns of kings
- BibleData-Event — Discrete events recorded in Scripture
- BibleData-Place — Every location mentioned in the Bible
- BibleData-PlaceLabel — Place names and titles with Hebrew or Greek originals, related Strong’s numbers, and meanings
- BibleData-PlaceVerse — Every place mentioned in every verse of the Bible

### 📅 Planned
- BibleData-Thing — Significant objects and items mentioned in Scripture (Solomon’s Temple, the Ark of the Covenant, and others)

## How to Use the Data

All files are provided as CSV format for broad compatibility.

```python
import pandas as pd

# Example: Load relationship data
# Each row reads: person_id_1 is the relationship_type of person_id_2
df = pd.read_csv('BibleData-PersonRelationship.csv')

# Quick example query: people recorded as a son, daughter, or descendant of Aaron
descendants_of_aaron = df[
    (df['person_id_2'] == 'Aaron_1')
    & df['relationship_type'].isin(['son', 'daughter', 'descendant'])
]
print(descendants_of_aaron['person_id_1'].nunique())
```

The datasets can be loaded into spreadsheets, relational databases, graph databases, or any analysis environment of your choosing.  

### About the Commandments

The enumeration and order in BibleData-Commandments follow Rambam's Mishneh Torah, with slight variations for a Messianic Gentile perspective. Each `commandment_concept` is a short title that generally summarizes the plain reading of the cited verse, so its scope may be broader or narrower than the traditional ruling. For example, 168 speaks of offering a castrated animal, while the traditional ruling forbids castration itself. The `sefer_hachinuch_number` column is a cross-reference to the section of Sefer HaChinukh that gives the traditional treatment.

### About the People

The `surname` column was removed from BibleData-Person in December 2026. Full names and other names are in BibleData-PersonLabel. If you read the file by column position, columns after `person_name` have moved left by one.

### About the Person-Verse Data

In BibleData-PersonVerse, BibleData-PersonVerseTanakh, and BibleData-PersonVerseApostolic, each name or title is listed once per verse, and `person_label_count` shows how many times it appears in that verse. In December 2026, ten rows that repeated a name already listed for the same verse were removed, and any counts and notes they held were combined into the rows that remain. All other rows kept their original `person_verse_sequence` numbers, so these ten numbers are intentionally missing: 8266, 12435, 16334, 18347, 19997, 20062, 24845, 29078, 34167, 41496.

### About the Event Years

In BibleData-Event, `bce_year` holds BCE years through `event_year_ah` 3961 (1 BCE). From 3962 (1 CE) onward, it holds CE years.

## Contributing

Contributions of any kind are warmly welcomed — whether corrections, new entries, removal of duplicates, additional fields, or improved documentation.

> **How to contribute:**
> 1. Fork the repository or open an issue describing your suggestion
> 2. Make your changes
> 3. Add your name to the contributors list below (with the file(s) and date)

**Contributors** (with sincere thanks):

- Brady Stephenson — BibleData-Reference.csv, BibleData-Commandments.csv, HebrewStrongs.csv, BibleData-Book.csv, BibleData-Person.csv, BibleData-PersonLabel.csv, BibleData-PersonRelationship.csv, BibleData-PersonVerse.csv, BibleData-Place.csv, BibleData-PlaceLabel.csv, BibleData-PlaceVerse.csv, BibleData-Event.csv, BibleData-Epoch.csv, NavesTopicalDictionary.csv, HitchcocksBibleNamesDictionary.csv, The Alamo Polyglot.csv, BibleData-PersonVerseApostolic.csv, BibleData-PersonVerseTanakh.csv, Ussher-AnnalsOfTheWorld.csv (various dates 2021–2025)
- Dan Raby — BibleData-PersonalLabel.csv
- Fernando Falci — BibleData-PersonRelationship.csv

## License

BibleData is licensed under a [Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/), except for the third-party text described below. The license covers the original work in these datasets: their selection, structure, identifiers, relationships, calculations, titles, and notes.

You are free to share, adapt, and use that work (including for commercial purposes) as long as appropriate credit is given.

### Third-party text

**New American Standard Bible.** The English Scripture quotations in BibleData-Commandments (`scripture_english`), and those in the descriptions and notes of BibleData-Event, BibleData-Epoch, and other BibleData files, are from the NASB 1995. They are **not** covered by the CC BY 4.0 license. To reuse them, follow [The Lockman Foundation's terms](https://www.lockman.org/permission-to-quote-copyright-trademark-information/), or leave the quotations out and use the reference IDs with a translation of your choice.

Scripture quotations taken from the (NASB®) New American Standard Bible®, Copyright © 1960, 1971, 1977, 1995 by The Lockman Foundation. Used by permission. All rights reserved. [www.Lockman.org](https://www.lockman.org)

**Ussher’s Annals of the World.** The text was edited and structured from a [modern-English PDF](https://archive.org/details/AnnalsOfTheWorld) that states it is in the public domain. Its modern editor is not named, and that statement has not been independently confirmed. The CC BY 4.0 license covers only the structure and corrections added here.

**Place identifiers.** The OpenBible.info IDs and links in BibleData-Place and BibleData-PlaceLabel are from [OpenBible.info](https://www.openbible.info/geo/), licensed under CC BY 4.0.

**Older works.** The Alamo Polyglot, Strong’s, Nave’s, and Hitchcock’s reproduce existing works. No rights are claimed in those texts.

---

Prepared with care for students, scholars, researchers, and all who approach the Scriptures with curiosity and respect.  

Questions or suggestions are always welcome. Please open an issue or reach out via [data.world](https://data.world/bradys).

Last updated: 28 December 2026
