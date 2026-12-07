# ZaubaCorp Indian Company, CIN, Director & Official Email Scraper (Python API & MCP)

Extract verified Indian MCA corporate records—**Company Name, 21-digit CIN, Official Registered Email, Paid-Up Capital, RoC, Registered Address, and Active Directors**—in structured JSON, CSV, or Excel. Zero proxy overhead.

👉 **[Run Live on Apify Store (Try for Free)](https://apify.com/interconnected_thought/zaubacorp-indian-company-director-scraper)**

---

## Sample JSON Record

```json
{
  "companyName": "HERO SOLAR ENERGY PRIVATE LIMITED",
  "cin": "U40106DL2013PTC250501",
  "companyStatus": "Active",
  "email": "secretarial@herofutureenergies.com",
  "roc": "RoC-Delhi",
  "paidUpCapital": "₹ 5,04,75,11,790",
  "directorNames": "Rahul Munjal, Ujjwal Munjal, Rajesh Puri, Mayur Gupta",
  "incorporationDate": "09-04-2013",
  "address": "PLOT NO. 201, FIRST FLOOR, OKHLA INDUSTRIAL ESTATE PHASE- III, NEW DELHI South Delhi DL 110020 IN",
  "companyUrl": "[https://www.zaubacorp.com/company/HERO-SOLAR-ENERGY-PRIVATE-LIMITED/U40106DL2013PTC250501](https://www.zaubacorp.com/company/HERO-SOLAR-ENERGY-PRIVATE-LIMITED/U40106DL2013PTC250501)"
}
```

## Python Quickstart

```bash
pip install apify-client
```

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_API_TOKEN")

run = client.actor("interconnected_thought/zaubacorp-indian-company-director-scraper").call(
    run_input={
        "searchQueries": ["solar energy", "logistics private limited"],
        "maxItems": 100,
        "activeOnly": True,
    }
)

for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item["companyName"], "|", item["cin"], "|", item["email"])
```

## Related Indian B2B Data Tools
- **[IndiaMART Verified Supplier, Exporter & Price Scraper](https://apify.com/interconnected_thought/indiamart-verified-supplier-scraper)** ([GitHub Repo](https://github.com/alenkurian1/indiamart-supplier-scraper-api))
