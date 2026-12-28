# TCG Card Recognizer

Find the closest catalog matches for a **cropped trading card image**, entirely offline. The Python package includes the SQLite reference database in its wheel and source distribution. For full photographs see [Pokémon Card Merger](https://github.com/FirstLight1/pokemon-card-merger), which detects and crops the card before calling this library.

## Quick start

Requires Python 3.12+ and Git. From an activated virtual environment run

```sh
python -m pip install git+https://github.com/FirstLight1/tcg-card-recognizer.git
```

```python
from pathlib import Path
from tcg_card_recognizer import Recognizer

recognizer = Recognizer()
for distance, card_id, name, number, set_code in recognizer.recognize(
    Path("card.png").read_bytes(), top_k=5
):
    print(distance, card_id, name, number, set_code)
```

A smaller distance means fewer differing bits in the perceptual hashes. It is not a probability. The method returns a list of tuples, reads the database in read-only mode on each call and closes the connection. For your own compatible catalog use `Recognizer(db_path="custom.db")`.

## What happens when the card is unknown?

<img src="docs/images/sample.png" width="145" align="left" alt="Fictional Daybreak card with a sunrise over blue hills">

Try [this fictional sample](docs/images/sample.png) as `card.png`. Five different records tie at distance 16. The first is simply first in the ordering. An application should let the user reject all five.

| Distance | ID | Number | Set |
| ---: | ---: | --- | --- |
| 16 | 969 | 161 | ASC |
| 16 | 5890 | 003 | SVE |
| 16 | 10043 | 191 | SWSH02 |
| 16 | 13354 | 53 | WCD |
| 16 | 33681 | P-089 | OP-PR |

<br clear="left">

## Bundled coverage

| Game | Groups with numbered cards | Reference records |
| --- | ---: | ---: |
| Pokémon | 212 | 27,148 |
| One Piece | 82 | 6,787 |
| Riftbound | 12 | 1,552 |
| **Total** | **306** | **35,487** |

The database lists 321 groups. Only the 306 with matching records are counted here. A group can include promotional products or multiple printings. See [all included groups](docs/catalog.md) for names, abbreviations and counts.

## Performance and limits

[Recognition](src/tcg_card_recognizer/recognizer.py) resizes input to 200 × 279, computes a perceptual hash, compares it with every reference and sorts by distance. A warm run on Linux x86-64 with Python 3.12 and the locked dependencies took **68 ms median** over 30 calls on a solid red 200 × 279 PNG. This includes database reads and ranking. It excludes card detection.

Real-photo accuracy has not been measured. Similar artwork, glare and missing printings can produce plausible false matches. [Benchmark instructions](docs/maintenance.md) cover latency and labeled accuracy.

## Develop

```sh
git clone https://github.com/FirstLight1/tcg-card-recognizer.git
cd tcg-card-recognizer
uv sync --locked --python 3.12
uv run --python 3.12 python -m unittest discover -s tests
uv build
```

For local editing, run `python -m pip install -e .` in the checkout. See [catalog maintenance and sources](docs/maintenance.md), [contribution notes](CONTRIBUTING.md) and [security reporting](SECURITY.md).
