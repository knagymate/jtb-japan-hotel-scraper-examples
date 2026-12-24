# JTB Japan Hotel Scraper: Python & JavaScript examples

Download hotel and ryokan prices from JTB (jtb.co.jp) for any destination in Japan and your travel dates as JSON, CSV or Excel. Flight + hotel and train + hotel packages work too.

JTB (Japan Travel Bureau) is one of Japan's largest travel companies. Its domestic site is in Japanese.

These examples use the [JTB Japan Hotel Scraper](https://apify.com/knagymate/jtb-scraper), a hosted Actor on Apify. You need a free Apify account and an API token; you don't have to host anything. The repository holds client examples only, the Actor itself runs on Apify.

> **Disclosure:** I am the author and maintainer of this Actor. This project is independent and is not affiliated with or endorsed by JTB.

## What you get

- **Lowest price per adult** for the whole stay, tax included, and the total price for hotel-only searches (`pricePerAdult`, `totalPrice`)
- **Three search types**: hotel only, flight + hotel, or train + hotel (`searchType`)
- **Plan behind the lowest price** of a package: room type, room size and meals (`cheapestPlan`)
- **Flights or train route** of the package (`outboundFlight`, `returnFlight`, `trainRoute`)
- **JTB guest score** from 0 to 100 with sub-scores (`reviewScore`, `reviewSubScores`)
- **Rakuten Travel rating** where JTB shows one (`rakutenReviewScore`)
- **Hot spring, open-air bath**, large bath, parking and Wi-Fi flags (`facilities`)
- **Address, coordinates**, access information, description and photo links (`address`, `location`, `accessInfo`, `images`)
- **Filters and sorting** by price, meals, room type and guest score (`maxPrice`, `mealTypes`, `roomTypes`, `reviewScores`, `sortBy`)

[FIELDS.md](FIELDS.md) describes every input and output field, with types, defaults and allowed values. [sample/sample.csv](sample/sample.csv) has 60 real rows.

## Who it is for

- **Hotels and ryokan:** compare your price and guest score with places in the same town
- **Travel agencies:** check package prices with flights or trains against your own offers
- **Inbound travel planners:** shortlist ryokan with dinner, hot spring or open-air bath
- **Market research:** measure prices and review scores by area and season

## Quick start

Set your token first. You find it in the [Apify Console](https://console.apify.com/settings/integrations).

```bash
export APIFY_TOKEN=your_token
```

### Python

Needs Python 3.10 or newer: `apify-client` 3 doesn't install on older versions, such as the Python 3.9 that comes with macOS.

```bash
cd examples
pip install -r requirements.txt
python quickstart.py
```

```python
import os
from decimal import Decimal

from apify_client import ApifyClient

client = ApifyClient(os.environ["APIFY_TOKEN"])

run_input = {
    "search": "Kyoto",
    "checkIn": "2027-03-09",
    "checkOut": "2027-03-10",
    "maxItems": 20
}

# max_total_charge_usd stops the run before it can cost more than this.
run = client.actor("knagymate/jtb-scraper").call(run_input=run_input, max_total_charge_usd=Decimal("0.50"))

for item in client.dataset(run.default_dataset_id).iterate_items():
    print(item.get("name"), item.get("pricePerAdult"), item.get("reviewScore"))

print("Dataset ID for to_csv.py:", run.default_dataset_id)
```

### JavaScript

```bash
cd examples
npm install
node quickstart.js
```

```js
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: process.env.APIFY_TOKEN });

const input = {
  search: "Kyoto",
  checkIn: "2027-03-09",
  checkOut: "2027-03-10",
  maxItems: 20
};

// maxTotalChargeUsd stops the run before it can cost more than this.
const run = await client.actor('knagymate/jtb-scraper').call(input, { maxTotalChargeUsd: 0.5 });

const { items } = await client.dataset(run.defaultDatasetId).listItems();
for (const item of items) {
  console.log(item.name, item.pricePerAdult, item.reviewScore);
}
```

### Save as CSV or Excel

```bash
python to_csv.py <dataset ID> results.csv
python to_csv.py <dataset ID> results.xlsx
```

## Use cases

Paste one of these inputs into the Actor's JSON input in Apify Console, or use it as the input in the scripts above. The dates are examples, so set your own. Every example stops at 50 properties or fewer.

| Use case | What it does | Input | Store |
|---|---|---|---|
| Shortlist ryokan in Yufuin | Places in the hot spring town of Yufuin with Japanese-style rooms and plans with breakfast and dinner, best JTB guest score first. | [yufuin-ryokan-with-meals.json](examples/yufuin-ryokan-with-meals.json) | [Run it](https://apify.com/knagymate/jtb-scraper) |
| Find cheap hotels in Shinjuku | One adult, one night, up to 15,000 yen, lowest price first. | [cheap-hotels-shinjuku.json](examples/cheap-hotels-shinjuku.json) | [Run it](https://apify.com/knagymate/jtb-scraper) |
| Compare flight + hotel packages | Two nights in Okinawa with flights from Tokyo Haneda. The price per adult includes the round trip, and the flight numbers and times are in the result. | [okinawa-flight-hotel.json](examples/okinawa-flight-hotel.json) | [Run it](https://apify.com/knagymate/jtb-scraper) |
| Compare train + hotel packages | One night in Kyoto with the train from Tokyo, lowest price per adult first. | [kyoto-train-hotel.json](examples/kyoto-train-hotel.json) | [Run it](https://apify.com/knagymate/jtb-scraper) |
| Monitor cherry blossom rates | Kyoto prefecture for a weekend in the cherry blossom season, with the filter for a guest score of 90 or more. A few places without a JTB score can appear too. Schedule it to see how prices change. | [cherry-blossom-rates.json](examples/cherry-blossom-rates.json) | [Run it](https://apify.com/knagymate/jtb-scraper) |

## Integrations

- **Make, Zapier and n8n**: send new prices to Google Sheets or Slack and compare `pricePerAdult` by `propertyId`.
- **Apify API**: start runs and read results from your own code, as in the scripts above.
- **AI agents**: let an assistant search Japanese hotels and ryokan through the [Apify MCP server](https://mcp.apify.com).

## FAQ

**What are the limits?** One destination per run (prefecture, city, onsen town or area) and stays of up to 14 nights. JTB links and names of single hotels are not supported. The Actor returns 100 properties by default; `maxItems` changes that. A search can return fewer if fewer places match.

**Is the price per night?** No. `pricePerAdult` is the lowest price per adult for the whole stay, tax included. For packages it also includes the round-trip flight or train. If you filter by meals, it is the lowest price of plans with those meals.

**Can I get the results in English?** No. Names, addresses and plans are in Japanese, as on JTB, and prices are in Japanese yen. You can type prefectures and many popular places in English; Japanese names give the most precise match.

**What differs between hotel-only and package searches?** `totalPrice` comes only with hotel-only searches. `cheapestPlan` comes only with packages. Flights come with `air_hotel` (one outbound and one return flight per search, the same for every hotel) and the train route with `train_hotel`.

**Which formats can I export?** JSON, CSV, Excel, XML, HTML and RSS from Apify Console or the API, or CSV and Excel with `to_csv.py`.

**How fresh is the data?** Every run reads the site when it starts, so the results show what was public at that moment. Schedule the Actor in Apify Console to keep a dataset current. The sample file is a fixed snapshot.

**Am I allowed to use the data?** The Actor returns publicly visible data. You are responsible for complying with the terms of JTB and with the privacy laws that apply to you.

## Related Actors by the same author

- [Ikyu.com Reviews Scraper](https://apify.com/knagymate/ikyu-com-reviews-scraper): reviews of Japanese hotels and ryokan.
- [Agoda Hotel Scraper](https://apify.com/knagymate/fast-agoda-scraper): hotel prices on Agoda.

## Support

Found a bug or need another field? Open an issue on the [Issues tab of the Actor](https://apify.com/knagymate/jtb-scraper/issues). The [Store page](https://apify.com/knagymate/jtb-scraper) also shows the current price.

## License

The example code is available under the [MIT license](LICENSE). The license does not cover the sample data in `sample/` or the Apify Actor itself. Sample data is included only to show the output format.
