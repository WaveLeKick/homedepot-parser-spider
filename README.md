[Homedepot Parser Spider](https://apify.com/getdataforme/homedepot-parser-spider?fpr=data)

The Homedepot Parser Spider is a powerful Apify Actor designed to extract detailed product information from Home Depot's website. It efficiently scrapes product data such as titles, descriptions, pricing, availability, images, and attributes, making it ideal for e-commerce analysis and data aggregation. This tool ensures reliable, structured data output to support various business and research needs.

## Features

- **Comprehensive Data Extraction**: Captures key product details including title, description, category, brand, SKU, UPC, pricing, stock status, images, and customer ratings/reviews.
- **Flexible URL Input**: Supports multiple product URLs for batch processing, allowing users to scrape single or multiple items in one run.
- **Proxy Integration**: Utilizes Apify's residential proxies with US-based IP rotation to avoid detection and ensure smooth scraping.
- **Structured JSON Output**: Delivers clean, machine-readable data in a consistent format, perfect for integration with databases or analytics tools.
- **High Performance**: Optimized for speed and reliability, handling multiple requests efficiently while respecting rate limits.
- **Error Handling**: Built-in mechanisms to manage failed requests and provide detailed logs for troubleshooting.
- **Scalable and Customizable**: Easily configurable for different use cases, with options for custom outputs upon request.

## Input Parameters

| Parameter | Type | Required | Description | Example |
| --- | --- | --- | --- | --- |
| Urls | array | Yes (minItems: 1) | List of Home Depot product URLs to scrape. Each URL must be a valid HTTP/HTTPS link. | ["[https://www.homedepot.com/p/RYOBI-1800-PSI-1-2-GPM-Cold-Water-Corded-Electric-Pressure-Washer-RY141802/317623149?MERCH=REC-](https://www.homedepot.com/p/RYOBI-1800-PSI-1-2-GPM-Cold-Water-Corded-Electric-Pressure-Washer-RY141802/317623149?MERCH=REC-)*-personalizedDeals-*-n/a-*-2-*-n/a-*-n/a-*-n/a-*-n/a-*-n/a"] |
| proxy | object | No | Proxy configuration for scraping, including Apify proxy settings with residential groups and US country targeting. | {"useApifyProxy": true, "apifyProxyGroups": ["RESIDENTIAL"], "apifyProxyCountry": "US"} |

## Example Usage

To run the Actor, provide input parameters in JSON format. Here's an example input:

```
{
  "Urls": [
    "https://www.homedepot.com/p/RYOBI-1800-PSI-1-2-GPM-Cold-Water-Corded-Electric-Pressure-Washer-RY141802/317623149?MERCH=REC-_-personalizedDeals-_-n/a-_-2-_-n/a-_-n/a-_-n/a-_-n/a-_-n/a"
  ],
  "proxy": {
    "useApifyProxy": true,
    "apifyProxyGroups": ["RESIDENTIAL"],
    "apifyProxyCountry": "US"
  }
}
```

Example output (array of objects):

```
[
  {
    "source_metadata": {
      "source_id": "apionline.homedepot.com",
      "source_url": "https://www.homedepot.com/p/RYOBI-1800-PSI-1-2-GPM-Cold-Water-Corded-Electric-Pressure-Washer-RY141802/317623149?MERCH=REC-_-personalizedDeals-_-n/a-_-2-_-n/a-_-n/a-_-n/a-_-n/a-_-n/a",
      "extraction_timestamp": "2025-12-24T07:44:33.029241",
      "scraper_version": "1.0.0"
    },
    "product": {
      "product_id": "317623149",
      "title": "1800 PSI 1.2 GPM Cold Water Corded Electric Pressure Washer",
      "description": "The RYOBI 1800 PSI 1.2 GPM Electric Pressure Washer is the perfect lightweight and portable solution for your outdoor cleaning needs. Without the hassle of gas, this electric pressure washer is ideal for light duty tasks like cleaning patio furniture, grills, windows, bikes, boats, campers, decks, and other outdoor applications. Weighing just 16 lbs, this pressure washer is compact, making it convenient to transport and store in small spaces. The included 20' ultra flex hose is 50% lighter than a standard high pressure hose, reducing fatigue and allowing for easy maneuverability. The spray wand is equipped with a \u00bc\" quick-connect nozzle coupler, making nozzle changes quick and simple. Clean a variety of messes with the two included nozzles, and get the job done 50% faster than a standard nozzle with the included turbo nozzle. Attach the soap applicator for a deeper clean when detergent is needed on tougher jobs. This pressure washer is backed by the RYOBI 3-year limited warranty. This kit includes the RY141802 1800 PSI 1.2 GPM Pressure Washer, Trigger Handle, Spray Wand, 20' Ultra Flex Hose, Soap Tank, \u00bc\" Quick-Connect Nozzles (15\u00b0, Turbo, Soap), & Operator's Manual.",
      "category": [
        "Outdoors",
        "Outdoor Power Equipment",
        "Pressure Washers",
        "Electric Pressure Washers",
        "Corded Electric Pressure Washers"
      ],
      "brand": "RYOBI",
      "sku": "1006862943",
      "upc": "046396039613"
    },
    "pricing": {
      "currency": "USD",
      "list_price": null,
      "sale_price": 99,
      "discount_percentage": null
    },
    "availability": {
      "is_in_stock": true,
      "stock_quantity": null
    },
    "images": [
      "https://images.thdstatic.com/productImages/279bb217-b5f9-48b2-8920-f99626042bb1/svn/ryobi-corded-electric-pressure-washers-ry141802-64_1000.jpg",
      "https://images.thdstatic.com/productImages/cdf0ffee-7212-4950-8671-631e8e8b515c/svn/ryobi-corded-electric-pressure-washers-ry141802-e1_1000.jpg",
      "https://images.thdstatic.com/productImages/a310b69a-0119-4961-a153-645e4854afb3/svn/ryobi-corded-electric-pressure-washers-ry141802-40_1000.jpg",
      "https://images.thdstatic.com/productImages/7d1af417-2b44-4b52-805c-a51bc7192e6f/svn/ryobi-corded-electric-pressure-washers-ry141802-a0_1000.jpg",
      "https://images.thdstatic.com/productImages/bd8e0a60-92a3-47d6-b5c8-c6cd213d5053/svn/ryobi-corded-electric-pressure-washers-ry141802-1d_1000.jpg",
      "https://images.thdstatic.com/productImages/3b792cd9-5c9c-4998-adda-e1c28117f755/svn/ryobi-corded-electric-pressure-washers-ry141802-66_1000.jpg",
      "https://images.thdstatic.com/productImages/e556e60d-d299-410b-b218-22ad655384e5/svn/ryobi-corded-electric-pressure-washers-ry141802-77_1000.jpg",
      "https://images.thdstatic.com/productImages/798aa6d6-91b8-4f99-8f58-ce99fefa1a9e/svn/ryobi-corded-electric-pressure-washers-ry141802-c3_1000.jpg",
      "https://images.thdstatic.com/productImages/875aff07-2199-41e9-b40b-da5aef2e2822/svn/ryobi-corded-electric-pressure-washers-ry141802-4f_1000.jpg",
      "https://images.thdstatic.com/productImages/b8732df5-f758-4f1b-b19c-107e75074771/svn/ryobi-corded-electric-pressure-washers-ry141802-1f_1000.jpg",
      "https://images.thdstatic.com/productImages/d03d41d8-2612-4330-b4b9-933460ae1b9b/svn/ryobi-corded-electric-pressure-washers-ry141802-44_1000.jpg",
      "https://images.thdstatic.com/productImages/df1f6ad0-fd5b-4e40-98a6-a32e2a94f783/svn/ryobi-corded-electric-pressure-washers-ry141802-fa_1000.jpg",
      "https://images.thdstatic.com/productImages/46e64b6d-8ac0-4f5f-bd73-597d88c9af89/svn/ryobi-corded-electric-pressure-washers-ry141802-76_1000.jpg",
      "https://images.thdstatic.com/productImages/67acd63a-177b-4cfa-a8f5-d681cb20718d/svn/ryobi-corded-electric-pressure-washers-ry141802-d4_1000.jpg",
      "https://images.thdstatic.com/productImages/4183d7e7-b7a0-4d30-9d86-1ffebbbc8da8/svn/ryobi-corded-electric-pressure-washers-ry141802-31_1000.jpg"
    ],
    "attributes": {
      "rating_value": "4.4295",
      "review_count": "4477"
    }
  }
]
```

## Use Cases

- **Market Research**: Analyze product trends, categories, and pricing across Home Depot's catalog for consumer insights.
- **Competitive Intelligence**: Monitor competitors' products, prices, and availability to inform pricing strategies.
- **Price Monitoring**: Track sale prices and discounts for automated alerts on price changes.
- **Content Aggregation**: Collect product images, descriptions, and reviews for content creation or e-commerce platforms.
- **Academic Research**: Gather data on consumer goods for studies in economics, marketing, or supply chain management.
- **Business Automation**: Integrate scraped data into workflows for inventory management or sales forecasting.

## Installation and Usage

1. Search for "Homedepot Parser Spider" in the Apify Store
2. Click "Try for free" or "Run"
3. Configure input parameters
4. Click "Start" to begin extraction
5. Monitor progress in the log
6. Export results in your preferred format (JSON, CSV, Excel)

## Output Format

The Actor outputs an array of JSON objects, each representing a scraped product. Key sections include `source_metadata` (extraction details like URL and timestamp), `product` (core details such as ID, title, description, category, brand, SKU, and UPC), `pricing` (currency, prices, and discounts), `availability` (stock status), `images` (array of URLs), and `attributes` (ratings and review counts). This structured format ensures easy parsing and integration.

## Support

For custom/simplified outputs or bug reports, please contact:

- Email: [support@getdataforme.com](mailto:support@getdataforme.com)
- Subject line: "custom support"
- Contact form: [https://getdataforme.com/contact/](https://getdataforme.com/contact/)

We're here to help you get the most out of this Actor!