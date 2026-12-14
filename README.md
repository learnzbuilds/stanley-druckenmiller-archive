# Stanley Druckenmiller Archive (1981–2025)

A structured Markdown index of Stanley Druckenmiller's public record: the rare speeches, long interviews and podcasts, the Duquesne and Soros years, and the stories behind 30 years without a losing year, from the 1992 pound trade to the 1999–2000 tech mistake he still tells on himself.

## Browse the archive

- [Catalog](CATALOG.md) for every indexed talk, letter, interview and book.
- [Stories and personal accounts](09-stories-and-personal-accounts/README.md): 25 episodes with verification status and sources.

## Archive statistics

- **Indexed documents:** 13 Markdown files with YAML frontmatter
- **Stories:** 25 sourced episodes
- **Time span:** 1981–2025
- **Machine-readable index:** [`CATALOG.json`](CATALOG.json) and [`CATALOG.md`](CATALOG.md)

## Directory structure

| Directory | Description | Files |
| --- | --- | ---: |
| [`01-speeches/`](01-speeches/) | Speeches and Lectures | 2 |
| [`02-interviews-and-podcasts/`](02-interviews-and-podcasts/) | Interviews and Podcasts | 6 |
| [`03-record/`](03-record/) | The Record: Duquesne, Dreyfus and Soros | 5 |
| [`09-stories-and-personal-accounts/`](09-stories-and-personal-accounts/) | Stories and Personal Accounts | 25 stories |

## Metadata schema (YAML frontmatter)

```yaml
---
title: "Document Title"
author: "Stanley F. Druckenmiller"
date: "YYYY-MM-DD"
year: YYYY
category: "speech | interview | letter | meeting | essay | testimony | book | profile"
source: "Publisher or archive"
source_url: "https://..."
full_text_in_repo: false
verification: "..."
---
```

## Coverage and copyright

Druckenmiller never wrote a book or public letters, so the record is talks and interviews. Transcripts are third-party (Latticework, A Letter a Day, GitHub gists, substacks) and labeled as such. Summaries are paraphrased; links located December 13, 2026.

## Quick usage

```bash
rg -i "inversion" .
```

```python
import json
c = json.load(open("CATALOG.json"))
print(c["total_documents"], c["total_stories"])
```

## Credits

Transcripts by A Letter a Day, @bluechoochoo's Lost Tree gist, Arya Deniz, Long River and others as linked.
