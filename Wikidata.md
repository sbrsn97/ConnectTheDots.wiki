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

For more properties check out [Property Explorer](https://prop-explorer.toolforge.org/)

For more Wikidata tools check out [Tools](https://www.wikidata.org/wiki/Wikidata:Tools)

# SPARQL Service
## Documentation
- [Documentation](Documentation)
## Examples
- [Examples](Examples)