# ACoLi dicts for Berber languages

## TL/DR

Run `make` to retrieve relevant OntoLex dictionaries from ACoLi dicts under `rdf/`.

## Retrieval

- Run `make` to retrieve relevant OntoLex dictionaries from ACoLi dicts under `rdf/`. As only PanLex supports data for Berber languages, we operate with the PanLex conversion, only.

- Use `dict.tsv` to initialize retrieval by selecting relevant TSV dictionaries. We only return the sources for these.

- We return the original PanLex OntoLex conversion, but we retrieve it from the numerical IDs embedded in the URIs of lexical entries. The `make rdf` target is specific to the PanLex conversion.

- Eventually, not all retrieved datasets may contain relevant information. For some, it will just be language metadata or regional spellings of proper names rather than productive lexemes of the language.

## PanLex TSV format (ACoLi Dicts)

Note that the ACoLi Dictionary Graph is not properly hosted yet. In particular, the RDF dump is not indexed for languages. We thus use the TIAD-TSV export (indexed for source language[s]) to identify the PanLex id, and then use it to retrieve the OntoLex conversion.

Mapping to OntoLex from the TIAD-TSV export in accordance to the PanLex data structures reported by https://aclanthology.org/2020.lrec-1.401/. That means that the data is potentially lossy in comparison to a direct conversion. 


| TSV column             | example (`kab`) | property path from lexical entry | rdfs:Class |
| ---------------------- | --------------- | --------------------------------------- | ---------- |
| SOURCE_WRITTEN_REP     | `"Ṭuklu"@kab`   | ontolex:lexicalForm/ontolex:writtenRep  | (Literal)  |
| SOURCE_LEXICAL_ENTRY   | `https://panlex.org/snapshot/panlex-20191001-csv/6898#113615767` | | ontolex:LexicalEntry |
| SOURCE_SENSE  		 | (empty) |||
| TRANSLATION (CONCEPT)  | (empty) |||
| TARGET_SENSE           | (empty) |||
| TARGET_LEXICAL_ENTRY   | `https://panlex.org/snapshot/panlex-20191001-csv/6898#113615918` | vartrans:translatableAs | ontolex:LexicalEntry |
| TARGET_POS             | (empty) |||
| TARGET_WRITTEN_REP     | `Tokelau"@rof` | vartrans:translatableAs/ontolex:lexicalForm/ontolex:writtenRep | (Literal) |

> Note that in the ACoLi data, TARGET_POS and TARGET_WRITTEN_REP have been swapped in comparison to the original TIAD TSV format.

## Known Issues

Resource identification from TSV files imposes a directional filter. We only identify PanLex dictionaries that where the language under consideration occurs as a **source language**. Dictionaries where it is the target language are skipped. As some ACoLi dicts data originates from multilingual sources, the order may be lexicographic (for language IDs) rather than directional.
