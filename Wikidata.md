Welcome to the SWE573 wiki!
# Research
## 1. What is Wikidata?
- **Definition:** Wikidata is a free, collaborative, multilingual knowledge base that stores structured data. It serves as a central source of data for Wikimedia projects (e.g., Wikipedia) and external applications.
- **Purpose:** Provide machine-readable data to support facts, interlinking, and queries across languages and projects.

## 2. How Does Wikidata Work?
- **Collaborative Editing:** Users and bots add/edit data via a web interface or APIs.
- **Structured Data:** Information is stored as items (e.g., "Paris"), properties (e.g., "population"), and statements (e.g., "Paris has a population of 2.2 million").
- **Querying:** Data can be retrieved via the [Wikidata Query Service (SPARQL)](https://query.wikidata.org/).

## 3. Data Structure
- Wikidata uses a graph-based model where:

    **Nodes** = Items (e.g., Q123) or Values (e.g., strings, dates).

    **Edges** = Properties (e.g., P31 = "instance of").

**Key Components**
Component | Description | Example
-- | -- | --
Item (QID) | Represents a real-world entity, concept, or event. Identified by Q+number. | Q90 = Paris
Property (PID) | Defines relationships or attributes. Identified by P+number. | P31 = "instance of"
Statement | A claim linking an item to a value via a property. May include qualifiers. | Q90 → P31 → Q5119 (capital)
Qualifier | Adds context to a statement (e.g., temporal constraints). | P580 = "start time" → 1984
Reference | Source supporting a statement (e.g., a book or URL). | P248 = "stated in" → Q1234

**Popular Items (QIDs)**
QID | Label | Description
-- | -- | --
Q5 | Human | A human being.
Q515 | City | Urban area with a large population.
Q6256 | Country | Sovereign state.
Q532 | Village | Small human settlement.
Q3305213 | Painting | Artistic creation on a surface.
Q2 | Earth | Third planet from the Sun.
Q30 | United States | Country in North America.
Q142 | France | Country in Europe.
Q456 | London | Capital of the United Kingdom.
Q159 | Russia | Largest country in the world.
Q145 | United Kingdom | Sovereign state in Europe.
Q183 | Germany | Country in Central Europe.
Q48 | Berlin | Capital of Germany.
Q60 | New York City | Largest city in the United States.
Q1741 | Titanic | British passenger liner that sank in 1912.
Q1339 | Albert Einstein | Theoretical physicist.
Q42 | Douglas Adams | Author of "The Hitchhiker's Guide to the Galaxy."
Q185441 | Mona Lisa | Famous painting by Leonardo da Vinci.
Q165 | Star Wars | Popular film franchise.
Q364 | Harry Potter | Fantasy novel series by J.K. Rowling.



**Common Properties (PIDs)**
PID | Label | Description
-- | -- | --
P31 | Instance of | Categorizes an item (e.g., "Q5 → human").
P279 | Subclass of | Hierarchical classification (e.g., "dog → mammal").
P571 | Inception | Date of creation/founding.
P21 | Sex or gender | Gender identity (e.g., male/female).
P106 | Occupation | Profession (e.g., "painter").
P569 | Date of birth | Birth date of a person.
P570 | Date of death | Death date of a person.
P17 | Country | Sovereign state (e.g., "Q30 → United States").
P131 | Located in | Location of an item (e.g., "Q456 → London").
P18 | Image | Depicts the item (e.g., a photo).



**Frequent Qualifiers**
PID | Label | Use Case
-- | -- | --
P580 | Start time | When a role/event began.
P582 | End time | When a role/event ended.
P805 | Statement subject | Clarifies the focus of a statement.
P585 | Point in time | Specific date for a statement.
P459 | Determination method | How a value was determined (e.g., "census").
P518 | Applies to part | Specific part of an item (e.g., "engine of a car").

**Example Statements**
Subject (QID) | Property (PID) | Value (QID or Literal) | Qualifiers
-- | -- | -- | --
Q90 (Paris) | P31 (instance of) | Q515 (city) | None
Q90 (Paris) | P1082 (population) | 2.2 million | P585 (point in time) → 2023
Q1339 (Einstein) | P106 (occupation) | Q901 (scientist) | None
Q1339 (Einstein) | P569 (date of birth) | 1879-03-14 | None
Q185441 (Mona Lisa) | P170 (creator) | Q5597 (Leonardo da Vinci) | None






For more properties check out [Property Explorer](https://prop-explorer.toolforge.org/)

For more Wikidata tools check out [Tools](https://www.wikidata.org/wiki/Wikidata:Tools)

# SPARQL Service
## Documentation
- [Documentation](Documentation)
## Examples
- [Examples](Examples)

# REST API Service
**1. Exploring the Wikidata API for Data Retrieval**

Wikidata provides a **RESTful API** for programmatic access to its data. 
The API allows you to:
- Retrieve information about items, properties, and statements.
- Search for entities by label or description.
- Fetch data in JSON format for easy integration into your application.

**Key Endpoints**
Endpoint | Description
-- | --
https://www.wikidata.org/w/api.php | Base URL for all API requests.
action=wbgetentities | Fetch detailed information about one or more entities (items/properties).
action=query | Search for entities by label or description.
action=wbsearchentities | Search for entities using a search term.


**Example:** Fetching Data for "Paris" (Q90)

```bash
https://www.wikidata.org/w/api.php?action=wbgetentities&ids=Q90&format=json
```

**Parameters:**
- ids: The QID of the item (e.g., Q90).

- format: Output format (e.g., json).

**Response:**
- Includes labels, descriptions, aliases, and statements for the item.

**Example:** Searching for "Albert Einstein"

```bash
https://www.wikidata.org/w/api.php?action=wbsearchentities&search=Albert%20Einstein&language=en&format=json
```
**Parameters:**

- search: The search term.

- language: Language for labels and descriptions (e.g., en for English).

**Response:**

- Returns a list of matching entities with their QIDs, labels, and descriptions.

### API Documentation

- For API Documentation check out this [link](https://www.wikidata.org/w/api.php)