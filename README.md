## DBpedia Ontology · Independent study guide

[Explore DBpedia Ontology in WebVOWL](https://webvowl.thompsonaxiomata.com/#dbpedia-official) · [Teaching example in WebVOWL](https://webvowl.thompsonaxiomata.com/#dbpedia-example) · [Explore the Atlas record](https://thompsonaxiomata.com/atlas/record/dbpedia/) · [Publisher resource](https://www.dbpedia.org/resources/ontology/)

Snapshot · 2026-09-15 · DBpedia contributors. Ontology tracker OWL snapshot. Instance data is outside this view. [Publisher source](https://raw.githubusercontent.com/dbpedia/ontology-tracker/master/databus/dbpedia/ontology/dbo-snapshots/dbo-snapshots.owl)

Explore the classes and properties behind extracted resources. The linked repository tracks proposed ontology changes.

```mermaid
flowchart LR
    A["City resource"] -->|"has country"| B["Country resource"]
    B -->|"has capital"| C["Capital resource"]
```

*Illustrative relationships in plain language. Consult the publisher for formal definitions and reuse terms.*

This Thompson Axiomata fork follows [dbpedia/ontology-tracker](https://github.com/dbpedia/ontology-tracker) at [`32f457a42b`](https://github.com/dbpedia/ontology-tracker/commit/32f457a42b910e39ef087b26f1664bd8d507518b). The diagram and links are independent additions by [Thompson Axiomata](https://thompsonaxiomata.com/atlas/).

---

# DBpedia Ontology Issue tracker

[![Build Status](https://travis-ci.org/dbpedia/ontology-tracker.svg?branch=master)](https://travis-ci.org/dbpedia/ontology-tracker)

 This repository is used as an issue tracker (https://github.com/dbpedia/ontology-tracker/issues) for modification requests in the DBpedia Ontology and also will be updated with new snapshots of the DBpedia ontology (~every 30 minutes if changes occured).


