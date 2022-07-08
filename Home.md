# Welcome to the ScrapingQUOTESTOSCRAPE wiki!

## Create a Project
```bash
scrapy startproject quotetoscrape
```

## Fetch URL
```bash
fetch('https://quotes.toscrape.com')
```

## Get Quote Elements
```python3
quotes = response.css('div.quote')
```

## Get a quote texts
```python3
text = quotes.css('span.text::text').getall()
```

## Get a quote authors
```python3
authors = quotes.css('small.author::text').getall()
```

## Get a quote tags
```python3
tags = quotes.css('meta').attrib['content']
```

## Export scraped data to JSON/CSV/XML
```bash
scrapy crawl quotestoscrape -O quotestoscrape.json
```