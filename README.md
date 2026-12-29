<p align="center">
  <a href="https://scrapfly.io/blog/posts/how-to-scrape-immobilienscout24"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/cover-orbweb-night.svg">
    <img src="./assets/cover-orbweb-day.svg" alt="ImmobilienScout24 Scraper for Python. Property listings in Germany." width="100%">
  </picture></a>
</p>

# ImmobilienScout24 Scraper for Python

Pass a German property search URL to `scrape_search`. Use the listing URLs with `scrape_properties` for details on individual homes.

[Extracted fields](#extracted-fields) · [Guide](https://scrapfly.io/blog/posts/how-to-scrape-immobilienscout24) · [Python SDK](https://github.com/scrapfly/python-scrapfly) · [Live tests](https://github.com/scrapfly/scrapfly-scrapers/blob/ci-status/status/immobilienscout24-scraper.md)

## Choose a function

With Python 3.12 or later, run `python preview.py` to list the inputs without an API key. See [immobilienscout24.py](immobilienscout24.py) for types and default values.

| Function | Required inputs | Optional inputs |
|---|---|---|
| `scrape_properties` | `urls` | None |
| `scrape_search` | `url`, `scrape_all_pages` | `max_scrape_pages` |

## Run a request

Install [Poetry](https://python-poetry.org/) and set `SCRAPFLY_KEY` in your shell using your [dashboard key](https://scrapfly.io/dashboard). Replace the uppercase values with your own inputs. The last argument is a JSON object.

```sh
poetry install --no-root
poetry run python run.py scrape_search '{"url": "URL", "scrape_all_pages": false, "max_scrape_pages": 1}'
```

The command prints JSON to standard output. Add `> result.json` to save it. A single call can fetch multiple pages and use [API credits](https://scrapfly.io/pricing). Only request data you have permission to access.

If the command reports a missing argument, check the required inputs above. To test the launcher without sending requests, run `python -m unittest -v test_preview`.

## Extracted fields

Each JSON Schema lists common fields. A page may omit some of them.

### `scrape_search`

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "@id": {"type": "string"},
      "@modification": {"type": ["string", "null"]},
      "@creation": {"type": ["string", "null"]},
      "@publishDate": {"type": ["string", "null"]},
      "realEstateId": {"type": ["integer", "null"]},
      "disabledGrouping": {"type": ["string", "null"]},
      "resultlist.realEstate": {
        "type": ["object", "null"],
        "properties": {
          "@xsi.type": {"type": ["string", "null"]},
          "@id": {"type": ["string", "null"]},
          "title": {"type": ["string", "null"]},
          "address": {
            "type": ["object", "null"],
            "properties": {
              "street": {"type": ["string", "null"]},
              "houseNumber": {"type": ["string", "null"]},
              "postcode": {"type": ["string", "null"]},
              "city": {"type": ["string", "null"]},
              "quarter": {"type": ["string", "null"]},
              "wgs84Coordinate": {"type": ["object", "null"]}
            }
          },
          "companyWideCustomerId": {"type": ["string", "null"]},
          "floorplan": {"type": ["string", "null"]},
          "streamingVideo": {"type": ["string", "null"]},
          "listingType": {"type": ["string", "null"]},
          "showcasePlacementColor": {"type": ["string", "null"]},
          "privateOffer": {"type": ["string", "null"]},
          "contactDetails": {
            "type": ["object", "null"],
            "properties": {
              "salutation": {"type": ["string", "null"]},
              "firstname": {"type": ["string", "null"]},
              "lastname": {"type": ["string", "null"]},
              "company": {"type": ["string", "null"]}
            }
          },
          "realtorCompanyName": {"type": ["string", "null"]},
          "realtorLogoForResultList": {
            "type": ["object", "null"],
            "properties": {
              "@xsi.type": {"type": ["string", "null"]},
              "floorplan": {"type": ["string", "null"]},
              "titlePicture": {"type": ["string", "null"]},
              "urls": {"type": ["array", "null"]},
              "galleryAttachments": {"type": ["object", "null"]},
              "spotlightListing": {"type": ["string", "null"]},
              "verifiedBy": {"type": ["array", "null"]},
              "price": {"type": ["object", "null"]},
              "livingSpace": {"type": ["integer", "null"]},
              "numberOfRooms": {"type": ["integer", "null"]},
              "builtInKitchen": {"type": ["string", "null"]},
              "balcony": {"type": ["string", "null"]},
              "garden": {"type": ["string", "null"]},
              "calculatedTotalRent": {"type": ["object", "null"]},
              "attributes": {"type": ["array", "null"]}
            }
          }
        }
      }
    }
  }
}
```

<details>
<summary><code>scrape_properties</code> · id, title, description, address</summary>

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "id": {"type": ["integer", "null"]},
      "title": {"type": "string"},
      "description": {"type": ["string", "null"]},
      "address": {"type": "string"},
      "propertyLlink": {"type": "string"},
      "propertySepcs": {
        "type": ["object", "null"],
        "properties": {
          "floorsNumber": {"type": ["string", "null"]},
          "livingSpace": {"type": ["string", "null"]},
          "livingSpaceUnit": {"type": ["string", "null"]},
          "vacantFrom": {"type": ["string", "null"]},
          "numberOfRooms": {"type": ["integer", "null"]},
          "Garage/parking space": {"type": ["string", "null"]},
          "additionalSpecs": {"type": ["array", "null"], "items": {"type": ["string", "null"]}},
          "internetAvailable": {"type": ["boolean", "null"]},
          "internetSpeed": {"type": ["string", "null"]}
        }
      },
      "price": {
        "type": ["object", "null"],
        "properties": {
          "priceWithoutHeadting": {"type": ["string", "null"]},
          "priceperMeter": {"type": ["string", "null"]},
          "additionalCosts": {"type": ["string", "null"]},
          "heatingCosts": {"type": ["string", "null"]},
          "totalRent": {"type": ["string", "null"]},
          "basisRent": {"type": ["string", "null"]},
          "deposit": {"type": ["string", "null"]},
          "garage/parkingRent": {"type": ["string", "null"]},
          "priceCurrency": {"type": ["string", "null"]}
        }
      },
      "building": {
        "type": ["object", "null"],
        "properties": {
          "constructionYear": {"type": ["integer", "null"]},
          "energySources": {"type": ["string", "null"]},
          "energyCertificate": {"type": ["string", "null"]},
          "energyCertificateType": {"type": ["string", "null"]},
          "energyCertificateDate": {"type": ["integer", "null"]},
          "finalEnergyRrequirement": {"type": ["string", "null"]}
        }
      },
      "attachments": {
        "type": ["object", "null"],
        "properties": {
          "propertyImages": {"type": ["array", "null"], "items": {"type": ["string", "null"]}},
          "videoAvailable": {"type": ["boolean", "null"]}
        }
      },
      "agencyName": {"type": ["string", "null"]},
      "agencyAddress": {"type": ["string", "null"]}
    }
  }
}
```

</details>

## Source

The scraper lives in [the Python collection](https://github.com/scrapfly/scrapfly-scrapers/tree/main/immobilienscout24-scraper). This repository adds a single-function launcher and offline tests. [UPSTREAM](UPSTREAM) records the source revision.

[Report a parser issue](https://github.com/scrapfly/scrapfly-scrapers/issues/new) · [License](LICENSE)
