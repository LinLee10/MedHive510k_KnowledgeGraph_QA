<h1 align="center">MedHive FDA 510k Medical Device Knowledge Graph QA</h1>

<p align="center">
  <b>Domain</b> FDA 510k medical devices • <b>Stack</b> Python NLP Neo4j PyKEEN • <b>Goal</b> question answering over device filings
</p>

## Overview

This project turns FDA 510k medical device submissions into a queryable knowledge graph for downstream question answering.

Starting from raw 510k PDFs, the pipeline

* parses each filing into page level text  
* extracts key device fields and indications for use  
* converts them into subject predicate object triples aligned to a custom device ontology  
* loads a Neo4j knowledge graph of submissions, devices, predicates, manufacturers and indications  
* uses knowledge graph embeddings to propose SAMEAS links across filings  

The graph is designed so that a clinician or analyst can ask questions like

* which prior devices are predicates for this monitor  
* which submissions share a product code or indication pattern  
* which manufacturers have multiple related devices in this product space  

and retrieve nodes, relations and the text snippets that support each edge.

## Data and ontology

The project currently focuses on a small set of benchmark filings

* K101995  
* K060065  
* K072295  
* K082268  
* K094012  

Raw PDFs live under `data/raw_pdfs`.  

All triples follow a simple core schema

* `subject` and `object` tokens encode both type and identifier  
  * examples `Submission:K101995`, `Device:Capnostream20p`, `Applicant:Oridion Capnography Inc`  
* `predicate` is a relation such as `hasTradeName`, `hasApplicant`, `hasProductCode`, `hasRegulation`, `hasIndication`  
* each row also stores
  * `source_documents`  which PDF the fact came from  
  * `intext_evidence`  page or cue description  
  * `creation_timestamp` and `last_updated_timestamp`  

The ontology file `510k_Ontology.txt` lists the main node types and relations used in the graph, for example `MedicalDevice`, `PredicateDevice`, `Submission`, `Applicant`, `Indication`, and relations such as `concernsDevice`, `hasPredicate`, `hasApplicant`, `hasProductCode`, `hasRegulationNumber`.

## Pipeline at a glance

The Python pipeline is split into clear stages.

### 1 PDF to text and page splitting

Under `ingest`  

* `pdf_to_text.py` converts a single 510k PDF into a plain text file using pdfminer  
* `split_text_by_page.py` turns that text into one file per page under `data/texts`  

These scripts make the filings easier to search line by line.

### 2 Cue harvesting and field extraction

Under `ingest`  

* `harvest_cues.py` and `harvest_cues_generic.py` scan page text for regular expression patterns  
  * k number  
  * trade or device name  
  * applicant or manufacturer block  
  * common name  
  * product code  
  * regulation number  
  * device class and related metadata  
* `extract_ifu.py` finds the “indications for use” section and writes it to `data/extracts`  
* `make_device_notes.py` combines these cues into concise notes per device  

This produces markdown files in `data/extracts` that hold the key fields and evidence lines for each K number.

### 3 Triple construction

Under `kg` and `ingest`  

* `make_triples_from_pages.py` reads page level cues and IFU text and writes CSV triple files to `data/triples`  
* enriched versions such as `K101995_triples_enriched.csv` include full provenance columns  

A typical triple file has columns

* `subject`, `predicate`, `object`  
* `source_documents`, `intext_evidence`  
* `creation_timestamp`, `last_updated_timestamp`  

These CSVs are the main bridge between unstructured filings and the knowledge graph.

### 4 Neo4j graph import and inspection

Under `neo4j`  

* `import_triples.py` connects to Neo4j and imports one or more triple CSVs  
  * normalizes labels to a small set of node types  
  * creates nodes keyed by a `uri` property  
  * creates relationships with attached provenance properties  

* `kg_status.py` and `inspect_nodes_simple.py` report  
  * node counts by label  
  * relationship counts by type  
  * current SAMEAS relationship count  

* other scripts like `inspect_predicate_devices.py` and `inspect_sameas.py` help debug predicate chains and SAMEAS clusters.

All Neo4j scripts rely on a `.env` file in the project root with variables

* `NEO4J_URI`  
* `NEO4J_USER`  
* `NEO4J_PASSWORD`  

## Knowledge graph embeddings and SAMEAS links

Submissions often describe closely related devices across different K numbers. To help discover likely duplicates or strong matches, the project uses knowledge graph embeddings.

Under `neo4j`

* `kge_merge.py` exports triples for a pair of K number subgraphs from Neo4j  
* trains a TransE model with PyKEEN on the combined triples  
* computes similarity between entity embeddings across the two subgraphs  
* writes candidate SAMEAS pairs to `data/kge` for manual review  

Companion scripts such as `apply_kge_sameas.py` read these candidates back in and create `SAMEAS` relationships in Neo4j for high confidence pairs. Further inspection scripts check the resulting clusters.

## Example queries

Once triples are imported into Neo4j, typical Cypher query patterns include

* list all devices and applicants in the graph  
* show the predicate chain for a given submission  
* find all submissions that share a product code or regulation number  
* retrieve indications for use text for a given device  

The `nlc/demo_answers.md` file contains sample answers for demo questions, tying Cypher query results back to human readable summaries.

## Repository layout

At the top level of this project

* `data`  PDFs, intermediate text, extracts, triples and KGE candidates  
* `ingest`  scripts to go from 510k PDFs to cleaned text and cue files  
* `kg`  triple building logic from cues and IFU text  
* `neo4j`  graph import, inspection, and KGE based SAMEAS tools  
* `nlc`  sample question answering outputs  
* `510k_Ontology.txt`  ontology of node types and relations  
* `device_notes.md`  hand checked notes for one benchmark device  

## Getting started

1. Create and activate a Python environment with packages for  
   * text processing and PDF parsing  
   * Neo4j driver and python dotenv  
   * pykeen and its dependencies  

2. Place FDA 510k PDFs under `data/raw_pdfs` or reuse the existing examples.

3. Run the ingest scripts in order  
   * convert PDF to text  
   * split text into pages  
   * harvest cues and IFU text  
   * build triple CSVs under `data/triples`  

4. Configure a Neo4j instance and create a `.env` file with `NEO4J_URI`, `NEO4J_USER`, `NEO4J_PASSWORD`.

5. Use `neo4j/import_triples.py` to load triples into the graph, then run the inspection scripts to view node and relation counts.

6. Run `neo4j/kge_merge.py` and `neo4j/apply_kge_sameas.py` for selected K number pairs if you want KGE based SAMEAS suggestions.

This repository demonstrates a full path from regulatory PDFs to a knowledge graph that supports Cypher based question answering and KGE assisted entity alignment for medical device submissions.
