# SPARQL Querying Guide for Wikidata

## **1. Introduction to SPARQL**

SPARQL (SPARQL Protocol and RDF Query Language) is a query language for retrieving and manipulating data stored in RDF (Resource Description Framework) format. Wikidata uses SPARQL to allow users to query its structured knowledge base.

## **2. Understanding Wikidata Identifiers: **``** and **``

- **(Entity ID):** Represents an item (e.g., `Q7889` is the item for *video games*).
- **(Property ID):** Represents an attribute/property of an item (e.g., `P136` is *genre*).

### **Example:**

- *The Legend of Zelda: Breath of the Wild* → `Q27935402`
- *Genre* (Property) → `P136`
- *Action-adventure* (Value of Genre) → `Q134556`

## **3. Basic SPARQL Query Structure**

A basic SPARQL query consists of:

```sparql
SELECT ?item ?itemLabel WHERE {
  ?item wdt:P31 wd:Q7889.  # Find items that are instances of video games
  SERVICE wikibase:label { bd:serviceParam wikibase:language "en". }
}
LIMIT 10
```

### **Explanation:**

- `SELECT ?item ?itemLabel`: Specifies which variables to return.
- `WHERE {}`: Defines the conditions.
- `?item wdt:P31 wd:Q7889`: Filters items that are instances (`P31`) of video games (`Q7889`).
- `SERVICE wikibase:label`: Retrieves human-readable labels.
- `LIMIT 10`: Returns only 10 results.

## **4. Filtering by Properties**

SPARQL supports filtering with properties like genre, release date, and sales.

### **Example: Find Video Games Released in 2024**

```sparql
SELECT ?game ?gameLabel ?releaseDate WHERE {
  ?game wdt:P31 wd:Q7889;  # Instance of Video Game
        wdt:P577 ?releaseDate.  # Release Date
  FILTER(YEAR(?releaseDate) = 2024)
  SERVICE wikibase:label { bd:serviceParam wikibase:language "en". }
}
ORDER BY ?releaseDate
LIMIT 10
```

## **5. Optional Properties and Joins**

Some items may not have certain properties. To avoid missing results, use `OPTIONAL`.

### **Example: Get Games with Optional Platform Data**

```sparql
SELECT ?game ?gameLabel ?platform ?platformLabel WHERE {
  ?game wdt:P31 wd:Q7889.  # Instance of Video Game
  OPTIONAL { ?game wdt:P400 ?platform. }  # Platform (if available)
  SERVICE wikibase:label { bd:serviceParam wikibase:language "en". }
}
LIMIT 10
```

## **6. Using Filters to Narrow Results**

You can filter results by conditions such as numeric values, text, or date comparisons.

### **Example: Find Games with More Than 5 Million Sales**

```sparql
SELECT ?game ?gameLabel ?unitsSold WHERE {
  ?game wdt:P31 wd:Q7889;  # Instance of Video Game
        wdt:P7887 ?unitsSold.  # Units Sold
  FILTER(?unitsSold > 5000000)  # More than 5 million copies sold
  SERVICE wikibase:label { bd:serviceParam wikibase:language "en". }
}
ORDER BY DESC(?unitsSold)
LIMIT 10
```

## **7. Sorting and Limiting Results**

- Use `ORDER BY` to sort results (`ASC` for ascending, `DESC` for descending).
- Use `LIMIT` to cap the number of results.

```sparql
ORDER BY DESC(?unitsSold)  # Highest sales first
LIMIT 10  # Show only top 10
```

## **8. Querying Relationships Between Entities**

You can find linked items using properties.

### **Example: Find Games Developed by Nintendo (**``**)**

```sparql
SELECT ?game ?gameLabel WHERE {
  ?game wdt:P31 wd:Q7889;  # Instance of Video Game
        wdt:P178 wd:Q31851.  # Developed by Nintendo
  SERVICE wikibase:label { bd:serviceParam wikibase:language "en". }
}
LIMIT 10
```

## **9. Finding Award-Winning Games**

To find games that won *Game of the Year*, query the award property (`P166`).

```sparql
SELECT ?game ?gameLabel ?awardLabel WHERE {
  ?game wdt:P31 wd:Q7889;  # Instance of Video Game
        wdt:P166 wd:Q623334.  # Winner of Game of the Year
  SERVICE wikibase:label { bd:serviceParam wikibase:language "en". }
}
LIMIT 10
```

## **10. Running Queries on Wikidata**

To test your queries, visit: 👉 [[Wikidata Query Service](https://query.wikidata.org/)](https://query.wikidata.org/)

## **Conclusion**

- **SPARQL is powerful** for querying structured data in Wikidata.
- Use `Q` IDs for entities and `P` IDs for properties.
- Use `FILTER`, `OPTIONAL`, and `ORDER BY` to refine results.
- Test queries in the [[Wikidata Query Service](https://query.wikidata.org/)](https://query.wikidata.org/).

Happy querying! 🚀