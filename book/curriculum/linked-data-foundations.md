(linked-data-foundations)=
# Linked Data Foundations

:::{admonition} Learning objectives
:class: note

By the end of this chapter, you will be able to:

- Explain how Linked Data connects research data across datasets and applications.
- Identify the subject, predicate and object of an RDF statement and explain what it records.
- Interpret a simple Turtle example by expanding prefixed names to full IRIs and identifying literal values.
- Explain which statements a basic SPARQL query matches and why it returns its result.
- Explain the requirement expressed by a simple SHACL shape and whether an example graph meets it.
- Describe what is needed to publish RDF as Linked Data.
- Explain how Linked Data can support FAIR research data.
:::

## What is Linked Data?

*Linked Data* is an approach to publishing structured data on the Web so that people and applications can find related information by following links. 

Sir Tim Berners-Lee, who invented the World Wide Web, set out four Linked Data principles in 2006. [Linked Data design note](https://www.w3.org/DesignIssues/LinkedData.html)

1. Use Web identifiers to name things.
2. Use HTTP or HTTPS identifiers that people and applications can look up.
3. When an identifier is looked up, provide useful descriptions using the Resource Description Framework (RDF).
4. Include links to other identifiers, so related information can be discovered.

Linked Data can be access-controlled. *Linked Open Data* is openly accessible under an open licence.

In his 2009 TED talk, Berners-Lee makes the case for publishing and linking open data on the Web, with examples ranging from drug discovery to collaborative mapping. [*The next web*](https://www.ted.com/talks/tim_berners_lee_the_next_web)

## RDF: the data model for Linked Data

Linked Data uses RDF, a W3C standard data model, to express descriptions and links as statements about *resources* such as people, objects, documents or concepts. Each statement is a *triple* with a *subject* (what is described), a *predicate* (the property or relationship) and an *object* (what it relates to, or a value). [RDF Primer](https://www.w3.org/TR/rdf11-primer/)

In the {ref}`bicycle inventory <running-example>`, B001 is the bicycle and F001 its frame:

| Subject | Predicate | Object |
|---|---|---|
| B001 | has component | F001 |
| B001 | has colour | “blue” |
| F001 | has material | “steel” |

RDF uses *IRIs* (Internationalized Resource Identifiers) to name resources. The same IRI identifies the same resource wherever it appears. `B001` and `F001` are local inventory codes. Another lab could use `B001` for a different bicycle. To identify our bicycle and its frame across datasets, we add each code to the project's Web address for identifiers. We use `https://w3id.org/bicycle-ontology/id/B001` for the bicycle and `https://w3id.org/bicycle-ontology/id/F001` for its frame. Properties and classes have IRIs too. [RDF IRIs](https://www.w3.org/TR/rdf11-concepts/#section-IRIs)

## From statements to knowledge graphs

A *knowledge graph* represents things and their relationships in a graph data model. [Hogan et al., *Knowledge Graphs*](https://www.aidanhogan.com/docs/knowledge-graphs-computing-surveys.pdf) This course focuses on knowledge graphs that use RDF and follow Linked Data principles.

An *RDF graph* is a set of triples. The diagram adds three statements to those in the table: B001 is a Bicycle, F001 is a Frame, and every Bicycle is a Vehicle. The boxes are *nodes* labelled with short resource names. Each arrow points from the subject to the object, and its label names the predicate.

<div role="img" aria-label="B001 has component F001 and has colour blue. F001 has material steel. B001 has type Bicycle and F001 has type Frame. Bicycle is a subclass of Vehicle.">

```mermaid
---
name: bicycle-rdf-graph
align: center
caption: Six RDF statements. In this course, we draw classes in square-cornered boxes and instances in rounded boxes.
---
%%{init: {"theme": "base", "themeVariables": {"darkMode": false, "background": "#ffffff", "lineColor": "#44546a", "textColor": "#182c3e", "primaryTextColor": "#182c3e", "edgeLabelBackground": "#ffffff"}, "themeCSS": "& { background-color: #ffffff !important; } .edgeLabel, .edgeLabel p { color: #182c3e !important; }"}}%%
block-beta
    columns 4
    Vehicle["Vehicle"] space:3
    space:4
    Bicycle["Bicycle"] space:2 Frame["Frame"]
    space:4
    B001(["<b>B001</b><br/>has colour: &quot;blue&quot;"]) space:2 F001(["<b>F001</b><br/>has material: &quot;steel&quot;"])

    Bicycle -- "subclass of" --> Vehicle
    B001 -- "type" --> Bicycle
    F001 -- "type" --> Frame
    B001 -- "has component" --> F001

    classDef resource fill:#edf3fb,stroke:#406b92,color:#182c3e,stroke-width:2px
    classDef instance fill:#e8f4ee,stroke:#36705a,color:#183c2d,stroke-width:2px
    class Vehicle,Bicycle,Frame resource
    class B001,F001 instance
```

</div>

To keep the diagram compact, we write the colour and material statements inside the boxes for B001 and F001. In “B001 has colour blue”, “blue” is a text *literal* in the object position of the triple. A literal's *datatype* tells applications how to interpret its written form, for example as text, a number or a date. [RDF literals](https://www.w3.org/TR/rdf11-concepts/#section-Graph-Literal)

Bicycle is a *class* representing a kind of thing. B001 is a particular bicycle, an *instance* of that class. The *type* arrow from B001 to Bicycle records this membership. [RDF types](https://www.w3.org/TR/rdf-schema/#ch_type)

RDF Schema (RDFS) provides terms for describing classes and properties in RDF. One of these is *subclass of*, which OWL also uses when an ontology is expressed in RDF. Since Bicycle is a subclass of Vehicle, every instance of Bicycle is also an instance of Vehicle, including B001. [RDF subclasses](https://www.w3.org/TR/rdf-schema/#ch_subclassof), [OWL 2 mapping to RDF](https://www.w3.org/TR/owl2-mapping-to-rdf/)

In the diagram, “Bicycle is a subclass of Vehicle” comes from the ontology. The five statements about B001 and F001 are *instance data*. They use classes and properties from the ontology, such as Bicycle, Frame and “has component”. RDF can express both the ontology and the instance data. [Ontology terms in RDF](https://www.w3.org/TR/rdf11-primer/#section-vocabulary)

RDF is *flexible*: researchers can extend a graph with new properties and relationships as research needs develop. [RDF data model](https://www.w3.org/RDF/)

Using the same IRI for the same resource connects descriptions across datasets, even when their structures differ. For example, one dataset can link B001 to F001 while another records F001's material. When both datasets use `https://w3id.org/bicycle-ontology/id/F001`, their statements connect at the same node in the combined graph. If the second dataset uses `http://w3id.org/bicycle-ontology/id/F001`, the graph has two nodes for the same frame. A query that follows B001's link can then miss the material, even if a browser follows a redirect between the two addresses. [Combining RDF graphs](https://www.w3.org/TR/rdf11-concepts/#managing-graphs), [IRI comparison](https://www.w3.org/TR/rdf11-concepts/#section-IRIs), [SPARQL matching](https://www.w3.org/TR/sparql11-query/#BGPsparql)

## The data-centric approach

An inventory application and an analysis application can reuse the same bicycle data and the statement that Bicycle is a subclass of Vehicle. This is a *data-centric approach*: recording domain knowledge in shared data and ontologies so applications can use the same definitions. Managing the data and definitions separately from application code can reduce repeated work to prepare data and maintain its definitions. [Data-Centric Manifesto](https://datacentricmanifesto.org/principles/), [Sharing data and domain models](https://www.w3.org/TR/sw-oosd-primer/)

## Serialisation: Turtle and other formats

*Serialisation* represents an RDF graph in a format for storage or exchange. Turtle, JSON-LD, RDF/XML and N-Triples can express the same graph with different syntax. We use *Turtle* for the course examples because it is a compact, readable text format. [RDF serialisation formats](https://www.w3.org/TR/rdf11-primer/#section-graph-syntax), [Turtle specification](https://www.w3.org/TR/turtle/)

Here are the six triples from the bicycle diagram in Turtle.

```turtle
@prefix def: <https://w3id.org/bicycle-ontology/def/> .
@prefix id: <https://w3id.org/bicycle-ontology/id/> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .

id:B001 a def:Bicycle ;
    def:hasComponent id:F001 ;
    def:hasColour "blue"@en .

id:F001 a def:Frame ;
    def:hasMaterial "steel"@en .

def:Bicycle rdfs:subClassOf def:Vehicle .
```

Turtle uses *prefixes* to shorten IRIs that share the same beginning. The `@prefix` declarations at the top assign a short label to each shared beginning. To expand a *prefixed name*, replace the prefix and its colon with the IRI in the declaration. For example, `id:B001` expands to `https://w3id.org/bicycle-ontology/id/B001`, and `def:Bicycle` expands to `https://w3id.org/bicycle-ontology/def/Bicycle`. Here we use `id:` for individuals, `def:` for classes and properties, and `rdfs:` for RDF Schema terms. [Turtle IRIs](https://www.w3.org/TR/turtle/#sec-iri)

Read `id:B001 a def:Bicycle` as “B001 is a Bicycle”. In Turtle, `a` stands for the predicate `rdf:type`, shown as the *type* arrow in the diagram. A semicolon carries the subject forward to the next predicate and object, so the first group contains three triples about B001. A full stop ends the group. The next group describes F001, and the final triple records the subclass relationship. The same triples describe the same graph in any order. [Turtle predicate lists](https://www.w3.org/TR/turtle/#predicate-lists)

The colour and material names carry the English *language tag*, written `@en` in Turtle. Turtle syntax also distinguishes numbers from text. If we recorded B001's wheel count, `2` would represent an integer that applications can use in calculations. The quoted form `"2"` represents text. [Turtle literals](https://www.w3.org/TR/turtle/#sec-literals)

(sparql-basics)=
## Query RDF with SPARQL

*SPARQL* is a query language for RDF, whether loaded locally or made available through a service. A query describes a pattern of statements to match and specifies what information to return. The following query searches the bicycle graph above for bicycles with frames recorded as steel. It needs no reasoning.

`PREFIX` defines the same IRI abbreviation as `@prefix` in Turtle. Names beginning with `?` are variables whose values will be found by matching the patterns:

```sparql
PREFIX def: <https://w3id.org/bicycle-ontology/def/>

SELECT DISTINCT ?bicycle
WHERE {
    ?bicycle a def:Bicycle ;
        def:hasComponent ?frame .
    ?frame a def:Frame ;
        def:hasMaterial "steel"@en .
}
```

The patterns inside `WHERE` use the familiar Turtle forms `a` and `;`. Reusing `?frame` makes the query check the material of the frame linked to the bicycle. `SELECT` chooses the variable to return, and `DISTINCT` returns each matching bicycle once, even if several frames match. The result is `https://w3id.org/bicycle-ontology/id/B001`; the query interface may display an abbreviated name. [SPARQL basic queries](https://www.w3.org/TR/sparql11-query/#WritingSimpleQueries)

The material pattern matches the language-tagged value `"steel"@en`. If another inventory records the same material as `"Steel"@en`, we can write a query that matches both `"steel"@en` and `"Steel"@en`.

(shacl-basics)=
## Validate RDF with SHACL

*SHACL* (Shapes Constraint Language) is a W3C standard for checking whether an RDF graph meets chosen requirements. These requirements are written in RDF as *shapes*. In this example, the bicycle graph above is the *data graph*, and the Turtle block below is the *shapes graph*. A validator uses both graphs and reports whether the data meets the requirements. [SHACL specification](https://www.w3.org/TR/shacl/)

For an inventory review that needs recorded materials, we can require each Frame to have at least one `hasMaterial` value. This *property shape* expresses that requirement. The `sh:` prefix is for SHACL terms. We use `shape:` to write our shape's IRI as `shape:FrameMaterial`.

```turtle
@prefix def: <https://w3id.org/bicycle-ontology/def/> .
@prefix sh: <http://www.w3.org/ns/shacl#> .
@prefix shape: <https://w3id.org/bicycle-ontology/shape/> .

shape:FrameMaterial a sh:PropertyShape ;
    sh:targetClass def:Frame ;
    sh:path def:hasMaterial ;
    sh:minCount 1 .
```

`sh:targetClass` selects Frame instances, `sh:path` names the property to check and `sh:minCount 1` requires at least one recorded value. [Property shapes](https://www.w3.org/TR/shacl/#property-shapes), [minimum count](https://www.w3.org/TR/shacl/#MinCountConstraintComponent)

The bicycle graph conforms because F001 has a recorded material. If that statement were removed, the report would flag F001 for having no `hasMaterial` value.

The data graph can also be an ontology: a shape could check that its classes have labels. SHACL can therefore check chosen requirements for both ontology descriptions and instance data. [Data graphs](https://www.w3.org/TR/shacl/#data-graph)

## Publishing Linked Data

Our Turtle file already expresses RDF. Publishing the graph as Linked Data also involves making its resource IRIs *dereferenceable*: looking one up retrieves a description of what it identifies. A Web page (a *landing page*) provides a readable description for people; RDF provides it for applications. The description of B001 can link to F001, whose description gives the frame's material; links can also lead to other datasets. [Cool URIs](https://www.w3.org/TR/cooluris/#semweb)

Class and property IRIs work the same way: `def:Bicycle` can lead to its label and relationship to Vehicle. New terms need published descriptions, while existing terms keep their exact IRIs, including `http:` in the `rdfs:` namespace, so that the data continues to identify them. [Publishing vocabularies and ontologies](https://www.w3.org/TR/swbp-vocab-pub/#requirements)

*Persistent identifiers (PIDs)* are managed to remain usable when descriptions move to another Web address. {cite}`w3c2017dwbp` For example, [w3id](https://w3id.org/) provides stable IRIs under `https://w3id.org/` that redirect to your published descriptions. When the descriptions move, changing the redirect destinations keeps the IRIs usable.

For new IRIs, HTTPS supports secure access, which depends on maintaining a valid certificate for the publishing domain. [HTTPS requirements](https://www.rfc-editor.org/rfc/rfc9110.html#section-4.3.3)

(triple-stores)=
:::{dropdown} Triple stores and SPARQL endpoints (optional)

The Web server can supply RDF descriptions from static files, such as downloadable Turtle files, or retrieve them from a *triple store*, a database for storing and querying RDF. Researchers can use its query interface; applications can send SPARQL queries over HTTP to its *SPARQL endpoint*. {cite}`w3c2014linkeddata`

Options include [QLever](https://docs.qlever.dev/quickstart/), [Apache Jena Fuseki with TDB](https://jena.apache.org/documentation/fuseki2/fuseki-quick-start.html) and [Eclipse RDF4J Server and Workbench](https://rdf4j.org/documentation/tools/server-workbench/). Follow the chosen application's setup and loading instructions: QLever builds an index from RDF files; Fuseki also offers file uploads.

:::

## How Linked Data can support FAIR

The [FAIR principles](https://www.gofair.foundation/fair-principles) aim to make research data and their descriptions (*metadata*) Findable, Accessible, Interoperable and Reusable. {cite}`wilkinson2016fair`

| FAIR goal | How Linked Data contributes |
|---|---|
| Findable | Identifiers and structured metadata help people and applications discover datasets. |
| Accessible | Looking up Web identifiers retrieves descriptions through HTTP(S). |
| Interoperable | RDF, shared terms and explicit relationships help applications combine and interpret data. |
| Reusable | Linked descriptions can record how data were produced and the conditions for reuse. |

FAIR also involves searchable metadata, clear access conditions and a reuse licence.
