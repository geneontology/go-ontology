---
id: obo:go/releases/2026-12-18go.owl-statistics
ontologies:
- id: go
  version: obo:go/releases/2026-12-18go.owl
was_generated_by:
  started_at_time: '2026-12-18T05:45:36.886313'
  was_associated_with: OAK
  acted_on_behalf_of: root
partitions:
  biological_process:
    id: biological_process
    class_count: 30933
    deprecated_class_count: 7215
    non_deprecated_class_count: 23718
    class_count_with_text_definitions: 30933
    class_count_without_text_definitions: 0
    edge_count_by_predicate:
      rdfs:subClassOf:
        facet: rdfs:subClassOf
        filtered_count: 39946
      RO:0002211:
        facet: RO:0002211
        filtered_count: 2865
      BFO:0000050:
        facet: BFO:0000050
        filtered_count: 4433
      BFO:0000051:
        facet: BFO:0000051
        filtered_count: 311
      RO:0002212:
        facet: RO:0002212
        filtered_count: 2532
      RO:0002213:
        facet: RO:0002213
        filtered_count: 2548
      BFO:0000066:
        facet: BFO:0000066
        filtered_count: 140
      RO:0002092:
        facet: RO:0002092
        filtered_count: 13
      RO:0002093:
        facet: RO:0002093
        filtered_count: 1
    distinct_synonym_count: 93723
    synonym_statement_count: 94513
    change_summary:
      EdgeCreation: 940
      RemoveNodeFromSubset: 30
      NodeTextDefinitionChange: 487
      NodeRename: 364
      NodeUnobsoletion: 305
      NodeDeletion: 48
      EdgeDeletion: 302
      RemoveMapping: 84
      RemoveSynonym: 182
      NewSynonym: 166
      AddNodeToSubset: 24
      MappingCreation: 54
      NodeObsoletion: 1
      All_Obsoletion: 1
      All_Synonym: 348
    edge_count: 52789
  molecular_function:
    id: molecular_function
    class_count: 12924
    deprecated_class_count: 2854
    non_deprecated_class_count: 10070
    class_count_with_text_definitions: 12924
    class_count_without_text_definitions: 0
    edge_count_by_predicate:
      rdfs:subClassOf:
        facet: rdfs:subClassOf
        filtered_count: 12323
      BFO:0000050:
        facet: BFO:0000050
        filtered_count: 801
      RO:0002212:
        facet: RO:0002212
        filtered_count: 80
      RO:0002213:
        facet: RO:0002213
        filtered_count: 65
      BFO:0000051:
        facet: BFO:0000051
        filtered_count: 239
      BFO:0000066:
        facet: BFO:0000066
        filtered_count: 36
      RO:0002211:
        facet: RO:0002211
        filtered_count: 49
    distinct_synonym_count: 28856
    synonym_statement_count: 30022
    change_summary:
      MappingCreation: 6775
      NodeTextDefinitionChange: 193
      EdgeCreation: 118
      NodeRename: 107
      NodeUnobsoletion: 38
      EdgeDeletion: 183
      RemoveMapping: 237
      RemoveSynonym: 148
      NodeDeletion: 69
      NewSynonym: 62
      NodeObsoletionWithDirectReplacement: 1
      RemoveNodeFromSubset: 1
      All_Obsoletion: 1
      All_Synonym: 210
    edge_count: 13593
  cellular_component:
    id: cellular_component
    class_count: 4613
    deprecated_class_count: 526
    non_deprecated_class_count: 4087
    class_count_with_text_definitions: 4613
    class_count_without_text_definitions: 0
    edge_count_by_predicate:
      rdfs:subClassOf:
        facet: rdfs:subClassOf
        filtered_count: 4706
      BFO:0000050:
        facet: BFO:0000050
        filtered_count: 1804
      BFO:0000051:
        facet: BFO:0000051
        filtered_count: 181
    distinct_synonym_count: 5150
    synonym_statement_count: 5349
    change_summary:
      NodeTextDefinitionChange: 33
      EdgeDeletion: 28
      EdgeCreation: 16
      RemoveSynonym: 12
      NodeRename: 9
      NodeUnobsoletion: 3
      NewSynonym: 6
      NodeDeletion: 13
      RemoveNodeFromSubset: 1
      RemoveMapping: 2
      MappingCreation: 2
      All_Obsoletion: 0
      All_Synonym: 18
    edge_count: 6691
  external:
    id: external
    class_count: 0
    deprecated_class_count: 0
    non_deprecated_class_count: 0
    class_count_with_text_definitions: 0
    class_count_without_text_definitions: 0
    edge_count_by_predicate:
      rdfs:subPropertyOf:
        facet: rdfs:subPropertyOf
        filtered_count: 3
      owl:inverseOf:
        facet: owl:inverseOf
        filtered_count: 1
    distinct_synonym_count: 0
    synonym_statement_count: 0
    edge_count: 4
---

# Status and change summary since last release for go.obo

## biological process

- terms: {{ page.partitions.biological_process.class_count }}
  - active: {{ page.partitions.biological_process.non_deprecated_class_count }}
  - obsolete: {{ page.partitions.biological_process.deprecated_class_count }}
- relations: {{ page.partitions.biological_process.edge_count }}
- since last release:
  - terms:
    - added: {{ page.partitions.biological_process.change_summary.NodeDeletion }}
    - obsoleted: {{ page.partitions.biological_process.change_summary.NodeUnobsoletion }}
    - missing: {{ page.partitions.biological_process.change_summary.ClassCreation }}
  - relations:
    - added: {{ page.partitions.biological_process.change_summary.EdgeDeletion }}
    - removed: {{ page.partitions.biological_process.change_summary.EdgeCreation }}

## molecular function

- terms: {{ page.partitions.molecular_function.class_count }}
  - active: {{ page.partitions.molecular_function.non_deprecated_class_count }}
  - obsolete: {{ page.partitions.molecular_function.deprecated_class_count }}
- relations: {{ page.partitions.molecular_function.edge_count }}
- since last release:
  - terms:
    - added: {{ page.partitions.molecular_function.change_summary.NodeDeletion }}
    - obsoleted: {{ page.partitions.molecular_function.change_summary.NodeUnobsoletion }}
    - missing: {{ page.partitions.molecular_function.change_summary.ClassCreation }}
  - relations:
    - added: {{ page.partitions.molecular_function.change_summary.EdgeDeletion }}
    - removed: {{ page.partitions.molecular_function.change_summary.EdgeCreation }}

## cellular component

- terms: {{ page.partitions.cellular_component.class_count }}
  - active: {{ page.partitions.cellular_component.non_deprecated_class_count }}
  - obsolete: {{ page.partitions.cellular_component.deprecated_class_count }}
- relations: {{ page.partitions.cellular_component.edge_count }}
- since last release:
  - terms:
    - added: {{ page.partitions.cellular_component.change_summary.NodeDeletion }}
    - obsoleted: {{ page.partitions.cellular_component.change_summary.NodeUnobsoletion }}
    - missing: {{ page.partitions.cellular_component.change_summary.ClassCreation }}
  - relations:
    - added: {{ page.partitions.cellular_component.change_summary.EdgeDeletion }}
    - removed: {{ page.partitions.cellular_component.change_summary.EdgeCreation }}
