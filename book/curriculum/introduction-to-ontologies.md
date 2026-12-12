# Introduction to ontologies

:::{admonition} Learning objectives
:class: note

By the end of this chapter, you will be able to:

- Explain how an ontology makes the meaning of research data explicit.
- Compare ontologies with controlled vocabularies, taxonomies and thesauri for a research task.
- Explain how the Web Ontology Language (OWL) helps different applications read the same ontology and use it to draw conclusions about data.
- Explain how OWL reasoning handles missing information and identifiers that may refer to the same thing.
:::

## What are ontologies for?

Making the meaning of data explicit can help researchers describe, publish, find, integrate and reuse it. This includes recording domain knowledge independently of individual applications: what the data represents and how the things it describes relate to each other. 

In this training, we use the following definition: “*An ontology is a formal, explicit specification of a shared conceptualisation*”. {cite}`studer1998knowledge` A *conceptualisation* is a model of the things and relationships relevant to a domain, or area of interest. *Shared* means agreed by a community. The terms and assumptions are stated explicitly, in a formal language that applications can interpret.

When researchers describe their data with an ontology, others can inspect the model's assumptions and assess whether the data fits their own work. Shared definitions also let researchers interpret data consistently across projects. This supports standardisation and interoperability, the “I” in [FAIR](https://www.gofair.foundation/fair-principles): Findable, Accessible, Interoperable and Reusable data. {cite}`wilkinson2016fair`

Models from different fields can be connected by identifying concepts they share or by stating how distinct concepts relate. These links help researchers investigate questions that span multiple disciplines. {cite}`bernerslee2004connectingsciences`

## Related approaches

| Approach | What it provides |
|---|---|
| Glossary | Terms with definitions of the concepts they name |
| Data dictionary | Descriptions of dataset fields, including their meanings, data types and permitted values |
| Controlled vocabulary | Agreed terms or concepts for consistent description and indexing |
| Taxonomy | Concepts organised in a hierarchy of broader and narrower categories |
| Thesaurus | Hierarchical and associative relationships between concepts, with preferred and alternative labels |
| Ontology | Classes (kinds of things), properties (attributes and relationships), and formal statements describing them |

These approaches are not mutually exclusive. For example, taxonomies and thesauri are forms of controlled vocabulary. {cite}`isaac2009skosprimer` And an ontology typically organises its classes in a taxonomic hierarchy. {cite}`noy2001ontology,w3c2012owl2primer`

SKOS (Simple Knowledge Organization System) is a W3C standard for publishing controlled vocabularies, taxonomies and thesauri as Linked Data. It lets you label concepts and link them as broader, narrower or related for consistent description and search. For example, a SKOS thesaurus can place *car* under *vehicle* and link *car* and *engine* as related concepts. In OWL, declaring *Car* a subclass of *Vehicle* lets an application infer that anything recorded as a car is also a vehicle.

The appropriate level of modelling depends on the research task. A data dictionary may be enough to explain the fields in a dataset. A controlled vocabulary can help researchers use the same material terms across inventories. An ontology is useful when researchers need a shared model of what their data describes, how those things relate and what can be inferred. Its benefits need to justify the work of agreeing on, documenting and maintaining the model. {cite}`noy2001ontology,w3c2017dwbp`

An ontology and a controlled vocabulary often work together. An OWL ontology can define a relationship called “has material”. A SKOS vocabulary can provide a concept such as *steel*. A record about a component can then use “has material” to link that component to the concept for steel. [SKOS and OWL](https://www.w3.org/TR/skos-reference/#L1045) 

## Why OWL?

Ontologies can be represented in different ways. This training uses OWL 2, an open standard from the World Wide Web Consortium (W3C) for representing ontologies on the Web. The W3C first standardised OWL in 2004 and published OWL 2 in 2009. Researchers and organisations have used OWL to develop and share ontologies across many fields, including the life sciences, healthcare, engineering, finance and cultural heritage.

OWL gives applications a shared language for exchanging and interpreting ontologies. Applications can use an OWL ontology to infer additional facts and check for logical inconsistencies. {cite}`w3c2012owl2primer` The W3C working group chose OWL as the short name for the Web Ontology Language by rearranging its initials, WOL. In the *Winnie-the-Pooh* stories, Owl spells his own name WOL. [W3C FAQ](https://www.w3.org/press-releases/2003/owl/)

OWL builds on RDF, the Resource Description Framework, which is also an open W3C standard and expresses information as statements about things and their relationships. Every OWL 2 ontology has a standard RDF representation, so the model can be shared and queried with the same technologies as the data. {cite}`w3c2012owl2overview`

(running-example)=
## The bicycle example

Imagine an engineering team studying how much bicycle frames flex under load. To select steel and aluminium frames for testing, the team looks through inventories kept by several labs. We will use a few fictional inventory records to follow that selection step throughout the training.

B001 is our fictional blue cargo bicycle, or *bakfiets* in Dutch. It has two wheels, a cargo box and a steel frame (F001). Cargo bicycles are designed to carry goods or passengers as well as the rider.

![B001, a blue two-wheeled cargo bicycle with a cargo box in front of the rider.](../figures/b001-cargo-bicycle.svg)

To answer “Which bicycles have a frame recorded as steel?”, the team needs to know which frame each bicycle has and what material is recorded for that frame. An ontology gives the labs a shared way to describe bicycles, frames and the relationships between them. We record material names as text to keep the model simple.

We can describe B001 as a bicycle and F001 as a frame. In the ontology, Bicycle and Frame are *classes* that represent these kinds of things. The property “has component” links B001 to F001. If the ontology says that every bicycle is a vehicle, an application can infer that B001 is also a vehicle. {cite}`w3c2012owl2primer`

## Open-world assumption and identity

The inference about B001 is an example of *OWL reasoning*. An application uses the ontology and the recorded data together to draw a conclusion. {cite}`w3c2012owl2primer`

### Working with incomplete information

We know from the bicycle example that F001 is made of steel. Suppose one lab’s inventory lists the frame without recording its material. Under OWL’s *open-world assumption*, a statement can be true even if it is missing from the available data. For an application using only that inventory, the frame’s material remains unknown. It could be recorded elsewhere, for example in another lab’s inventory. {cite}`w3c2012owl2primer` [Distributed descriptions in OWL](https://www.w3.org/TR/owl-guide/#StructureOfOntologies)

### Linking different identifiers

Suppose one lab lists a bicycle as B001 and another lists a bicycle as C17. The identifiers alone leave open whether the labs recorded one bicycle or two. OWL does not make the *unique name assumption*. When the ontology and records establish that both identifiers refer to the same bicycle, an application can use the information recorded under either identifier. {cite}`w3c2012owl2primer`

Links to the relevant [W3C standards and guides](../references.md) are collected on the References page.
