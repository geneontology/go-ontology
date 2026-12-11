---
id: obo:go/releases/2026-12-11go.owl-statistics
ontologies:
- id: go
  version: obo:go/releases/2026-12-11go.owl
was_generated_by:
  started_at_time: '2026-12-11T05:48:46.216133'
  was_associated_with: OAK
  acted_on_behalf_of: root
partitions:
  biological_process:
    id: biological_process
    class_count: 30932
    deprecated_class_count: 7196
    non_deprecated_class_count: 23736
    class_count_with_text_definitions: 30932
    class_count_without_text_definitions: 0
    edge_count_by_predicate:
      rdfs:subClassOf:
        facet: rdfs:subClassOf
        filtered_count: 39973
      RO:0002211:
        facet: RO:0002211
        filtered_count: 2865
      BFO:0000050:
        facet: BFO:0000050
        filtered_count: 4436
      BFO:0000051:
        facet: BFO:0000051
        filtered_count: 315
      RO:0002212:
        facet: RO:0002212
        filtered_count: 2532
      RO:0002213:
        facet: RO:0002213
        filtered_count: 2548
      BFO:0000066:
        facet: BFO:0000066
        filtered_count: 136
      RO:0002092:
        facet: RO:0002092
        filtered_count: 13
      RO:0002093:
        facet: RO:0002093
        filtered_count: 1
    distinct_synonym_count: 93720
    synonym_statement_count: 94510
    change_summary:
      NodeDeletion: 47
      EdgeDeletion: 291
      NodeTextDefinitionChange: 470
      NodeUnobsoletion: 286
      EdgeCreation: 899
      NodeRename: 345
      RemoveNodeFromSubset: 30
      RemoveSynonym: 182
      NewSynonym: 166
      RemoveMapping: 81
      MappingCreation: 51
      AddNodeToSubset: 10
      NodeObsoletion: 1
      All_Obsoletion: 1
      All_Synonym: 348
    edge_count: 52819
  molecular_function:
    id: molecular_function
    class_count: 12923
    deprecated_class_count: 2853
    non_deprecated_class_count: 10070
    class_count_with_text_definitions: 12923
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
        filtered_count: 81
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
    distinct_synonym_count: 28854
    synonym_statement_count: 30020
    change_summary:
      MappingCreation: 6774
      NodeTextDefinitionChange: 176
      RemoveSynonym: 146
      NewSynonym: 61
      EdgeCreation: 111
      EdgeDeletion: 177
      NodeRename: 106
      RemoveMapping: 234
      NodeDeletion: 68
      NodeUnobsoletion: 37
      NodeObsoletionWithDirectReplacement: 1
      RemoveNodeFromSubset: 1
      All_Obsoletion: 1
      All_Synonym: 207
    edge_count: 13594
  cellular_component:
    id: cellular_component
    class_count: 4612
    deprecated_class_count: 526
    non_deprecated_class_count: 4086
    class_count_with_text_definitions: 4612
    class_count_without_text_definitions: 0
    edge_count_by_predicate:
      rdfs:subClassOf:
        facet: rdfs:subClassOf
        filtered_count: 4705
      BFO:0000050:
        facet: BFO:0000050
        filtered_count: 1804
      BFO:0000051:
        facet: BFO:0000051
        filtered_count: 181
    distinct_synonym_count: 5146
    synonym_statement_count: 5345
    change_summary:
      NewSynonym: 6
      EdgeDeletion: 26
      NodeRename: 8
      EdgeCreation: 15
      NodeTextDefinitionChange: 32
      NodeDeletion: 12
      RemoveSynonym: 11
      RemoveMapping: 2
      MappingCreation: 2
      RemoveNodeFromSubset: 1
      NodeUnobsoletion: 3
      All_Obsoletion: 0
      All_Synonym: 17
    edge_count: 6690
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
