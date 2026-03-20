# Ardzaganq, Armenian periodicals — EAP180/2/3, 1882–1891

Scraper and structured metadata dataset for the **Ardzaganq**  Armenian periodicals collection from the **British Library Endangered Archives Programme**, as part of the **Open Data Armenia** project.

## About

This repository is part of **Open Data Armenia**, an initiative focused on collecting, structuring, and publishing open metadata about Armenian heritage collections around the world.

## Source

- **Periodical:** Ardzaganq 
- **Collection ID:** EAP180/2/3
- **Years covered:** 1882–1891
- **Institution:** British Library Endangered Archives Programme
- **Collection URL:** https://eap.bl.uk/collection/EAP180-2-3/search

## Repository contents

- scraper code for extracting metadata from the collection search pages
- cleaned exported datasets in CSV and JSONL
- repository documentation for reuse and verification

## Output files

After running the scraper, the main output files are:

- `eap180_2_3_clean.csv`
- `eap180_2_3_clean.jsonl`

## Dataset columns

The cleaned dataset keeps the most useful analytical columns:

- `collection_title`
- `item_title`
- `item_url`
- `reference`
- `year`
- `issue`
- `pages`

## Dataset notes

This dataset covers issues of **Ardzaganq** for the years **1882–1891**.

Some fields were not kept as separate columns because they are constant or not analytically useful for this dataset.

Collection-wide notes:

- language: Armenian
- script: Armenian
- material/support: paper

## How to run

```bash
pip install -r requirements.txt
python main.py
```


## Method

The scraper:

- requests the collection search pages
- extracts item links and visible metadata
- parses titles to separate `year`, `issue`, and `pages`
- saves cleaned outputs in CSV and JSONL

## Rights notice

All rights to the original materials, images, texts, and metadata belong to their respective owners and source institutions.

This repository is part of Open Data Armenia and does not claim ownership over the original content.
