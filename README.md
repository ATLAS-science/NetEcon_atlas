# NetEcon (W-PIN) Authors Atlas

**Open the atlas: https://atlas-science.github.io/NetEcon_atlas/**

A map of the people of **NetEcon (W-PIN), the Workshop on the Economics of Networks, Systems and Computation**: a workshop on money and networks: who pays for the internet, how to set a fair price, and why people share or do not share.

- Every circle is a person who took part in NetEcon (W-PIN).
- A line joins two people who wrote a paper together; a thicker line means more joint papers.

Click a circle to see what the person did at NetEcon (W-PIN).
Type a name or a word of a title in the search box.

## Where it was held

NetEcon (W-PIN) has its own organizers. It grew from the Workshop on Economics of Peer-to-Peer Systems (P2PECON); in 2013 and 2014 it met together with the Workshop on Pricing and Incentives in Networks (W-PIN), whose first meeting was in 2012. Its hosts were SIGCOMM, EC, OSDI, INFOCOM and SIGMETRICS.

| Host | Conference | Years in this atlas |
|---|---|---|
| SIGCOMM | The ACM Conference on Data Communication | 2005, 2008 |
| EC | The ACM Conference on Economics and Computation | 2006, 2007, 2009, 2011, 2017, 2020 |
| OSDI | The USENIX Symposium on Operating Systems Design and Implementation | 2010 |
| INFOCOM | The IEEE International Conference on Computer Communications | 2012 |
| SIGMETRICS | The ACM International Conference on Measurement and Modeling of Computer Systems | 2012, 2013, 2014, 2015, 2016, 2018, 2019 |

## Where the data come from

- The papers come from dblp (https://dblp.org/), the organizers from the proceedings and the pages of the workshop. Each file in `data/programs/` names its source.
- The people are matched with [dblp](https://dblp.org/), which gives every author an id of their own. A name that
  fits no single person in dblp is written as printed.
- **Not complete yet**: the meetings after 2020, and the talks without a paper.

## Files

| File | What it is |
|---|---|
| `data/sources/editions.tsv` | one row per edition: year, own number, host, dates, place, page |
| `data/sources/items.tsv` | one row per paper or talk: year, kind, title, people (with their dblp ids), source |
| `data/programs/*.txt` | the programme of each year, written by `tools/import_items.py` |
| `data/workshops.yaml` | the list of editions, written by `tools/import_items.py` |
| `data/people.yaml` | our own decisions about people, and the dblp ids |
| `docs/` | the web page (GitHub Pages) |

Build: `python3 tools/import_items.py && python3 tools/check_atlas.py && python3 tools/build_atlas.py`.
The tools and the page are the same in every conference atlas: see [CONFERENCE-ATLAS.md](CONFERENCE-ATLAS.md).

Corrections are welcome: use the button "Suggestions & corrections" on the atlas page.
