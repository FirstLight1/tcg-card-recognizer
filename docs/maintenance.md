# Catalog maintenance and evaluation

The [collector](../card-hashing/get_card_data.py) reads TCGCSV's TCGplayer group and product feeds and follows the listed image URLs. Entries without a usable collector number or image can be skipped. The package ships metadata and perceptual hashes. Artwork, trademarks and source data remain subject to their respective owners' terms. Check [TCGCSV](https://tcgcsv.com/) and upstream terms before collection or redistribution.

## Updating the snapshot

1. Use a disposable checkout. Save a copy of `src/tcg_card_recognizer/tcg-data.db`. The collector writes directly to it. The [schema script](../card-hashing/db.py) seeds a fresh database and should not be rerun on an existing catalog.
2. Install optional tools with `uv sync --extra data`. Copy [the example](../card-hashing/.env.example) to `card-hashing/.env`. Choose a writable image directory outside Git and a private notification topic.
3. Inspect the collector's main block before running `uv run --extra data python card-hashing/get_card_data.py`. It downloads images, may send notifications and skips known groups in the discovery pass. Check interrupted groups separately. Existing product IDs are ignored on insert.
4. Run `PRAGMA integrity_check` on the copy, review changes by group and inspect missing numbers or images. Update [the coverage table](../README.md#bundled-coverage) and [catalog](catalog.md) together. Run the tests and `uv build`. Install the wheel in a clean environment and run the README example outside the checkout.

## Reproduce the timing

```python
from io import BytesIO
from statistics import median
from time import perf_counter
from PIL import Image
from tcg_card_recognizer import Recognizer

buf = BytesIO()
Image.new("RGB", (200, 279), "red").save(buf, "PNG")
image = buf.getvalue()
model = Recognizer()
model.recognize(image)
times = []
for _ in range(30):
    start = perf_counter()
    model.recognize(image)
    times.append((perf_counter() - start) * 1000)
print(f"Median {median(times):.1f} ms")
```

## Measuring accuracy

Collect labeled photographs you have permission to use. Keep the labels and catalog version together. Record the expected card ID or mark an unknown. Separate clean, reflective, rotated and similar-art examples. Report the fractions of known cards whose exact ID ranks first and within five. For unknowns, report how often the consuming app accepts an incorrect ID. Tune rejection rules on a separate set. The bundled unit tests measure ranking behavior on fixtures only.
