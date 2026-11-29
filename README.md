# Working with Ontologies

An open training on designing, building and publishing OWL ontologies for researchers. Developed by the [TDCC-NES Ontology Engineers](https://tdcc.nl/nes/ontology-engineers/).

[Read the training](https://tdcc-nes.github.io/ontology-training/). The training is a work in progress.

Built with [TeachBooks](https://teachbooks.io/), using the [TeachBooks template](https://github.com/TeachBooks/template) and [deployment workflow](https://github.com/TeachBooks/deploy-book-workflow).

## Build locally

From the repository root on macOS or Linux, with Python 3.12 or newer:

```sh
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
teachbooks build book
python -m http.server 8000 --directory book/_build/html
```

Open <http://localhost:8000>. Rebuild after editing the source files. To check links, run `jupyter-book build book --builder linkcheck`.

## Ontology documentation

`book/data/bicycle-ontology.ttl` contains the ontology's definitions; the teaching datasets are separate files in `book/data/`. The book build copies the ontology and its generated documentation, `book/data/bicycle-ontology.html`, to the site root. w3id redirects the ontology and term IRIs in the `https://w3id.org/bicycle-ontology/` namespace to the copies under `https://tdcc-nes.github.io/ontology-training/main/`; `scripts/w3id/` holds a copy of the redirect rules.

After editing the ontology, regenerate the HTML with [pyLODE](https://github.com/RDFLib/pyLODE) 3.6.1, then rebuild the book:

```sh
python -m pip install pylode==3.6.1
pylode book/data/bicycle-ontology.ttl -o book/data/bicycle-ontology.html
```

Keep the `bicycle:` prefix for the ontology IRI: pyLODE 3.6.1 stops with an error without it. Use the Turtle file to inspect the full logical class definitions.

## Ontology validation

The current ontology and example files were checked on 19 November 2026 with OWLAPI 4.5.29, HermiT 1.4.3.456 and Protégé's catalog resolver. All 40 checks passed, covering OWL 2 DL compliance, consistency, class satisfiability, local imports, expected inferences and a contradictory wheel-count variation. The steel-frame query and SHACL checks gave their expected results. Earlier validation records are in the Git history.

The installed tools support the RDF 1.1 `rdf:langString` datatype used throughout the course. This extends OWL 2's original 2012 datatype map.

## Contribute

[Open an issue](https://github.com/TDCC-NES/ontology-training/issues) or submit a pull request, following the [Code of Conduct](CODE_OF_CONDUCT.md). Curriculum pages are in `book/curriculum/`; navigation is configured in `book/_toc.yml`. Store images in `book/figures/`, and configure the logo and browser icon in `book/_config.yml`.

For authoring and publishing instructions, see the [TeachBooks manual](https://teachbooks.io/manual/). The original demos and authoring exercises are available in the [TeachBooks template](https://github.com/TeachBooks/template/tree/main/book).

Keep internal working documents in `Utils/`, which is ignored by Git. Shared project helpers and publication configurations belong in `scripts/`.

## Licence

Unless otherwise stated, the training content is licensed under [CC BY 4.0](LICENSE). You may share and adapt it, including commercially, with attribution, a link to the licence and an indication of changes. See [Credits and licence](https://tdcc-nes.github.io/ontology-training/credits.html) for attribution and third-party material.
