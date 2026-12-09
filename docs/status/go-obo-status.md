---
id: obo:go/releases/2026-12-09go.owl-statistics
ontologies:
- id: go
  version: obo:go/releases/2026-12-09go.owl
was_generated_by:
  started_at_time: '2026-12-09T05:51:34.364288'
  was_associated_with: OAK
  acted_on_behalf_of: root
partitions:
  biological_process:
    id: biological_process
    class_count: 30931
    deprecated_class_count: 7178
    non_deprecated_class_count: 23753
    class_count_with_text_definitions: 30931
    class_count_without_text_definitions: 0
    edge_count_by_predicate:
      rdfs:subClassOf:
        facet: rdfs:subClassOf
        filtered_count: 40029
      RO:0002211:
        facet: RO:0002211
        filtered_count: 2868
      BFO:0000050:
        facet: BFO:0000050
        filtered_count: 4438
      BFO:0000051:
        facet: BFO:0000051
        filtered_count: 315
      RO:0002212:
        facet: RO:0002212
        filtered_count: 2533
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
    distinct_synonym_count: 93715
    synonym_statement_count: 94505
    change_summary:
      NodeRename: 327
      EdgeCreation: 817
      NodeUnobsoletion: 268
      NodeTextDefinitionChange: 435
      NodeDeletion: 46
      EdgeDeletion: 271
      MappingCreation: 51
      RemoveSynonym: 178
      RemoveMapping: 81
      RemoveNodeFromSubset: 30
      NewSynonym: 166
      AddNodeToSubset: 2
      NodeObsoletion: 1
      All_Obsoletion: 1
      All_Synonym: 344
    edge_count: 52881
  molecular_function:
    id: molecular_function
    class_count: 12917
    deprecated_class_count: 2853
    non_deprecated_class_count: 10064
    class_count_with_text_definitions: 12917
    class_count_without_text_definitions: 0
    edge_count_by_predicate:
      rdfs:subClassOf:
        facet: rdfs:subClassOf
        filtered_count: 12317
      BFO:0000050:
        facet: BFO:0000050
        filtered_count: 800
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
    distinct_synonym_count: 28835
    synonym_statement_count: 30001
    change_summary:
      MappingCreation: 6774
      EdgeDeletion: 161
      RemoveMapping: 232
      NodeTextDefinitionChange: 170
      EdgeCreation: 102
      NodeUnobsoletion: 37
      NodeRename: 105
      NodeDeletion: 62
      RemoveSynonym: 126
      NewSynonym: 53
      NodeObsoletionWithDirectReplacement: 1
      RemoveNodeFromSubset: 1
      All_Obsoletion: 1
      All_Synonym: 179
    edge_count: 13587
  cellular_component:
    id: cellular_component
    class_count: 4610
    deprecated_class_count: 526
    non_deprecated_class_count: 4084
    class_count_with_text_definitions: 4610
    class_count_without_text_definitions: 0
    edge_count_by_predicate:
      rdfs:subClassOf:
        facet: rdfs:subClassOf
        filtered_count: 4703
      BFO:0000050:
        facet: BFO:0000050
        filtered_count: 1803
      BFO:0000051:
        facet: BFO:0000051
        filtered_count: 181
    distinct_synonym_count: 5141
    synonym_statement_count: 5340
    change_summary:
      EdgeDeletion: 23
      EdgeCreation: 15
      NodeTextDefinitionChange: 31
      NodeRename: 7
      RemoveSynonym: 6
      NewSynonym: 4
      NodeDeletion: 10
      NodeUnobsoletion: 3
      RemoveMapping: 2
      MappingCreation: 2
      RemoveNodeFromSubset: 1
      All_Obsoletion: 0
      All_Synonym: 10
    edge_count: 6687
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
