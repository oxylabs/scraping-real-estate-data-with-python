# Scraping Real Estate Data With Python

[![Oxylabs promo code](https://raw.githubusercontent.com/oxylabs/product-integrations/refs/heads/master/Affiliate-Universal-1090x275.png)](https://oxylabs.io/pages/gitoxy?utm_source=github&utm_medium=referral&utm_content=scraping-real-estate-data-with-python&utm_campaign=banner&groupid=877)

<p align="left">
  <a href="https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=scraping-real-estate-data-with-python&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%9A%80_Get_Started-FF6B35?style=for-the-badge" alt="Get started"></a>
  <a href="https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=scraping-real-estate-data-with-python&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%9A_Documentation-4A90E2?style=for-the-badge" alt="Documentation"></a>
  <a href="https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=scraping-real-estate-data-with-python&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%8A_Dashboard-2EA44F?style=for-the-badge" alt="Dashboard"></a>
  <a href="https://discord.gg/Pds3gBmKMH"><img src="https://img.shields.io/badge/%F0%9F%92%AC_Discord-5865F2?style=for-the-badge" alt="Discord"></a>
  <a href="https://www.youtube.com/@oxylabs"><img src="https://img.shields.io/badge/%E2%96%B6%EF%B8%8F_YouTube-FF0000?style=for-the-badge" alt="YouTube"></a>
</p>

Here's the process of collecting public property data from [Redfin](https://www.redfin.com/) with Python and Oxylabs' Web Scraper API. You can collect real estate data such as prices, sizes, the number of beds and baths available, and addresses — enough to spot a good deal or read the market properly. New projects should start with [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=scraping-real-estate-data-with-python&groupid=877), which covers the same ground.

For the full guide, check our [blog post](https://oxylabs.io/blog/scraping-real-estate-data?utm_source=github&utm_medium=referral&utm_content=scraping-real-estate-data-with-python&groupid=877).

- [What is real estate data scraping?](#what-is-real-estate-data-scraping)
- [Practical use cases](#practical-use-cases)
- [Why choose Oxylabs?](#why-choose-oxylabs)
- [FAQ](#faq)
- [Learn more](#learn-more)
- [Contacts](#contacts)

## What is real estate data scraping?

Real estate data scraping is the automated collection of public property listings — asking
price, size, bed and bath counts, address and listing status — from portals such as
[Redfin](https://www.redfin.com/), so the data can be analysed as a table instead of read one
page at a time.

The hard part is not parsing; it is fetching. Property portals render much of a listing with
JavaScript and serve different content by location. This guide uses Oxylabs' Web Scraper API to
do the fetching — one POST request returns the rendered HTML — and then Beautiful Soup and
pandas to turn it into a CSV.

> **About this guide:** Web Scraper API is currently available to existing customers only — the documentation now lists it as *Web Scraper API (Classic)*. It is kept for customers who already use Web Scraper API. If you are new to Oxylabs, use [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=scraping-real-estate-data-with-python&groupid=877) and the [Web API documentation](https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=scraping-real-estate-data-with-python&groupid=877) instead.

## 1. Prepare environment

```python
touch main.py
```

### Install dependencies

```python
pip install bs4 requests pandas
```

### Import libraries

```python
import requests
import pandas as pd
from bs4 import BeautifulSoup
```

## 2. Prepare the API request

```python
USERNAME = "USERNAME"
PASSWORD = "PASSWORD"

payload = {
    "source": "universal",
    "url": "https://www.redfin.com/city/29470/IL/Chicago",
}
```

## 3. Send request

```python
response = requests.post(
    url="https://realtime.oxylabs.io/v1/queries",
    auth=(USERNAME, PASSWORD),
    json=payload,
)
response.raise_for_status()
print(response.status_code)
```
## 4. Extract HTML

```python
html = response.json()["results"][0]["content"]
soup = BeautifulSoup(html, "html.parser")
```

## 5. Parse data from HTML

![Locating elements](images/Redfin1.jpg)

![Locating elements](images/Redfin2.jpg)

```python
def extract_data_from_listing(listing):
    price = listing.find("span", {"class": "homecardV2Price"}).get_text(strip=True)
    address = listing.find("span", {"class": "collapsedAddress"}).get_text(strip=True)
    stats = listing.find_all("div", {"class":"stats"})
    try:
        bed_count_elem, bath_count_elem, size_elem = stats[0], stats[1], stats[2]
    except IndexError:
        raise Exception("Got less stats than expected")

    bed_count = bed_count_elem.get_text(strip=True)
    bath_count = bath_count_elem.get_text(strip=True)
    size = size_elem.get_text(strip=True)

    return {
        "price": price,
        "address": address,
        "bed_count": bed_count,
        "bath_count": bath_count,
        "size": size,
    }


data = []

for listing in soup.find_all("div", {"class": "bottomV2"}):
    entry = extract_data_from_listing(listing)
    data.append(entry)
```
**Note:** you can also request Markdown output using `"markdown: true"` flag to get results in an easy-to-read format for various AI workflows.

## 6. Save to CSV

```python
df = pd.DataFrame(data)
df.to_csv("real_estate_data.csv")
```

## The complete code

```python
import requests
import pandas as pd
from bs4 import BeautifulSoup


def extract_data_from_listing(listing):
    price = listing.find("span", {"class": "homecardV2Price"}).get_text(strip=True)
    address = listing.find("span", {"class": "collapsedAddress"}).get_text(strip=True)
    stats = listing.find_all("div", {"class":"stats"})
    try:
        bed_count_elem, bath_count_elem, size_elem = stats[0], stats[1], stats[2]
    except IndexError:
        raise Exception("Got less stats than expected")

    bed_count = bed_count_elem.get_text(strip=True)
    bath_count = bath_count_elem.get_text(strip=True)
    size = size_elem.get_text(strip=True)

    return {
        "price": price,
        "address": address,
        "bed_count": bed_count,
        "bath_count": bath_count,
        "size": size,
    }


USERNAME = "USERNAME"
PASSWORD = "PASSWORD"

payload = {
    "source": "universal",
    "url": "https://www.redfin.com/city/29470/IL/Chicago",
}

response = requests.post(
    url="https://realtime.oxylabs.io/v1/queries",
    auth=(USERNAME, PASSWORD),
    json=payload,
)
response.raise_for_status()

html = response.json()["results"][0]["content"]
soup = BeautifulSoup(html, "html.parser")

data = []

for listing in soup.find_all("div", {"class": "bottomV2"}):
    entry = extract_data_from_listing(listing)
    data.append(entry)


df = pd.DataFrame(data)
df.to_csv("real_estate_data.csv")
```

## Wrapping up

Using Python and Web Scraper API is a seamless way to automate real estate data collection processes required for insights into the real estate market. 

Please refer to our [technical documentation](https://developers.oxylabs.io/products/web-scraper-api?utm_source=github&utm_medium=referral&utm_content=scraping-real-estate-data-with-python&groupid=877) for more on the API parameters and variables found in this tutorial.

## Practical use cases

| Use case | What you collect |
| --- | --- |
| Market research | Asking prices across a city or postcode, sampled often enough to show movement |
| Comparable analysis | Beds, baths, floor area and address for listings near a subject property |
| Investment screening | Listings filtered by price per square foot, so outliers surface without manual review |
| Inventory tracking | Which properties appear for an area and when they drop off, which is how time-on-market is measured |
| Price change monitoring | The same listing sampled over time, to record reductions rather than just the current ask |
| Valuation models | A structured history of listing attributes and prices to train or sanity-check a model |

## Why choose Oxylabs?

- **Access handled for you:** JavaScript rendering, proxy rotation and traffic challenges are the service's problem, not your code's.
- **Built for scale:** the same infrastructure behind millions of daily requests, with a 195+ country proxy pool underneath.
- **Output you can use:** Markdown, HTML, structured JSON or a screenshot, chosen per request.
- **Pay for results, not attempts:** you are charged for successfully delivered results — see [pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=scraping-real-estate-data-with-python&groupid=877).
- **Support around the clock:** 24/7 support, trusted by 15,000+ clients globally.

To evaluate our products before purchasing, you may request a free trial by submitting an inquiry. Free trials are subject to approval and involve no upfront commitment.

## FAQ

### Is scraping real estate data legal?

Collecting publicly available information is generally permissible, but the answer depends on the jurisdiction, the site's terms and whether any personal data is involved. Review the target's terms and take your own legal advice before running a collection at scale.

### Why not just use `requests` directly?

You can, and for a few pages it is fine. At volume the practical problems are rendering and access: listings are built client-side, and portals vary what they serve by region. The API handles the fetching layer so the code below is only about parsing.

### How do I collect listings for a different city?

Change the `url` in the payload to the portal's search URL for that area. The parsing code keys off the listing markup, not the location, so it carries over.

### Can I get structured data instead of HTML?

Yes. [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=scraping-real-estate-data-with-python&groupid=877) returns Markdown, HTML, structured JSON or a screenshot per request, which removes the parsing step entirely for many targets. See the [Web API documentation](https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=scraping-real-estate-data-with-python&groupid=877).

## Learn more

- [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=scraping-real-estate-data-with-python&groupid=877) — the current product for new projects, and its [documentation](https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=scraping-real-estate-data-with-python&groupid=877)
- [Scraping real estate data](https://oxylabs.io/blog/scraping-real-estate-data?utm_source=github&utm_medium=referral&utm_content=scraping-real-estate-data-with-python&groupid=877) — the full write-up of this tutorial
- [Web Scraper API documentation](https://developers.oxylabs.io/products/web-scraper-api?utm_source=github&utm_medium=referral&utm_content=scraping-real-estate-data-with-python&groupid=877) — the API used in the code below
- [Pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=scraping-real-estate-data-with-python&groupid=877)
- [Oxylabs documentation](https://developers.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=scraping-real-estate-data-with-python&groupid=877)

## Contacts

If you have questions or need support, reach out at [support@oxylabs.io](mailto:support@oxylabs.io), through live chat on the [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=scraping-real-estate-data-with-python&groupid=877), or join our [Discord community](https://discord.gg/Pds3gBmKMH). You can also watch on [YouTube](https://www.youtube.com/@oxylabs) and follow Oxylabs on [GitHub](https://github.com/oxylabs). For enterprise inquiries, contact your dedicated account manager.
