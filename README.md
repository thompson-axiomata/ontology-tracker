## <img src="axiomata/mark.svg" width="26" alt="Thompson Axiomata logo"> DBpedia Ontology · Independent study guide

[Explore DBpedia Ontology in WebVOWL](https://webvowl.thompsonaxiomata.com/#dbpedia-official) · [Teaching example in WebVOWL](https://webvowl.thompsonaxiomata.com/#dbpedia-example) · [Explore the Atlas record](https://thompsonaxiomata.com/atlas/record/dbpedia/) · [Publisher resource](https://www.dbpedia.org/resources/ontology/)

Snapshot · 2026-09-15 · DBpedia contributors. Ontology tracker OWL snapshot. Instance data is outside this view. [Publisher source](https://raw.githubusercontent.com/dbpedia/ontology-tracker/master/databus/dbpedia/ontology/dbo-snapshots/dbo-snapshots.owl)

<a href="axiomata/ontology-map.svg"><img src="axiomata/ontology-map.svg" alt="DBpedia Ontology architecture: agents and places, works and events, nature and technology"></a>

**[Starter kit](axiomata/README.md)**: load it into Oxigraph and run sample queries.

<p align="center"><a href="https://thompson-axiomata.github.io/ontology-tracker/"><img src="https://raw.githubusercontent.com/thompson-axiomata/ontology-tracker/axiomata-docs/webvowl.png" width="860" alt="WebVOWL graph of DBpedia Ontology, 32 of its best-connected classes"></a></p>

| | |
|---|---|
| **Documentation** | [Term reference with embedded WebVOWL](https://thompson-axiomata.github.io/ontology-tracker/) · 790 classes, 3,029 properties |
| **Persistent IRI** | <http://dbpedia.org/ontology/> (publisher namespace) |
| **Thompson Axiomata namespace** | <https://thompsonaxiomata.com/ns/dbpedia> |
| **Atlas record** | <https://thompsonaxiomata.com/atlas/record/dbpedia/> |
| **License** | [CC BY-SA 3.0 (ontology)](https://dbpedia.org/ontology/) |

Explore the classes and properties behind extracted resources. The linked repository tracks proposed ontology changes.

```mermaid
flowchart LR
    A["City resource"] -->|"has country"| B["Country resource"]
    B -->|"has capital"| C["Capital resource"]
```

*Illustrative relationships in plain language. Consult the publisher for formal definitions and reuse terms.*

This Thompson Axiomata fork follows [dbpedia/ontology-tracker](https://github.com/dbpedia/ontology-tracker) at [`32f457a42b`](https://github.com/dbpedia/ontology-tracker/commit/32f457a42b910e39ef087b26f1664bd8d507518b). The diagram and links are independent additions by [Thompson Axiomata](https://thompsonaxiomata.com/atlas/).

<p><img src="https://raw.githubusercontent.com/thompson-axiomata/ontology-tracker/axiomata-docs/resources/brand-mark.svg" width="20" alt=""> Guide by <a href="https://thompsonaxiomata.com/about?utm_source=github&utm_medium=readme&utm_campaign=ontology-tracker">Brent Alexander Thompson</a>, <a href="https://thompsonaxiomata.com/?utm_source=github&utm_medium=readme&utm_campaign=ontology-tracker">Thompson Axiomata LLC</a> · <a href="https://thompsonaxiomata.com/services/ontology-development?utm_source=github&utm_medium=readme&utm_campaign=ontology-tracker">Ontology development</a> · <a href="https://thompsonaxiomata.com/services/permanent-identifiers?utm_source=github&utm_medium=readme&utm_campaign=ontology-tracker">Permanent identifiers</a> · <a href="https://learn.thompsonaxiomata.com/?utm_source=github&utm_medium=readme&utm_campaign=ontology-tracker">Learn</a> · <a href="https://thompsonaxiomata.com/contact?utm_source=github&utm_medium=readme&utm_campaign=ontology-tracker">Book a call</a></p>

---

# DBpedia Ontology Issue tracker

[![Build Status](https://travis-ci.org/dbpedia/ontology-tracker.svg?branch=master)](https://travis-ci.org/dbpedia/ontology-tracker)

 This repository is used as an issue tracker (https://github.com/dbpedia/ontology-tracker/issues) for modification requests in the DBpedia Ontology and also will be updated with new snapshots of the DBpedia ontology (~every 30 minutes if changes occured).
