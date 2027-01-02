# Textual diff for go.obo

```diff
--- go-lastrelease.obo	2027-01-02 05:30:37.138497394 +0000
+++ go.obo	2027-01-02 05:44:39.728051338 +0000
@@ -1,5 +1,5 @@
 format-version: 1.2
-data-version: releases/2026-11-30
+data-version: releases/2027-01-02
 subsetdef: chebi_ph7_3 "Rhea list of ChEBI terms representing the major species at pH 7.3."
 subsetdef: gocheck_do_not_annotate "Term not to be used for direct annotation"
 subsetdef: gocheck_obsoletion_candidate "Terms planned for obsoletion"
@@ -44,7 +44,7 @@
 property_value: has_ontology_root_term GO:0003674
 property_value: has_ontology_root_term GO:0005575
 property_value: has_ontology_root_term GO:0008150
-property_value: owl:versionInfo "2026-11-30" xsd:string
+property_value: owl:versionInfo "2027-01-02" xsd:string
 property_value: terms:license http://creativecommons.org/licenses/by/4.0/
 
 [Term]
@@ -463,7 +463,9 @@
 synonym: "PAS formation" NARROW []
 is_a: GO:0070925 ! organelle assembly
 is_a: GO:1905037 ! autophagosome organization
+relationship: has_part GO:0019776 ! Atg8-family ligase activity
 relationship: has_part GO:0019778 ! Atg12 activating enzyme activity
+relationship: has_part GO:0019779 ! Atg8 activating enzyme activity
 relationship: has_part GO:0019786 ! protein-phosphatidylethanolamine deconjugating activity
 relationship: has_part GO:0061651 ! Atg12 conjugating enzyme activity
 relationship: has_part GO:0061660 ! Atg12 ligase activity
@@ -4387,7 +4389,9 @@
 comment: This term was obsoleted because it represents a molecular function.
 synonym: "histone proline isomerization" EXACT []
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/24294" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32672" xsd:anyURI
 is_obsolete: true
+consider: GO:0003755
 
 [Term]
 id: GO:0000413
@@ -4700,7 +4704,8 @@
 synonym: "Mis12 complex" NARROW []
 synonym: "Mtw1p Including Nnf1p-Nsl1p-Dsn1p complex" RELATED []
 synonym: "nuclear MIS12/MIND complex" RELATED []
-is_a: GO:0000940 ! outer kinetochore
+is_a: GO:0032991 ! protein-containing complex
+relationship: part_of GO:0000940 ! outer kinetochore
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/23604" xsd:anyURI
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/23605" xsd:anyURI
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/25474" xsd:anyURI
@@ -5188,7 +5193,7 @@
 id: GO:0000510
 name: H3-H4 histone complex chaperone activity
 namespace: molecular_function
-def: "A histone chaperone that carries a H3-H4 histone complex." [PMID:28053344]
+def: "Binding to an H3-H4 histone complex and carrying it to or from DNA or another histone chaperone. This activity may also involve shielding the histone complex from non-productive interactions." [PMID:28053344]
 comment: Mammalian cells have seven known sequence variants of histone H3. These are denoted as Histone H3.1, Histone H3.2, Histone H3.3, Histone H3.4 (H3T), Histone H3.5, Histone H3.X and Histone H3.Y (https://en.wikipedia.org/wiki/Histone_H3).
 synonym: "H3-H4 histone carrier activity" EXACT []
 synonym: "H3.1-H4 histone complex chaperone activity" NARROW []
@@ -5197,6 +5202,7 @@
 is_a: GO:0140713 ! histone chaperone activity
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/21733" xsd:anyURI
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/23718" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33102" xsd:anyURI
 created_by: pg
 creation_date: 2021-09-10T15:22:31Z
 
@@ -5204,10 +5210,11 @@
 id: GO:0000511
 name: H2A-H2B histone complex chaperone activity
 namespace: molecular_function
-def: "A histone chaperone that carries a H2A-H2B histone complex." [PMID:28053344]
+def: "Binding to an H2A-H2B histone complex and carrying it to or from DNA or another histone chaperone. This activity may also involve shielding the histone complex from non-productive interactions." [PMID:28053344]
 synonym: "H2A-H2B histone carrier activity" EXACT []
 is_a: GO:0140713 ! histone chaperone activity
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/21733" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33102" xsd:anyURI
 created_by: pg
 creation_date: 2021-09-10T15:22:31Z
 
@@ -5463,16 +5470,17 @@
 namespace: biological_process
 def: "The repair of UV-induced T-T, C-T and C-C dimers by directly reversing the damage to restore the original pyrimidines." [GOC:elh, PMID:10915863]
 synonym: "pyrimidine-dimer repair by photolyase" NARROW []
-is_a: GO:0006290 ! pyrimidine dimer repair
+is_a: GO:0006281 ! DNA repair
 
 [Term]
 id: GO:0000720
-name: pyrimidine dimer repair by nucleotide-excision repair
+name: obsolete pyrimidine dimer repair by nucleotide-excision repair
 namespace: biological_process
-def: "The repair of UV-induced T-T, C-T, and C-C dimers by the recognition and removal of the damaged DNA strand from the DNA helix as an oligonucleotide. The small gap left in the DNA helix is filled in by the sequential action of DNA polymerase and DNA ligase." [GOC:elh]
-comment: Note that the repair of pyrimidine dimers by nucleotide excision repair involves the same gene products that are involved in general nucleotide excision repair. Consider also annotating to other children of the biological process term 'nucleotide-excision repair ; GO:0006289'.
-is_a: GO:0006289 ! nucleotide-excision repair
-is_a: GO:0006290 ! pyrimidine dimer repair
+def: "OBSOLETE. The repair of UV-induced T-T, C-T, and C-C dimers by the recognition and removal of the damaged DNA strand from the DNA helix as an oligonucleotide. The small gap left in the DNA helix is filled in by the sequential action of DNA polymerase and DNA ligase." [GOC:elh]
+comment: The reason for obsoletion is that these terms represent lesions, not repair pathways.
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32725" xsd:anyURI
+is_obsolete: true
+replaced_by: GO:0006289
 
 [Term]
 id: GO:0000721
@@ -7126,10 +7134,11 @@
 synonym: "inner kinetochore of condensed chromosome" EXACT []
 synonym: "inner kinetochore of condensed nuclear chromosome" EXACT []
 synonym: "inner kinetochore plate" NARROW []
-is_a: GO:0032991 ! protein-containing complex
+is_a: GO:0110165 ! cellular anatomical structure
 relationship: part_of GO:0000776 ! kinetochore
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/21126" xsd:anyURI
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/23900" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/31718" xsd:anyURI
 
 [Term]
 id: GO:0000940
@@ -7142,9 +7151,10 @@
 synonym: "outer kinetochore of condensed chromosome" EXACT []
 synonym: "outer kinetochore of condensed nuclear chromosome" EXACT []
 synonym: "outer kinetochore plate" NARROW []
-is_a: GO:0032991 ! protein-containing complex
+is_a: GO:0110165 ! cellular anatomical structure
 relationship: part_of GO:0000776 ! kinetochore
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/21126" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/31718" xsd:anyURI
 
 [Term]
 id: GO:0000943
@@ -11668,8 +11678,9 @@
 id: GO:0001691
 name: pseudophosphatase activity
 namespace: molecular_function
-def: "Maintains the phosphorylation state of certain molecules by associating with them and preventing them from associating with active phosphatases, and thus inhibiting the enzyme activity without interacting with the enzyme. Often pertains to proteins belonging to dual-specificity phosphatase family but lacking critical active site residues." [GOC:ajp]
-is_a: GO:0019212 ! phosphatase inhibitor activity
+def: "Binding to a phosphorylated molecule, usually a protein, to prevent it from interacting with phosphatases, thereby maintaining its phosphorylation state. Often performed by members of phosphatase families that lack critical active site residues." [GOC:ajp]
+is_a: GO:0140313 ! molecular sequestering activity
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32973" xsd:anyURI
 
 [Term]
 id: GO:0001692
@@ -30191,11 +30202,15 @@
 
 [Term]
 id: GO:0003401
-name: axis elongation
+name: body axis elongation
 namespace: biological_process
-def: "The developmental growth that results in the elongation of a line that defines polarity or symmetry in an anatomical structure." [GOC:ascb_2009, GOC:dph, GOC:tb]
+def: "The morphogenetic process in which the body or body primordium of an organism, typically an embryo, lengthens along its primary body axis (the anterior/posterior axis in bilaterians). Body axis elongation can be driven by convergent extension, addition of cells from posterior progenitor populations, and cell proliferation, and is not necessarily accompanied by growth." [PMID:23048180, PMID:23808844, PMID:30283977]
+synonym: "axis elongation" BROAD []
+synonym: "axis extension" BROAD []
+synonym: "body axis extension" EXACT [PMID:19395637]
 synonym: "elongation of an axis" RELATED [GOC:ascb_2009, GOC:dph, GOC:tb]
-is_a: GO:0060560 ! developmental growth involved in morphogenesis
+is_a: GO:0010171 ! body morphogenesis
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32986" xsd:anyURI
 created_by: dph
 creation_date: 2009-12-21T01:12:15Z
 
@@ -30491,7 +30506,7 @@
 def: "The orderly movement of a chondrocyte from one site to another that contributes to the shaping of growth plate cartilage in an endochondral bone." [GOC:ascb_2009, GOC:dph, GOC:tb]
 is_a: GO:0016477 ! cell migration
 relationship: part_of GO:0003422 ! growth plate cartilage morphogenesis
-relationship: part_of GO:0060029 ! convergent extension involved in organogenesis
+relationship: part_of GO:0060026 ! convergent extension
 created_by: dph
 creation_date: 2009-12-22T11:52:32Z
 
@@ -38131,7 +38146,7 @@
 namespace: molecular_function
 alt_id: GO:0004093
 alt_id: GO:0004094
-def: "Catalysis of the reaction: acetyl-CoA + L-carnitine = O-acetyl-L-carnitine + CoA." [EC:2.3.1.7, RHEA:21136]
+def: "Catalysis of the reaction: acetyl-CoA + (R)-carnitine = O-acetyl-(R)-carnitine + CoA." [EC:2.3.1.7, RHEA:21136]
 synonym: "acetyl-CoA-carnitine O-acetyltransferase activity" RELATED [EC:2.3.1.7]
 synonym: "acetyl-CoA:carnitine O-acetyltransferase activity" RELATED [EC:2.3.1.7]
 synonym: "acetylcarnitine transferase activity" RELATED [EC:2.3.1.7]
@@ -38152,12 +38167,13 @@
 property_value: skos:exactMatch RHEA:21136
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/30193" xsd:anyURI
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32928" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33059" xsd:anyURI
 
 [Term]
 id: GO:0004095
 name: carnitine O-palmitoyltransferase activity
 namespace: molecular_function
-def: "Catalysis of the reaction: palmitoyl-CoA + L-carnitine = CoA + L-palmitoylcarnitine." [EC:2.3.1.21]
+def: "Catalysis of the reaction: palmitoyl-CoA + (R)-carnitine = CoA + O-palmitoyl-(R)-carnitine." [EC:2.3.1.21]
 synonym: "acylcarnitine transferase activity" RELATED [EC:2.3.1.21]
 synonym: "carnitine palmitoyltransferase activity" RELATED [EC:2.3.1.21]
 synonym: "carnitine palmitoyltransferase I" RELATED [EC:2.3.1.21]
@@ -38181,6 +38197,7 @@
 property_value: skos:exactMatch EC:2.3.1.21
 property_value: skos:exactMatch RHEA:12661
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/30193" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33059" xsd:anyURI
 
 [Term]
 id: GO:0004096
@@ -43778,10 +43795,12 @@
 id: GO:0004408
 name: holocytochrome-c synthase activity
 namespace: molecular_function
-def: "Catalysis of the reaction: holocytochrome c = apocytochrome c + heme." [EC:4.4.1.17]
+def: "Catalysis of the reaction: holo-[c-type cytochrome] = apo-[c-type cytochrome] + heme b. In the reverse direction, heme is covalently attached via thioether bonds to the two cysteines of a CXXCH motif in an apocytochrome, such as cytochrome c or cytochrome c1." [PMID:1499554, RHEA:22648]
 synonym: "cytochrome c heme-lyase activity" RELATED [EC:4.4.1.17]
 synonym: "cytochrome c synthase activity" RELATED [EC:4.4.1.17]
+synonym: "cytochrome c1 heme-lyase activity" NARROW [PMID:1499554]
 synonym: "holocytochrome c synthetase activity" RELATED [EC:4.4.1.17]
+synonym: "holocytochrome c-type synthase activity" EXACT []
 synonym: "holocytochrome-c apocytochrome-c-lyase (heme-forming)" RELATED [EC:4.4.1.17]
 synonym: "holocytochrome-c apocytochrome-c-lyase activity" RELATED [EC:4.4.1.17]
 xref: EC:4.4.1.17
@@ -43792,6 +43811,7 @@
 property_value: skos:exactMatch EC:4.4.1.17
 property_value: skos:exactMatch RHEA:22648
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/30193" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32773" xsd:anyURI
 
 [Term]
 id: GO:0004409
@@ -44649,13 +44669,14 @@
 
 [Term]
 id: GO:0004458
-name: D-lactate dehydrogenase (cytochrome) activity
+name: (R)-lactate dehydrogenase (cytochrome) activity
 namespace: molecular_function
 def: "Catalysis of the reaction: (R)-lactate + 2 [Fe(III)cytochrome c] = 2 [Fe(II)cytochrome c] + 2 H+ + pyruvate." [RHEA:13521]
 synonym: "(R)-lactate:ferricytochrome-c 2-oxidoreductase activity" EXACT []
 synonym: "cytochrome-dependent D-(-)-lactate dehydrogenase activity" RELATED []
 synonym: "D-(-)-lactic cytochrome c reductase activity" RELATED [EC:1.1.2.4]
 synonym: "D-lactate (cytochrome) dehydrogenase activity" RELATED [EC:1.1.2.4]
+synonym: "D-lactate dehydrogenase (cytochrome) activity" EXACT []
 synonym: "D-lactate dehydrogenase activity" BROAD []
 synonym: "D-lactate ferricytochrome c oxidoreductase activity" RELATED [EC:1.1.2.4]
 synonym: "D-lactate-cytochrome c reductase activity" RELATED []
@@ -44664,32 +44685,35 @@
 xref: MetaCyc:D-LACTATE-DEHYDROGENASE-CYTOCHROME-RXN
 xref: RHEA:13521
 is_a: GO:0016898 ! oxidoreductase activity, acting on the CH-OH group of donors, cytochrome as acceptor
-is_a: GO:0047809 ! D-lactate dehydrogenase activity
+is_a: GO:0047809 ! (R)-lactate dehydrogenase activity
 property_value: skos:exactMatch EC:1.1.2.4
 property_value: skos:exactMatch RHEA:13521
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/30193" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33059" xsd:anyURI
 
 [Term]
 id: GO:0004459
-name: L-lactate dehydrogenase (NAD+) activity
+name: (S)-lactate dehydrogenase (NAD+) activity
 namespace: molecular_function
 def: "Catalysis of the reaction: (S)-lactate + NAD+ = pyruvate + NADH + H+." [RHEA:23444]
+synonym: "L-lactate dehydrogenase (NAD+) activity" EXACT []
 synonym: "L-lactate dehydrogenase activity" BROAD []
 synonym: "L-lactic acid dehydrogenase activity" RELATED [EC:1.1.1.27]
 synonym: "L-lactic dehydrogenase activity" RELATED [EC:1.1.1.27]
 xref: EC:1.1.1.27
 xref: MetaCyc:L-LACTATE-DEHYDROGENASE-RXN
 xref: RHEA:23444
-is_a: GO:0102443 ! L-2-hydroxycarboxylate dehydrogenase (NAD+) activity
-is_a: GO:0140171 ! L-lactate dehydrogenase activity
+is_a: GO:0102443 ! (2S)-2-hydroxycarboxylate dehydrogenase (NAD+) activity
+is_a: GO:0140171 ! (S)-lactate dehydrogenase activity
 property_value: skos:exactMatch EC:1.1.1.27
 property_value: skos:exactMatch RHEA:23444
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/30132" xsd:anyURI
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/30193" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33059" xsd:anyURI
 
 [Term]
 id: GO:0004460
-name: L-lactate dehydrogenase (cytochrome) activity
+name: (S)-lactate dehydrogenase (cytochrome) activity
 namespace: molecular_function
 def: "Catalysis of the reaction: (S)-lactate + 2 [Fe(III)cytochrome c] = 2 [Fe(II)cytochrome c] + 2 H+ + pyruvate." [RHEA:19909]
 synonym: "(S)-lactate:ferricytochrome-c 2-oxidoreductase activity" RELATED [EC:1.1.2.3]
@@ -44700,6 +44724,7 @@
 synonym: "L(+)-lactate:cytochrome c oxidoreductase activity" RELATED [EC:1.1.2.3]
 synonym: "L-lactate cytochrome c oxidoreductase activity" RELATED [EC:1.1.2.3]
 synonym: "L-lactate cytochrome c reductase activity" RELATED [EC:1.1.2.3]
+synonym: "L-lactate dehydrogenase (cytochrome) activity" EXACT []
 synonym: "L-lactate dehydrogenase activity" BROAD []
 synonym: "L-lactate ferricytochrome c oxidoreductase activity" RELATED [EC:1.1.2.3]
 synonym: "lactate dehydrogenase (cytochrome)" RELATED [EC:1.1.2.3]
@@ -44709,10 +44734,11 @@
 xref: MetaCyc:L-LACTATE-DEHYDROGENASE-CYTOCHROME-RXN
 xref: RHEA:19909
 is_a: GO:0016898 ! oxidoreductase activity, acting on the CH-OH group of donors, cytochrome as acceptor
-is_a: GO:0140171 ! L-lactate dehydrogenase activity
+is_a: GO:0140171 ! (S)-lactate dehydrogenase activity
 property_value: skos:exactMatch EC:1.1.2.3
 property_value: skos:exactMatch RHEA:19909
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/30193" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33059" xsd:anyURI
 
 [Term]
 id: GO:0004461
@@ -47752,7 +47778,7 @@
 id: GO:0004619
 name: phosphoglycerate mutase activity
 namespace: molecular_function
-def: "Catalysis of the reaction: (2R)-2-phosphoglycerate = (2R)-3-phosphoglycerate." [RHEA:15901]
+def: "Catalysis of the reaction: 2-phospho-D-glycerate = 3-phospho-D-glycerate." [RHEA:15901]
 synonym: "2,3-bisphosphoglycerate-dependent phosphoglycerate mutase activity" NARROW []
 synonym: "2,3-bisphosphoglycerate-independent phosphoglycerate mutase activity" NARROW []
 synonym: "D-phosphoglycerate 2,3-phosphomutase activity" RELATED []
@@ -47776,6 +47802,7 @@
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/24905" xsd:anyURI
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/25780" xsd:anyURI
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/30193" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33059" xsd:anyURI
 
 [Term]
 id: GO:0004620
@@ -49121,7 +49148,7 @@
 namespace: molecular_function
 def: "Catalysis of the reaction: ATP + [eukaryotic translation initiation factor 2 alpha subunit] = ADP + [eukaryotic translation initiation factor 2 alpha subunit] phosphate." [GOC:mah, InterPro:IPR015516]
 is_a: GO:0004674 ! protein serine/threonine kinase activity
-relationship: part_of GO:0010998 ! regulation of translational initiation by eIF2 alpha phosphorylation
+relationship: part_of GO:0043558 ! regulation of translational initiation in response to stress
 property_value: skos:broadMatch EC:2.7.11.1
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/28520" xsd:anyURI
 
@@ -54639,12 +54666,13 @@
 id: GO:0005125
 name: cytokine activity
 namespace: molecular_function
-def: "The activity of a soluble extracellular gene product that interacts with a receptor to effect a change in the activity of the receptor to control the survival, growth, differentiation and effector function of tissues and cells." [ISBN:0198599471, PMID:11530802]
+def: "The activity of a soluble extracellular gene product that interacts with a receptor to activate it, thereby controlling the survival, growth, differentiation and effector function of tissues and cells." [ISBN:0198599471, PMID:11530802]
 subset: goslim_chembl
 synonym: "autocrine activity" RELATED [GOC:rl]
 synonym: "paracrine activity" RELATED [GOC:rl]
 synonym: "phytocytokine activity" NARROW [PMID:23072994]
 is_a: GO:0048018 ! receptor ligand activity
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/14275" xsd:anyURI
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/19116" xsd:anyURI
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/29424" xsd:anyURI
 
@@ -57276,20 +57304,20 @@
 
 [Term]
 id: GO:0005476
-name: L-carnitine:O-acyl-L-carnitine antiporter activity
+name: (R)-carnitine:O-acyl-(R)-carnitine antiporter activity
 namespace: molecular_function
-def: "Enables the transfer of a solute or solutes from one side of a membrane to the other according to the reaction: O-acyl-L-carnitine(in) + L-carnitine(out) = O-acyl-L-carnitine(out) + L-carnitine(in)." [PMID:9032458, PMID:9731180, RHEA:49924]
-synonym: "(R)-carnitine:O-acyl-(R)-carnitine antiporter activity" EXACT []
+def: "Enables the transfer of a solute or solutes from one side of a membrane to the other according to the reaction: O-acyl-(R)-carnitine(in) + (R)-carnitine(out) = O-acyl-(R)-carnitine(out) + (R)-carnitine(in)." [PMID:9032458, PMID:9731180, RHEA:49924]
 synonym: "carnitine/acyl carnitine carrier activity" EXACT []
 synonym: "carnitine:acyl carnitine carrier activity" EXACT []
 synonym: "carnitine:O-acyl-L-carnitine antiporter activity" EXACT []
 synonym: "fatty acyl carnitine carrier" EXACT []
+synonym: "L-carnitine:O-acyl-L-carnitine antiporter activity" EXACT []
 xref: RHEA:49908
 xref: RHEA:49912
 xref: RHEA:49916
 xref: RHEA:49920
 xref: RHEA:49924
-is_a: GO:0015227 ! O-acyl-L-carnitine transmembrane transporter activity
+is_a: GO:0015227 ! O-acyl-(R)-carnitine transmembrane transporter activity
 is_a: GO:0015297 ! antiporter activity
 is_a: GO:1901235 ! (R)-carnitine transmembrane transporter activity
 property_value: skos:exactMatch RHEA:49924
@@ -57298,6 +57326,7 @@
 property_value: skos:narrowMatch RHEA:49916
 property_value: skos:narrowMatch RHEA:49920
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32916" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33059" xsd:anyURI
 
 [Term]
 id: GO:0005477
@@ -58451,11 +58480,13 @@
 
 [Term]
 id: GO:0005614
-name: interstitial matrix
+name: interstitial extracellular matrix
 namespace: cellular_component
-def: "A type of extracellular matrix found in interstitial connective tissue, characterized by the presence of fibronectins, proteoglycans, and types I, III, V, VI, VII and XII collagens." [PMID:33605520, PMID:39223427, PMID:8450001]
+def: "A type of extracellular matrix found in interstitial connective tissue, characterized by the presence of fibronectins, proteoglycans, and types I, III, V, VI, VII and XII collagens. In contrast to the basement membrane, the interstitial ECM is a porous meshwork that constitute the bulk of connective tissues (dermis, cartilage, bone) and fills the parenchyma of all organs. Fibrillar proteins of the interstitial ECM are primarily produced by fibroblasts." [PMID:33605520, PMID:39223427, PMID:8450001]
+synonym: "interstitial matrix" EXACT []
 is_a: GO:0031012 ! extracellular matrix
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/29267" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32999" xsd:anyURI
 
 [Term]
 id: GO:0005615
@@ -60520,6 +60551,7 @@
 xref: Wikipedia:Microtubule_organizing_center
 is_a: GO:0110165 ! cellular anatomical structure
 relationship: part_of GO:0015630 ! microtubule cytoskeleton
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33027" xsd:anyURI
 
 [Term]
 id: GO:0005816
@@ -65779,10 +65811,17 @@
 
 [Term]
 id: GO:0006290
-name: pyrimidine dimer repair
+name: obsolete pyrimidine dimer repair
 namespace: biological_process
-def: "The repair of UV-induced T-T, C-T and C-C dimers." [ISBN:0815316194]
-is_a: GO:0006281 ! DNA repair
+def: "OBSOLETE. The repair of UV-induced T-T, C-T and C-C dimers." [ISBN:0815316194]
+comment: The reason for obsoletion is that these terms represent lesions, not repair pathways.
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32725" xsd:anyURI
+is_obsolete: true
+consider: GO:0000719
+consider: GO:0006281
+consider: GO:0006289
+consider: GO:0019985
+consider: GO:0070914
 
 [Term]
 id: GO:0006291
@@ -69395,8 +69434,8 @@
 xref: MetaCyc:CRNFORCAT-PWY
 xref: MetaCyc:PWY-4722
 xref: MetaCyc:PWY-4741
+is_a: GO:0009056 ! catabolic process
 is_a: GO:0046449 ! creatinine metabolic process
-is_a: GO:0072340 ! lactam catabolic process
 property_value: skos:narrowMatch MetaCyc:CRNFORCAT-PWY
 property_value: skos:narrowMatch MetaCyc:PWY-4722
 property_value: skos:narrowMatch MetaCyc:PWY-4741
@@ -71297,37 +71336,40 @@
 
 [Term]
 id: GO:0006760
-name: folic acid-containing compound metabolic process
+name: folate-containing compound metabolic process
 namespace: biological_process
-def: "The chemical reactions and pathways involving a folic acid-containing compound, i.e. any of a group of heterocyclic compounds based on the pteroic acid skeleton conjugated with one or more L-glutamic acid or L-glutamate units." [GOC:ai, GOC:mah]
+def: "The chemical reactions and pathways involving a folate-containing compound, i.e. any of a group of heterocyclic compounds based on the pteroic acid skeleton conjugated with one or more L-glutamic acid or L-glutamate units." [GOC:ai, GOC:mah]
 synonym: "folate and derivative metabolic process" EXACT []
 synonym: "folate and derivative metabolism" EXACT []
-synonym: "folate-containing compound metabolic process" EXACT []
 synonym: "folate-containing compound metabolism" EXACT []
-synonym: "folic acid and derivative metabolic process" EXACT []
-synonym: "folic acid and derivative metabolism" EXACT []
-synonym: "folic acid-containing compound metabolism" EXACT []
+synonym: "folic acid and derivative metabolic process" RELATED []
+synonym: "folic acid and derivative metabolism" RELATED []
+synonym: "folic acid-containing compound metabolic process" RELATED []
+synonym: "folic acid-containing compound metabolism" RELATED []
 synonym: "vitamin B9 and derivative metabolic process" EXACT []
 synonym: "vitamin B9 and derivative metabolism" EXACT []
 synonym: "vitamin M and derivative metabolic process" EXACT []
 synonym: "vitamin M and derivative metabolism" EXACT []
 is_a: GO:0006575 ! modified amino acid metabolic process
 is_a: GO:0042558 ! pteridine-containing compound metabolic process
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33117" xsd:anyURI
 
 [Term]
 id: GO:0006761
-name: dihydrofolate biosynthetic process
+name: obsolete dihydrofolate biosynthetic process
 namespace: biological_process
-def: "The chemical reactions and pathways resulting in the formation of dihydrofolate, the dihydroxylated derivative of folate." [GOC:ai]
+def: "OBSOLETE. The chemical reactions and pathways resulting in the formation of dihydrofolate, the dihydroxylated derivative of folate." [GOC:ai]
+comment: The reason for obsoletion is that the terms are not clearly defined and usage has been inconsistent.
 synonym: "7,8-dihydrofolate biosynthesis" EXACT []
 synonym: "7,8-dihydrofolate biosynthetic process" EXACT []
 synonym: "dihydrofolate anabolism" EXACT []
 synonym: "dihydrofolate biosynthesis" EXACT []
 synonym: "dihydrofolate formation" EXACT []
 synonym: "dihydrofolate synthesis" EXACT []
-is_a: GO:0009396 ! folic acid-containing compound biosynthetic process
-is_a: GO:0043650 ! dicarboxylic acid biosynthetic process
-is_a: GO:0046452 ! dihydrofolate metabolic process
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33025" xsd:anyURI
+is_obsolete: true
+consider: GO:0006235
+consider: GO:0046654
 
 [Term]
 id: GO:0006762
@@ -71338,7 +71380,7 @@
 synonym: "dihydrofolate reduction" EXACT []
 is_obsolete: true
 consider: GO:0004146
-consider: GO:0046452
+consider: GO:0046654
 
 [Term]
 id: GO:0006766
@@ -71465,7 +71507,7 @@
 xref: MetaCyc:PWY-6823
 is_a: GO:0019720 ! Mo-molybdopterin cofactor metabolic process
 is_a: GO:0032324 ! molybdopterin cofactor biosynthetic process
-relationship: has_part GO:0018315 ! molybdenum incorporation into molybdenum-molybdopterin complex
+relationship: has_part GO:0061599 ! molybdopterin molybdotransferase activity
 relationship: has_part GO:0061798 ! GTP 3',8'-cyclase activity
 relationship: has_part GO:0061799 ! cyclic pyranopterin monophosphate synthase activity
 
@@ -72128,9 +72170,12 @@
 name: mitochondrial transport
 namespace: biological_process
 def: "Transport of substances into, out of or within a mitochondrion." [GOC:ai]
+comment: This term should not be used for direct annotation. It should be possible to make a more specific annotation to one of the children of this term.
+subset: gocheck_do_not_annotate
 subset: goslim_drosophila
 is_a: GO:0046907 ! intracellular transport
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/22316" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33003" xsd:anyURI
 
 [Term]
 id: GO:0006840
@@ -72685,7 +72730,8 @@
 synonym: "TGN to endosome transport" EXACT []
 synonym: "trans-Golgi to endosome transport" EXACT []
 is_a: GO:0006892 ! post-Golgi vesicle-mediated transport
-is_a: GO:0016482 ! cytosolic transport
+is_a: GO:0046907 ! intracellular transport
+relationship: occurs_in GO:0005829 ! cytosol
 
 [Term]
 id: GO:0006896
@@ -74039,8 +74085,11 @@
 name: vacuolar transport
 namespace: biological_process
 def: "The directed movement of substances into, out of or within a vacuole." [GOC:ai]
+comment: This term should not be used for direct annotation. It should be possible to make a more specific annotation to one of the children of this term.
+subset: gocheck_do_not_annotate
 subset: goslim_chembl
 is_a: GO:0046907 ! intracellular transport
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33051" xsd:anyURI
 
 [Term]
 id: GO:0007035
@@ -74098,7 +74147,10 @@
 name: lysosomal transport
 namespace: biological_process
 def: "The directed movement of substances into, out of or within a lysosome." [GOC:ai]
+comment: This term should not be used for direct annotation. It should be possible to make a more specific annotation to one of the children of this term.
+subset: gocheck_do_not_annotate
 is_a: GO:0007034 ! vacuolar transport
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33051" xsd:anyURI
 
 [Term]
 id: GO:0007042
@@ -74801,7 +74853,7 @@
 name: cytokinesis, division site positioning
 namespace: biological_process
 alt_id: GO:0010687
-def: "The process in which a contractile ring is positioned in a specific location. This process is critical for both for both symmetric and asymmetric cell divisions." [PMID:26553932, PMID:28162898]
+def: "The process in which a contractile ring is positioned in a specific location. This process is critical for both symmetric and asymmetric cell divisions." [PMID:28162898]
 synonym: "contractile ring localization" RELATED []
 synonym: "cytokinesis, site selection" EXACT []
 synonym: "division plane positioning" EXACT []
@@ -74809,6 +74861,7 @@
 synonym: "site selection involved in cytokinesis" EXACT [GOC:dph, GOC:tb]
 is_a: GO:0032506 ! cytokinetic process
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/25071" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33136" xsd:anyURI
 
 [Term]
 id: GO:0007106
@@ -74892,13 +74945,13 @@
 id: GO:0007114
 name: cell budding
 namespace: biological_process
-def: "A form of asexual reproduction, occurring in certain bacteria and fungi (e.g. yeasts) and some primitive animals in which an individual arises from a daughter cell formed by pinching off a part of the parent cell. The budlike outgrowths so formed may sometimes remain attached to the parent cell." [ISBN:0198506732]
+def: "A form of asexual reproduction, occurring in certain bacteria and fungi (e.g. yeasts), in which an individual arises from a daughter cell formed by pinching off a part of the parent cell. The budlike outgrowths so formed may sometimes remain attached to the parent cell." [ISBN:0198506732]
 subset: goslim_candida
 subset: goslim_yeast
 synonym: "budding" BROAD []
 is_a: GO:0019954 ! asexual reproduction
-is_a: GO:0022413 ! reproductive process in single-celled organism
 is_a: GO:0051301 ! cell division
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32675" xsd:anyURI
 
 [Term]
 id: GO:0007115
@@ -77114,6 +77167,7 @@
 intersection_of: regulates GO:0045451 ! germ plasm oskar mRNA localization
 relationship: regulates GO:0045451 ! germ plasm oskar mRNA localization
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32233" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32991" xsd:anyURI
 
 [Term]
 id: GO:0007318
@@ -77595,8 +77649,10 @@
 name: germ-band extension
 namespace: biological_process
 def: "Elongation of the germ band on the ventral side of the embryo, accompanied by a halving in width. The elongation process pushes the posterior midgut invagination closed and compresses the amnioserosa further." [ISBN:0879694238]
+is_a: GO:0003401 ! body axis elongation
 is_a: GO:0048598 ! embryonic morphogenesis
 relationship: part_of GO:0010004 ! gastrulation involving germ band extension
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32986" xsd:anyURI
 
 [Term]
 id: GO:0007378
@@ -84564,19 +84620,28 @@
 
 [Term]
 id: GO:0008413
-name: 8-oxo-7,8-dihydroguanosine triphosphate pyrophosphatase activity
+name: 8-oxo-(d)GTP phosphatase activity
 namespace: molecular_function
-def: "Catalysis of the reaction: 8-oxo-7,8-dihydroguanosine triphosphate (8-oxo-GTP) + H2O = 8-oxo-7,8-dihydroguanosine diphosphate (8-oxo-GDP) + phosphate. 8-oxo-7,8-dihydroguanosine triphosphate (8-oxo-GTP) is the oxidised form of the free guanine nucleotide and can act as a potent mutagenic substrate for transcription." [PMID:15878881, RHEA:60032]
-synonym: "7,8-dihydro-8-oxoguanine-triphosphatase activity" EXACT []
-synonym: "8-oxo-7,8-dihydroguanine triphosphatase activity" EXACT []
-synonym: "8-oxo-7,8-dihydroguanosine triphosphatase activity" EXACT []
+def: "Catalysis of the reaction: 8-oxo-(d)GTP + H2O = 8-oxo-(d)GDP + phosphate + H+." [EC:3.6.1.69, RHEA:59980, RHEA:60032]
+comment: Note that this term describes removal of the terminal (gamma) phosphate only. For hydrolysis of 8-oxo-(d)GTP to 8-oxo-(d)GMP and diphosphate, as catalyzed by MutT and MTH1/NUDT1, consider instead annotating to 'GO:0035539 8-oxo-(d)GTP diphosphatase activity'.
+synonym: "7,8-dihydro-8-oxoguanine-triphosphatase activity" RELATED []
+synonym: "8-oxo-(d)GTPase activity" RELATED []
+synonym: "8-oxo-7,8-dihydro(deoxy)guanosine triphosphate phosphatase activity" EXACT []
+synonym: "8-oxo-7,8-dihydroguanine triphosphatase activity" RELATED []
+synonym: "8-oxo-7,8-dihydroguanosine triphosphatase activity" RELATED []
+synonym: "8-oxo-7,8-dihydroguanosine triphosphate pyrophosphatase activity" RELATED []
+synonym: "8-oxo-dGTP phosphatase activity" NARROW []
+synonym: "8-oxo-GTP phosphatase activity" NARROW []
 xref: EC:3.6.1.69
+xref: RHEA:59980
 xref: RHEA:60032
-is_a: GO:0047429 ! nucleoside triphosphate diphosphatase activity
+is_a: GO:0017111 ! ribonucleoside triphosphate phosphatase activity
 property_value: skos:exactMatch EC:3.6.1.69
-property_value: skos:exactMatch RHEA:60032
+property_value: skos:narrowMatch RHEA:59980
+property_value: skos:narrowMatch RHEA:60032
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/30193" xsd:anyURI
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32698" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32708" xsd:anyURI
 
 [Term]
 id: GO:0008414
@@ -85317,7 +85382,7 @@
 id: GO:0008465
 name: hydroxypyruvate reductase (NADH) activity
 namespace: molecular_function
-def: "Catalysis of the reaction: (R)-glycerate + NAD+ = 3-hydroxypyruvate + NADH + H+." [EC:1.1.1.29]
+def: "Catalysis of the reaction: D-glycerate + NAD+ = 3-hydroxypyruvate + NADH + H+." [EC:1.1.1.29]
 synonym: "glycerate dehydrogenase (NAD+) activity" EXACT []
 synonym: "glycerate dehydrogenase activity" BROAD []
 synonym: "hydroxypyruvate dehydrogenase activity" BROAD [EC:1.1.1.29]
@@ -85329,6 +85394,7 @@
 property_value: skos:exactMatch RHEA:17905
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/25789" xsd:anyURI
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/30193" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33059" xsd:anyURI
 
 [Term]
 id: GO:0008466
@@ -87494,13 +87560,14 @@
 
 [Term]
 id: GO:0008656
-name: cysteine-type endopeptidase activator activity involved in apoptotic process
+name: obsolete cysteine-type endopeptidase activator activity involved in apoptotic process
 namespace: molecular_function
-def: "Binds to and increases the rate of proteolysis catalyzed by a cysteine-type endopeptidase involved in the apoptotic process." [GOC:mah, GOC:mtg_apoptosis]
-comment: Examples of this are 1) granzymes that may bind to initiator caspases and cleave them, and 2) already active caspases, e.g. caspase 9, that cleave effector caspases.
+def: "OBSOLETE. Binds to and increases the rate of proteolysis catalyzed by a cysteine-type endopeptidase involved in the apoptotic process." [GOC:mah, GOC:mtg_apoptosis]
+comment: The reason for obsoletion is that this term is pre-composed and should be represented as a GO-CAM model.
 synonym: "caspase activator activity" BROAD []
-is_a: GO:0016505 ! peptidase activator activity involved in apoptotic process
-is_a: GO:0043028 ! cysteine-type endopeptidase regulator activity involved in apoptotic process
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33099" xsd:anyURI
+is_obsolete: true
+replaced_by: GO:0140608
 
 [Term]
 id: GO:0008657
@@ -87700,9 +87767,10 @@
 
 [Term]
 id: GO:0008670
-name: 2,4-dienoyl-CoA reductase (NADPH) activity
+name: 2,4-dienoyl-CoA reductase [(2E)-enoyl-CoA-producing] activity
 namespace: molecular_function
 def: "Catalysis of the reactions: a 4,5-saturated-(2E)-enoyl-CoA + NADP+ = a (2E,4E)-dienoyl-CoA + H+ + NADPH, and a (2E,4Z)-dienoyl-CoA + H+ + NADPH = a 4,5-saturated-(2E)-enoyl-CoA + NADP+." [EC:1.3.1.34]
+synonym: "2,4-dienoyl-CoA reductase (NADPH) activity" RELATED [EC:1.3.1.34]
 synonym: "4-enoyl coenzyme A (reduced nicotinamide adenine dinucleotide phosphate) reductase activity" RELATED [EC:1.3.1.34]
 synonym: "4-enoyl-CoA reductase (NADPH) activity" RELATED [EC:1.3.1.34]
 synonym: "4-enoyl-CoA reductase (NADPH2)" RELATED [EC:1.3.1.34]
@@ -87724,6 +87792,7 @@
 property_value: skos:narrowMatch RHEA:53296
 property_value: skos:narrowMatch RHEA:53708
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/28199" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33035" xsd:anyURI
 
 [Term]
 id: GO:0008671
@@ -87906,7 +87975,7 @@
 id: GO:0008679
 name: 2-hydroxy-3-oxopropionate reductase activity
 namespace: molecular_function
-def: "Catalysis of the reaction: (R)-glycerate + NADP+ = 2-hydroxy-3-oxopropanoate + NADPH + H+." [EC:1.1.1.60]
+def: "Catalysis of the reaction: D-glycerate + NADP+ = 2-hydroxy-3-oxopropanoate + NADPH + H+." [EC:1.1.1.60]
 synonym: "(R)-glycerate:NAD(P)+ oxidoreductase activity" RELATED [EC:1.1.1.60]
 synonym: "tartronate semialdehyde reductase (NADPH) activity" RELATED [EC:1.1.1.60]
 xref: EC:1.1.1.60
@@ -87919,6 +87988,7 @@
 property_value: skos:narrowMatch RHEA:18845
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/25302" xsd:anyURI
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/30193" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33059" xsd:anyURI
 
 [Term]
 id: GO:0008681
@@ -88605,9 +88675,10 @@
 
 [Term]
 id: GO:0008720
-name: D-lactate dehydrogenase (NAD+) activity
+name: (R)-lactate dehydrogenase (NAD+) activity
 namespace: molecular_function
 def: "Catalysis of the reaction: (R)-lactate + NAD+ = H+ + NADH + pyruvate." [RHEA:16369]
+synonym: "D-lactate dehydrogenase (NAD+) activity" EXACT []
 synonym: "D-lactate dehydrogenase activity" BROAD []
 synonym: "D-lactic acid dehydrogenase activity" RELATED [EC:1.1.1.28]
 synonym: "D-lactic dehydrogenase activity" RELATED [EC:1.1.1.28]
@@ -88615,12 +88686,13 @@
 xref: KEGG_REACTION:R00704
 xref: MetaCyc:DLACTDEHYDROGNAD-RXN
 xref: RHEA:16369
-is_a: GO:0047809 ! D-lactate dehydrogenase activity
+is_a: GO:0047809 ! (R)-lactate dehydrogenase activity
 is_a: GO:0140175 ! (2R)-2-hydroxyacid dehydrogenase (NAD+) activity
 property_value: skos:exactMatch EC:1.1.1.28
 property_value: skos:exactMatch RHEA:16369
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/30132" xsd:anyURI
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/30193" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33059" xsd:anyURI
 
 [Term]
 id: GO:0008721
@@ -88738,13 +88810,13 @@
 
 [Term]
 id: GO:0008730
-name: L(+)-tartrate dehydratase activity
+name: L-tartrate dehydratase activity
 namespace: molecular_function
 def: "Catalysis of the reaction: L-tartrate = H2O + oxaloacetate." [EC:4.2.1.32, RHEA:15413]
 synonym: "(R,R)-tartrate hydro-lyase (oxaloacetate-forming)" RELATED [EC:4.2.1.32]
 synonym: "(R,R)-tartrate hydro-lyase activity" RELATED [EC:4.2.1.32]
+synonym: "L(+)-tartrate dehydratase activity" EXACT []
 synonym: "L-(+)-tartaric acid dehydratase activity" RELATED [EC:4.2.1.32]
-synonym: "L-tartrate dehydratase activity" RELATED [EC:4.2.1.32]
 synonym: "tartaric acid dehydrase activity" RELATED [EC:4.2.1.32]
 synonym: "tartrate dehydratase activity" RELATED [EC:4.2.1.32]
 xref: EC:4.2.1.32
@@ -88755,6 +88827,7 @@
 property_value: skos:exactMatch EC:4.2.1.32
 property_value: skos:exactMatch RHEA:15413
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/30193" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33059" xsd:anyURI
 
 [Term]
 id: GO:0008732
@@ -88808,9 +88881,10 @@
 
 [Term]
 id: GO:0008735
-name: L-carnitine CoA-transferase activity
+name: (R)-carnitine CoA-transferase activity
 namespace: molecular_function
-def: "Catalysis of the reactions: (E)-4-(trimethylammonio)but-2-enoyl-CoA + L-carnitine = (E)-4-(trimethylammonio)but-2-enoate + L-carnitinyl-CoA and 4-trimethylammoniobutanoyl-CoA + L-carnitine = 4-trimethylammoniobutanoate + L-carnitinyl-CoA." [EC:2.8.3.21, PMID:7815937, PMID:8188598]
+def: "Catalysis of the reactions: (E)-4-(trimethylammonio)but-2-enoyl-CoA + (R)-carnitine = (E)-4-(trimethylammonio)but-2-enoate + (R)-carnitinyl-CoA and 4-trimethylammoniobutanoyl-CoA + (R)-carnitine = 4-trimethylammoniobutanoate + (R)-carnitinyl-CoA." [EC:2.8.3.21, PMID:7815937, PMID:8188598]
+synonym: "L-carnitine CoA-transferase activity" EXACT []
 synonym: "L-carnitine dehydratase activity" EXACT []
 synonym: "L-carnitine hydro-lyase [4-(trimethylammonio)but-2-enoate-forming]" RELATED []
 synonym: "L-carnitine hydro-lyase activity" RELATED []
@@ -88822,6 +88896,7 @@
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/23098" xsd:anyURI
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/23472" xsd:anyURI
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/30910" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33059" xsd:anyURI
 
 [Term]
 id: GO:0008736
@@ -90102,9 +90177,10 @@
 id: GO:0008809
 name: carnitine racemase activity
 namespace: molecular_function
-def: "Catalysis of the reaction: D-carnitine = L-carnitine." [MetaCyc:CARNRACE-RXN]
+def: "Catalysis of the reaction: (S)-carnitine = (R)-carnitine." [MetaCyc:CARNRACE-RXN]
 xref: MetaCyc:CARNRACE-RXN
 is_a: GO:0016856 ! racemase and epimerase activity, acting on hydroxy acids and derivatives
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33059" xsd:anyURI
 
 [Term]
 id: GO:0008810
@@ -90359,7 +90435,7 @@
 name: obsolete crotonobetaine/carnitine-CoA ligase activity
 namespace: molecular_function
 def: "OBSOLETE. (Was not defined before being made obsolete)." [GOC:ai]
-comment: This term was made obsolete because it represents a bifunctional gene product.
+comment: This term was made obsolete because it was not defined becore obsoletion and was misused.
 synonym: "crotonobetaine/carnitine-CoA ligase activity" EXACT []
 is_obsolete: true
 consider: GO:0051108
@@ -90724,7 +90800,7 @@
 xref: MetaCyc:DIHYDROFOLATESYNTH-RXN
 xref: RHEA:23584
 is_a: GO:0016881 ! acid-amino acid ligase activity
-relationship: part_of GO:0006761 ! dihydrofolate biosynthetic process
+relationship: part_of GO:0046654 ! tetrahydrofolate biosynthetic process
 property_value: skos:exactMatch EC:6.3.2.12
 property_value: skos:exactMatch RHEA:23584
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/30193" xsd:anyURI
@@ -92077,12 +92153,13 @@
 
 [Term]
 id: GO:0008924
-name: L-malate dehydrogenase (quinone) activity
+name: (S)-malate dehydrogenase (quinone) activity
 namespace: molecular_function
 def: "Catalysis of the reaction: (S)-malate + a quinone = oxaloacetate + a quinol. Vitamin K (menaquinone) and several other quinones can act as acceptors." [PMID:234747, RHEA:46012]
 synonym: "(S)-malate:(quinone) oxidoreductase activity" RELATED [EC:1.1.5.4]
 synonym: "(S)-malate:quinone oxidoreductase activity" RELATED [EC:1.1.5.4]
 synonym: "FAD-dependent malate dehydrogenase activity" RELATED [EC:1.1.5.4]
+synonym: "L-malate dehydrogenase (quinone) activity" EXACT []
 synonym: "MQO activity" BROAD [EC:1.1.5.4]
 xref: EC:1.1.5.4
 xref: MetaCyc:MALATE-DEHYDROGENASE-ACCEPTOR-RXN
@@ -92102,6 +92179,7 @@
 property_value: skos:narrowMatch RHEA:30095
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/28070" xsd:anyURI
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/28526" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33059" xsd:anyURI
 
 [Term]
 id: GO:0008925
@@ -92685,10 +92763,10 @@
 id: GO:0008963
 name: phospho-N-acetylmuramoyl-pentapeptide-transferase activity
 namespace: molecular_function
-def: "Catalysis of the reaction: di-trans,octa-cis-undecaprenyl phosphate + UDP-N-acetyl-alpha-D-muramoyl-L-alanyl-gamma-D-glutamyl-L-lysyl-D-alanyl-D-alanine = Mur2Ac(oyl-L-Ala-gamma-D-Glu-L-Lys-D-Ala-D-Ala)-di-trans,octa-cis-undecaprenyl diphosphate + UMP." [RHEA:21920]
-comment: Note that EC classifies all three 'UDP-N-acetylmuramoyl-L-alanyl-D-glutamyl-meso-2,6-diaminopimelyl-D-alanyl-D-alanine:undecaprenyl-phosphate transferase activity ; GO:0051992' and 'phospho-N-acetylmuramoyl-pentapeptide-transferase activity ; GO:0008963' under EC:2.7.8.13.
+def: "Catalysis of the reaction: di-trans,octa-cis-undecaprenyl phosphate + UDP-N-acetyl-alpha-D-muramoyl-pentapeptide = di-trans,octa-cis-undecaprenyl diphospho-N-acetyl-alpha-D-muramoyl-pentapeptide + UMP." [EC:2.7.8.13, PMID:15131133]
+comment: This term covers any stem peptide. The third residue of the L-alanyl-gamma-D-glutamyl-X-D-alanyl-D-alanine stem peptide is L-lysine in most Gram-positive bacteria and meso-2,6-diaminopimelate in Gram-negative and some Gram-positive bacteria. For the meso-2,6-diaminopimelate-specific activity, consider GO:0051992.
 subset: goslim_chembl
-synonym: "MraY transferase activity" NARROW [EC:2.7.8.13]
+synonym: "MraY transferase activity" RELATED [EC:2.7.8.13]
 synonym: "phospho-MurNAc-pentapeptide transferase activity" RELATED [EC:2.7.8.13]
 synonym: "phospho-N-acetylmuramoyl pentapeptide translocase activity" RELATED [EC:2.7.8.13]
 synonym: "phospho-NAc-muramoyl-pentapeptide translocase (UMP) activity" RELATED [EC:2.7.8.13]
@@ -92700,12 +92778,14 @@
 synonym: "UDP-MurNAc-L-Ala-D-gamma-Glu-L-Lys-D-Ala-D-Ala:C(55)-isoprenoid alcohol transferase activity" RELATED [EC:2.7.8.13]
 synonym: "UDP-MurNAc-L-Ala-D-gamma-Glu-L-Lys-D-Ala-D-Ala:C55-isoprenoid alcohol transferase activity" RELATED [EC:2.7.8.13]
 synonym: "UDP-MurNAc-pentapeptide phosphotransferase activity" RELATED [EC:2.7.8.13]
+xref: EC:2.7.8.13
 xref: MetaCyc:RXN-8975
 xref: RHEA:21920
 is_a: GO:0016780 ! phosphotransferase activity, for other substituted phosphate groups
-property_value: skos:broadMatch EC:2.7.8.13
-property_value: skos:exactMatch RHEA:21920
+property_value: skos:exactMatch EC:2.7.8.13
+property_value: skos:narrowMatch RHEA:21920
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/28070" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32882" xsd:anyURI
 
 [Term]
 id: GO:0008964
@@ -96675,14 +96755,16 @@
 
 [Term]
 id: GO:0009256
-name: 10-formyltetrahydrofolate metabolic process
+name: obsolete 10-formyltetrahydrofolate metabolic process
 namespace: biological_process
-def: "The chemical reactions and pathways involving 10-formyltetrahydrofolate, the formylated derivative of tetrahydrofolate." [GOC:ai]
+def: "OBSOLETE. The chemical reactions and pathways involving 10-formyltetrahydrofolate, the formylated derivative of tetrahydrofolate." [GOC:ai]
+comment: The reason for obsoletion is that this term represents a molecular function.
 synonym: "10-formyl-THF metabolic process" EXACT []
 synonym: "10-formyl-THF metabolism" EXACT []
 synonym: "10-formyltetrahydrofolate metabolism" EXACT []
-is_a: GO:0043648 ! dicarboxylic acid metabolic process
-is_a: GO:0046653 ! tetrahydrofolate metabolic process
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33022" xsd:anyURI
+is_obsolete: true
+consider: GO:0035999
 
 [Term]
 id: GO:0009257
@@ -96703,17 +96785,20 @@
 
 [Term]
 id: GO:0009258
-name: 10-formyltetrahydrofolate catabolic process
+name: obsolete 10-formyltetrahydrofolate catabolic process
 namespace: biological_process
-def: "The chemical reactions and pathways resulting in the breakdown of 10-formyltetrahydrofolate, the formylated derivative of tetrahydrofolate." [GOC:ai]
+def: "OBSOLETE. The chemical reactions and pathways resulting in the breakdown of 10-formyltetrahydrofolate, the formylated derivative of tetrahydrofolate." [GOC:ai]
+comment: The reason for obsoletion is that this term represents a molecular function.
 synonym: "10-formyl-THF catabolic process" EXACT []
 synonym: "10-formyl-THF catabolism" EXACT []
 synonym: "10-formyltetrahydrofolate breakdown" EXACT []
 synonym: "10-formyltetrahydrofolate catabolism" EXACT []
 synonym: "10-formyltetrahydrofolate degradation" EXACT []
-is_a: GO:0009256 ! 10-formyltetrahydrofolate metabolic process
-is_a: GO:0009397 ! folic acid-containing compound catabolic process
-is_a: GO:0043649 ! dicarboxylic acid catabolic process
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33022" xsd:anyURI
+is_obsolete: true
+consider: GO:0008864
+consider: GO:0016155
+consider: GO:0035999
 
 [Term]
 id: GO:0009259
@@ -97157,7 +97242,9 @@
 comment: This terms was obsoleted because it represents a molecular function as a biological process.
 synonym: "protein amino acid biotinylation" EXACT [GOC:bf]
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/23146" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32672" xsd:anyURI
 is_obsolete: true
+consider: GO:0004077
 
 [Term]
 id: GO:0009306
@@ -97994,48 +98081,50 @@
 
 [Term]
 id: GO:0009396
-name: folic acid-containing compound biosynthetic process
+name: folate-containing compound biosynthetic process
 namespace: biological_process
-def: "The chemical reactions and pathways resulting in the formation of folic acid and its derivatives." [GOC:ai]
+def: "The chemical reactions and pathways resulting in the formation of folate and its derivatives." [GOC:ai]
 synonym: "folate and derivative biosynthesis" EXACT []
 synonym: "folate and derivative biosynthetic process" EXACT []
 synonym: "folate-containing compound biosynthesis" EXACT []
-synonym: "folate-containing compound biosynthetic process" EXACT []
-synonym: "folic acid and derivative biosynthesis" EXACT []
-synonym: "folic acid and derivative biosynthetic process" EXACT []
-synonym: "folic acid-containing compound anabolism" EXACT []
-synonym: "folic acid-containing compound biosynthesis" EXACT []
-synonym: "folic acid-containing compound formation" EXACT []
-synonym: "folic acid-containing compound synthesis" EXACT []
+synonym: "folic acid and derivative biosynthesis" RELATED []
+synonym: "folic acid and derivative biosynthetic process" RELATED []
+synonym: "folic acid-containing compound anabolism" RELATED []
+synonym: "folic acid-containing compound biosynthesis" RELATED []
+synonym: "folic acid-containing compound biosynthetic process" RELATED []
+synonym: "folic acid-containing compound formation" RELATED []
+synonym: "folic acid-containing compound synthesis" RELATED []
 synonym: "vitamin B9 and derivative biosynthesis" EXACT []
 synonym: "vitamin B9 and derivative biosynthetic process" EXACT []
 synonym: "vitamin M and derivative biosynthesis" EXACT []
 synonym: "vitamin M and derivative biosynthetic process" EXACT []
-is_a: GO:0006760 ! folic acid-containing compound metabolic process
+is_a: GO:0006760 ! folate-containing compound metabolic process
 is_a: GO:0042398 ! modified amino acid biosynthetic process
 is_a: GO:0042559 ! pteridine-containing compound biosynthetic process
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33117" xsd:anyURI
 
 [Term]
 id: GO:0009397
-name: folic acid-containing compound catabolic process
+name: folate-containing compound catabolic process
 namespace: biological_process
-def: "The chemical reactions and pathways resulting in the breakdown of folic acid and its derivatives." [GOC:ai]
+def: "The chemical reactions and pathways resulting in the breakdown of folate and its derivatives." [GOC:ai]
 synonym: "folate and derivative catabolic process" EXACT []
 synonym: "folate and derivative catabolism" EXACT []
-synonym: "folate-containing compound catabolic process" EXACT []
 synonym: "folate-containing compound catabolism" EXACT []
-synonym: "folic acid and derivative catabolic process" EXACT []
-synonym: "folic acid and derivative catabolism" EXACT []
-synonym: "folic acid-containing compound breakdown" EXACT []
-synonym: "folic acid-containing compound catabolism" EXACT []
-synonym: "folic acid-containing compound degradation" EXACT []
+synonym: "folic acid and derivative catabolic process" RELATED []
+synonym: "folic acid and derivative catabolism" RELATED []
+synonym: "folic acid-containing compound breakdown" RELATED []
+synonym: "folic acid-containing compound catabolic process" RELATED []
+synonym: "folic acid-containing compound catabolism" RELATED []
+synonym: "folic acid-containing compound degradation" RELATED []
 synonym: "vitamin B9 and derivative catabolic process" EXACT []
 synonym: "vitamin B9 and derivative catabolism" EXACT []
 synonym: "vitamin M and derivative catabolic process" EXACT []
 synonym: "vitamin M and derivative catabolism" EXACT []
-is_a: GO:0006760 ! folic acid-containing compound metabolic process
+is_a: GO:0006760 ! folate-containing compound metabolic process
 is_a: GO:0042219 ! modified amino acid catabolic process
 is_a: GO:0042560 ! pteridine-containing compound catabolic process
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33117" xsd:anyURI
 
 [Term]
 id: GO:0009398
@@ -108739,7 +108828,9 @@
 synonym: "histone H3K36me" EXACT [GOC:tb]
 synonym: "histone lysine H3 K36 methylation" EXACT [GOC:tb]
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/24294" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32672" xsd:anyURI
 is_obsolete: true
+consider: GO:0046975
 
 [Term]
 id: GO:0010453
@@ -114441,30 +114532,29 @@
 
 [Term]
 id: GO:0010998
-name: regulation of translational initiation by eIF2 alpha phosphorylation
+name: obsolete regulation of translational initiation by eIF2 alpha phosphorylation
 namespace: biological_process
-def: "Any process that modulates the frequency, rate or extent of translation initiation in response to stress by the phosphorylation of eIF2 alpha." [GOC:BHF, GOC:dph, GOC:hjd, GOC:tb]
-comment: Consider also annotating to 'eukaryotic translation initiation factor 2alpha kinase activity ; GO:0004694'.
-subset: gocheck_obsoletion_candidate
+def: "OBSOLETE. Any process that modulates the frequency, rate or extent of translation initiation in response to stress by the phosphorylation of eIF2 alpha." [GOC:BHF, GOC:dph, GOC:hjd, GOC:tb]
+comment: The reason for obsoletion is that this term represents a molecular function.
 synonym: "eIF2 alpha phosphorylation in response to stress" EXACT [GOC:bf]
 synonym: "regulation of translational initiation by eIF2 alpha phosphorylation in response to stress" EXACT [GOC:bf]
-is_a: GO:0006468 ! protein phosphorylation
-is_a: GO:0043558 ! regulation of translational initiation in response to stress
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32615" xsd:anyURI
+is_obsolete: true
+replaced_by: GO:0140467
+consider: GO:0004694
 created_by: tb
 creation_date: 2009-06-10T11:27:47Z
 
 [Term]
 id: GO:0010999
-name: regulation of eIF2 alpha phosphorylation by heme
+name: obsolete regulation of eIF2 alpha phosphorylation by heme
 namespace: biological_process
-def: "Any process that modulates the rate, frequency, or extent of eIF2 alpha phosphorylation as a result of heme levels." [GOC:BHF, GOC:dph, GOC:tb]
-subset: gocheck_obsoletion_candidate
+def: "OBSOLETE. Any process that modulates the rate, frequency, or extent of eIF2 alpha phosphorylation as a result of heme levels." [GOC:BHF, GOC:dph, GOC:tb]
+comment: The reason for obsoletion is that this term represents a molecular function.
 xref: Reactome:R-HSA-9648895 "Response of EIF2AK1 (HRI) to heme deficiency"
-is_a: GO:0001932 ! regulation of protein phosphorylation
-is_a: GO:0006446 ! regulation of translational initiation
-is_a: GO:0080135 ! regulation of cellular response to stress
-relationship: regulates GO:0010998 ! regulation of translational initiation by eIF2 alpha phosphorylation
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/28278" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32615" xsd:anyURI
+is_obsolete: true
 created_by: tb
 creation_date: 2009-06-10T11:42:10Z
 
@@ -118444,12 +118534,13 @@
 id: GO:0015129
 name: lactate transmembrane transporter activity
 namespace: molecular_function
-def: "Enables the transfer of lactate from one side of a membrane to the other. Lactate is 2-hydroxypropanoate, CH3-CHOH-COOH; L(+)-lactate is formed by anaerobic glycolysis in animal tissues, and DL-lactate is found in sour milk, molasses and certain fruit juices." [GOC:ai, ISBN:0198506732]
+def: "Enables the transfer of lactate from one side of a membrane to the other. Lactate is 2-hydroxypropanoate, CH3-CHOH-COOH; (S)-lactate is formed by anaerobic glycolysis in animal tissues, and racemic (RS)-lactate is found in sour milk, molasses and certain fruit juices." [GOC:ai, ISBN:0198506732]
 synonym: "monocarboxylate (lactate, pyruvate, mevalonate) uptake/efflux porter activity" RELATED []
 is_a: GO:0008028 ! monocarboxylic acid transmembrane transporter activity
 relationship: part_of GO:0035873 ! lactate transmembrane transport
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/24076" xsd:anyURI
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/27521" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33059" xsd:anyURI
 
 [Term]
 id: GO:0015130
@@ -119317,13 +119408,15 @@
 
 [Term]
 id: GO:0015227
-name: O-acyl-L-carnitine transmembrane transporter activity
+name: O-acyl-(R)-carnitine transmembrane transporter activity
 namespace: molecular_function
-def: "Enables the transfer of O-acyl-L-carnitine from one side of a membrane to the other." [GOC:ai]
+def: "Enables the transfer of O-acyl-(R)-carnitine from one side of a membrane to the other." [GOC:ai]
 synonym: "acylcarnitine transporter activity" BROAD []
+synonym: "O-acyl-L-carnitine transmembrane transporter activity" EXACT []
 is_a: GO:0015651 ! quaternary ammonium group transmembrane transporter activity
-relationship: part_of GO:1902616 ! O-acyl-L-carnitine transmembrane transport
+relationship: part_of GO:1902616 ! O-acyl-(R)-carnitine transmembrane transport
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32916" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33059" xsd:anyURI
 
 [Term]
 id: GO:0015228
@@ -124050,9 +124143,10 @@
 id: GO:0015727
 name: lactate transport
 namespace: biological_process
-def: "The directed movement of lactate into, out of or within a cell, or between cells, by means of some agent such as a transporter or pore. Lactate is 2-hydroxypropanoate, CH3-CHOH-COOH; L(+)-lactate is formed by anaerobic glycolysis in animal tissues, and DL-lactate is found in sour milk, molasses and certain fruit juices." [GOC:ai, ISBN:0198506732]
+def: "The directed movement of lactate into, out of or within a cell, or between cells, by means of some agent such as a transporter or pore. Lactate is 2-hydroxypropanoate, CH3-CHOH-COOH; (S)-lactate is formed by anaerobic glycolysis in animal tissues, and racemic (RS)-lactate is found in sour milk, molasses and certain fruit juices." [GOC:ai, ISBN:0198506732]
 is_a: GO:0015718 ! monocarboxylic acid transport
 is_a: GO:0015850 ! organic hydroxy compound transport
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33059" xsd:anyURI
 
 [Term]
 id: GO:0015728
@@ -125942,12 +126036,19 @@
 subset: goslim_pir
 synonym: "methane biosynthesis" BROAD []
 synonym: "methane biosynthetic process" BROAD []
+xref: MetaCyc:METH-ACETATE-PWY
+xref: MetaCyc:METHANOGENESIS-PWY
+xref: MetaCyc:METHFORM-PWY
 xref: UM-BBD_pathwayID:meth
 xref: Wikipedia:Methanogenesis
 is_a: GO:0009061 ! anaerobic respiration
 is_a: GO:0015947 ! methane metabolic process
 is_a: GO:0015975 ! energy derivation by oxidation of reduced inorganic compounds
+property_value: skos:narrowMatch MetaCyc:METH-ACETATE-PWY
+property_value: skos:narrowMatch MetaCyc:METHANOGENESIS-PWY
+property_value: skos:narrowMatch MetaCyc:METHFORM-PWY
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32902" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32905" xsd:anyURI
 
 [Term]
 id: GO:0015949
@@ -126537,8 +126638,10 @@
 id: GO:0016015
 name: morphogen activity
 namespace: molecular_function
-def: "Acts as a trigger for a pattern specification process when present at a specific concentration within a gradient." [GOC:curators]
+def: "A receptor ligand activity in which the ligand, distributed as a concentration gradient across a field of cells, activates its receptor in a concentration-dependent manner, so that cells at different positions adopt distinct fates." [PMID:14757636, PMID:21801015]
+comment: Secreted proteins that bind and inhibit a morphogen, such as DAN-family BMP antagonists, should be annotated to GO:0141069 receptor ligand inhibitor activity.
 is_a: GO:0048018 ! receptor ligand activity
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33068" xsd:anyURI
 
 [Term]
 id: GO:0016016
@@ -128836,7 +128939,8 @@
 id: GO:0016226
 name: iron-sulfur cluster assembly
 namespace: biological_process
-def: "The incorporation of iron and exogenous sulfur into a metallo-sulfur cluster." [GOC:jl, GOC:mah, GOC:pde, GOC:vw]
+def: "The formation of an iron-sulfur cluster as part of the maturation of an iron-sulfur protein." [GOC:jl, GOC:mah, GOC:pde, GOC:vw, PMID:31935115, PMID:33007329]
+comment: Iron-sulfur clusters are assembled by the ISC, SUF or NIF machineries in prokaryotes, and by the ISC (mitochondria), SUF (plastids) and CIA (cytosol) machineries in eukaryotes.
 subset: goslim_metagenomics
 subset: goslim_pombe
 synonym: "iron-sulfur cluster biosynthesis" RELATED []
@@ -128844,6 +128948,7 @@
 xref: Reactome:R-HSA-1362409 "Mitochondrial iron-sulfur cluster biogenesis"
 xref: Reactome:R-HSA-2564830 "Cytosolic iron-sulfur cluster assembly"
 is_a: GO:0031163 ! metallo-sulfur cluster assembly
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/29551" xsd:anyURI
 
 [Term]
 id: GO:0016227
@@ -131066,14 +131171,15 @@
 
 [Term]
 id: GO:0016482
-name: cytosolic transport
+name: obsolete cytosolic transport
 namespace: biological_process
-def: "The directed movement of substances or organelles within the cytosol." [GOC:ai]
-is_a: GO:0046907 ! intracellular transport
-intersection_of: GO:0006810 ! transport
-intersection_of: occurs_in GO:0005829 ! cytosol
-relationship: occurs_in GO:0005829 ! cytosol
+def: "OBSOLETE. The directed movement of substances or organelles within the cytosol." [GOC:ai]
+comment: The reason for obsoletion is that this term is an unnecessary grouping term.
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/26386" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32113" xsd:anyURI
+is_obsolete: true
+consider: GO:0046907
+consider: GO:0099636
 
 [Term]
 id: GO:0016483
@@ -131286,15 +131392,14 @@
 
 [Term]
 id: GO:0016505
-name: peptidase activator activity involved in apoptotic process
+name: obsolete peptidase activator activity involved in apoptotic process
 namespace: molecular_function
-def: "Binds to and increases the activity of a peptidase that is involved in the apoptotic process." [GOC:BHF, GOC:mah, GOC:mtg_apoptosis, GOC:rl]
-comment: This term should only be used in cases when the regulator directly interacts with the enzyme and does not itself catalyze a covalent modification of it, such as phosphorylation or proteolytic cleavage.
+def: "OBSOLETE. Binds to and increases the activity of a peptidase that is involved in the apoptotic process." [GOC:BHF, GOC:mah, GOC:mtg_apoptosis, GOC:rl]
+comment: The reason for obsoletion is that this term is pre-composed and should be represented as a GO-CAM model.
 synonym: "apoptotic protease activator activity" NARROW []
-is_a: GO:0016504 ! peptidase activator activity
-intersection_of: GO:0016504 ! peptidase activator activity
-intersection_of: part_of GO:0006915 ! apoptotic process
-relationship: part_of GO:0006915 ! apoptotic process
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33099" xsd:anyURI
+is_obsolete: true
+replaced_by: GO:0016504
 
 [Term]
 id: GO:0016506
@@ -131916,7 +132021,9 @@
 comment: This term was obsoleted because it represents a molecular function.
 xref: Wikipedia:Histone#Histone_modifications_in_chromatin_regulation
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/24294" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32672" xsd:anyURI
 is_obsolete: true
+consider: GO:0140993
 
 [Term]
 id: GO:0016571
@@ -131926,7 +132033,9 @@
 comment: This term was obsoleted because it represents a molecular function.
 xref: Wikipedia:Histone_methylation
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/24294" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32672" xsd:anyURI
 is_obsolete: true
+consider: GO:0042054
 
 [Term]
 id: GO:0016572
@@ -131944,7 +132053,9 @@
 def: "OBSOLETE. The modification of a histone by the addition of an acetyl group." [GOC:ai]
 comment: This term was obsoleted because it represents a molecular function.
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/24294" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32672" xsd:anyURI
 is_obsolete: true
+consider: GO:0004402
 
 [Term]
 id: GO:0016574
@@ -131964,7 +132075,9 @@
 def: "OBSOLETE. The modification of histones by removal of acetyl groups." [GOC:ai]
 comment: This term was obsoleted because it represents a molecular function.
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/24294" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32672" xsd:anyURI
 is_obsolete: true
+consider: GO:0004407
 
 [Term]
 id: GO:0016576
@@ -131983,7 +132096,9 @@
 def: "OBSOLETE. The modification of histones by removal of methyl groups." [GOC:ai]
 comment: This term was obsoleted because it represents a molecular function.
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/24294" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32672" xsd:anyURI
 is_obsolete: true
+consider: GO:0032452
 
 [Term]
 id: GO:0016578
@@ -132382,7 +132497,7 @@
 id: GO:0016618
 name: hydroxypyruvate reductase [NAD(P)H] activity
 namespace: molecular_function
-def: "Catalysis of the reaction: (R)-glycerate + NAD(P)+ = 3-hydroxypyruvate + NAD(P)H + H+." [EC:1.1.1.81]
+def: "Catalysis of the reaction: D-glycerate + NAD(P)+ = 3-hydroxypyruvate + NAD(P)H + H+." [EC:1.1.1.81]
 synonym: "beta-hydroxypyruvate reductase activity" RELATED [EC:1.1.1.81]
 synonym: "D-glycerate dehydrogenase activity" RELATED [EC:1.1.1.81]
 synonym: "D-glycerate:NADP+ 2-oxidoreductase activity" RELATED [EC:1.1.1.81]
@@ -132394,6 +132509,7 @@
 property_value: skos:exactMatch EC:1.1.1.81
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/25789" xsd:anyURI
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/30193" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33059" xsd:anyURI
 
 [Term]
 id: GO:0016620
@@ -136323,7 +136439,7 @@
 id: GO:0016984
 name: ribulose-bisphosphate carboxylase activity
 namespace: molecular_function
-def: "Catalysis of the reaction: 2 (2R)-3-phosphoglycerate + 2 H+ = CO2 + D-ribulose 1,5-bisphosphate + H2O." [RHEA:23124]
+def: "Catalysis of the reaction: 2 3-phospho-D-glycerate + 2 H+ = CO2 + D-ribulose 1,5-bisphosphate + H2O." [RHEA:23124]
 synonym: "carboxydismutase activity" RELATED [EC:4.1.1.39]
 synonym: "D-ribulose 1,5-diphosphate carboxylase activity" EXACT [EC:4.1.1.39]
 synonym: "D-ribulose-1,5-bisphosphate carboxylase activity" EXACT [EC:4.1.1.39]
@@ -136343,6 +136459,7 @@
 is_a: GO:0016831 ! carboxy-lyase activity
 property_value: skos:exactMatch EC:4.1.1.39
 property_value: skos:exactMatch RHEA:23124
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33059" xsd:anyURI
 
 [Term]
 id: GO:0016985
@@ -136567,6 +136684,7 @@
 def: "The chemical reactions and pathways involving an antibiotic, a substance produced by or derived from certain fungi, bacteria, and other organisms, that can destroy or inhibit the growth of other microorganisms." [GOC:cab2]
 synonym: "antibiotic metabolism" EXACT []
 is_a: GO:0008152 ! metabolic process
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32988" xsd:anyURI
 
 [Term]
 id: GO:0017000
@@ -138509,15 +138627,14 @@
 
 [Term]
 id: GO:0017187
-name: peptidyl-glutamic acid carboxylation
+name: obsolete peptidyl-glutamic acid carboxylation
 namespace: biological_process
-def: "The gamma-carboxylation of peptidyl-glutamic acid; catalyzed by the vitamin K dependent gamma-glutamyl carboxylase." [RESID:AA0032]
-comment: See also the molecular function term 'gamma-glutamyl carboxylase activity ; GO:0008488'.
-subset: gocheck_obsoletion_candidate
+def: "OBSOLETE. The gamma-carboxylation of peptidyl-glutamic acid; catalyzed by the vitamin K dependent gamma-glutamyl carboxylase." [RESID:AA0032]
+comment: The reason for obsoletion is that this term represents a single-step reaction, which is a molecular function rather than a biological process.
 xref: Reactome:R-HSA-159854 "Gamma-carboxylation, transport, and amino-terminal cleavage of proteins"
-xref: RESID:AA0032
-is_a: GO:0018200 ! peptidyl-glutamic acid modification
-is_a: GO:0018214 ! protein carboxylation
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33078" xsd:anyURI
+is_obsolete: true
+consider: GO:0008488
 
 [Term]
 id: GO:0017188
@@ -138647,14 +138764,13 @@
 
 [Term]
 id: GO:0018002
-name: N-terminal peptidyl-glutamic acid acetylation
+name: obsolete N-terminal peptidyl-glutamic acid acetylation
 namespace: biological_process
-def: "The acetylation of the N-terminal glutamic acid of proteins to form the derivate acetyl-glutamic acid." [RESID:AA0044]
-comment: See also the molecular function term 'aspartate N-acetyltransferase activity ; GO:0017188'.
-subset: gocheck_obsoletion_candidate
-xref: RESID:AA0044
-is_a: GO:0006474 ! N-terminal protein amino acid acetylation
-is_a: GO:0018200 ! peptidyl-glutamic acid modification
+def: "OBSOLETE. The acetylation of the N-terminal glutamic acid of proteins to form the derivate acetyl-glutamic acid." [RESID:AA0044]
+comment: The reason for obsoletion is that this term represents a single-step reaction, which is a molecular function rather than a biological process.
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33078" xsd:anyURI
+is_obsolete: true
+consider: GO:1990190
 
 [Term]
 id: GO:0018003
@@ -139482,21 +139598,28 @@
 
 [Term]
 id: GO:0018094
-name: protein polyglycylation
+name: obsolete protein polyglycylation
 namespace: biological_process
-def: "The addition of glycyl units covalently bound to the gamma carboxyl group peptidyl-glutamic acid." [RESID:AA0201]
-subset: gocheck_obsoletion_candidate
-xref: RESID:AA0201
-is_a: GO:0018200 ! peptidyl-glutamic acid modification
+def: "OBSOLETE. The addition of glycyl units covalently bound to the gamma carboxyl group peptidyl-glutamic acid." [RESID:AA0201]
+comment: The reason for obsoletion is that this term represents a single-step reaction, which is a molecular function rather than a biological process.
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33078" xsd:anyURI
+is_obsolete: true
+consider: GO:0070735
+consider: GO:0070738
 
 [Term]
 id: GO:0018095
-name: protein polyglutamylation
+name: obsolete protein polyglutamylation
 namespace: biological_process
-def: "The addition of one or more alpha-linked glutamyl units to the gamma carboxyl group of peptidyl-glutamic acid." [RESID:AA0202]
-subset: gocheck_obsoletion_candidate
-xref: RESID:AA0202
-is_a: GO:0018200 ! peptidyl-glutamic acid modification
+def: "OBSOLETE. The addition of one or more alpha-linked glutamyl units to the gamma carboxyl group of peptidyl-glutamic acid." [RESID:AA0202]
+comment: The reason for obsoletion is that this term represents a single-step reaction, which is a molecular function rather than a biological process.
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33078" xsd:anyURI
+is_obsolete: true
+consider: GO:0070739
+consider: GO:0070740
+consider: GO:0106437
+consider: GO:0106438
+consider: GO:7770183
 
 [Term]
 id: GO:0018096
@@ -140531,11 +140654,12 @@
 
 [Term]
 id: GO:0018200
-name: peptidyl-glutamic acid modification
+name: obsolete peptidyl-glutamic acid modification
 namespace: biological_process
-def: "The modification of peptidyl-glutamic acid." [GOC:curators]
-subset: gocheck_obsoletion_candidate
-is_a: GO:0036211 ! protein modification process
+def: "OBSOLETE. The modification of peptidyl-glutamic acid." [GOC:curators]
+comment: The reason for obsoletion is that this term represents a single-step reaction, which is a molecular function rather than a biological process.
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33078" xsd:anyURI
+is_obsolete: true
 
 [Term]
 id: GO:0018201
@@ -141302,23 +141426,25 @@
 
 [Term]
 id: GO:0018282
-name: metal incorporation into metallo-sulfur cluster
+name: obsolete metal incorporation into metallo-sulfur cluster
 namespace: biological_process
-def: "The formation of a cluster of several metal atoms, including iron, nickel, molybdenum, vanadium, or copper, with one or more bridging (mu-bond) sulfur atoms; amino acids residues in proteins that may ligate the metal sulfur cluster are cysteine, histidine, aspartate, glutamate, serine and cysteine persulfide." [GOC:jsg]
-subset: gocheck_obsoletion_candidate
+def: "OBSOLETE. The formation of a cluster of several metal atoms, including iron, nickel, molybdenum, vanadium, or copper, with one or more bridging (mu-bond) sulfur atoms; amino acids residues in proteins that may ligate the metal sulfur cluster are cysteine, histidine, aspartate, glutamate, serine and cysteine persulfide." [GOC:jsg]
+comment: The reason for obsoletion is that this term is redundant with GO:0031163 metallo-sulfur cluster assembly and its children; the data can be accurately described using those terms.
 synonym: "metal incorporation into metallo-sulphur cluster" EXACT []
-is_a: GO:0036211 ! protein modification process
-relationship: part_of GO:0031163 ! metallo-sulfur cluster assembly
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33031" xsd:anyURI
+is_obsolete: true
+consider: GO:0031163
 
 [Term]
 id: GO:0018283
-name: iron incorporation into metallo-sulfur cluster
+name: obsolete iron incorporation into metallo-sulfur cluster
 namespace: biological_process
-def: "The incorporation of iron into a metallo-sulfur cluster." [GOC:ai]
-subset: gocheck_obsoletion_candidate
+def: "OBSOLETE. The incorporation of iron into a metallo-sulfur cluster." [GOC:ai]
+comment: The reason for obsoletion is that this term is redundant with GO:0031163 metallo-sulfur cluster assembly and its children; the data can be accurately described using those terms.
 synonym: "iron incorporation into metallo-sulphur cluster" EXACT []
-is_a: GO:0016226 ! iron-sulfur cluster assembly
-is_a: GO:0018282 ! metal incorporation into metallo-sulfur cluster
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33031" xsd:anyURI
+is_obsolete: true
+consider: GO:0016226
 
 [Term]
 id: GO:0018284
@@ -141348,7 +141474,7 @@
 synonym: "iron incorporation into iron-sulfur cluster via hexakis-L-cysteinyl triiron trisulfide" EXACT []
 synonym: "iron incorporation into iron-sulphur cluster via tris-L-cysteinyl triiron trisulphide" EXACT []
 is_obsolete: true
-consider: GO:0018283
+consider: GO:0016226
 
 [Term]
 id: GO:0018287
@@ -141372,12 +141498,14 @@
 
 [Term]
 id: GO:0018289
-name: molybdenum incorporation into metallo-sulfur cluster
+name: obsolete molybdenum incorporation into metallo-sulfur cluster
 namespace: biological_process
-def: "The incorporation of molybdenum into a metallo-sulfur cluster." [GOC:ai]
-subset: gocheck_obsoletion_candidate
+def: "OBSOLETE. The incorporation of molybdenum into a metallo-sulfur cluster." [GOC:ai]
+comment: The reason for obsoletion is that this term is redundant with GO:0031163 metallo-sulfur cluster assembly and its children; the data can be accurately described using those terms.
 synonym: "molybdenum incorporation into metallo-sulphur cluster" EXACT []
-is_a: GO:0018282 ! metal incorporation into metallo-sulfur cluster
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33031" xsd:anyURI
+is_obsolete: true
+consider: GO:0031163
 
 [Term]
 id: GO:0018290
@@ -141391,13 +141519,15 @@
 
 [Term]
 id: GO:0018291
-name: molybdenum incorporation into iron-sulfur cluster
+name: obsolete molybdenum incorporation into iron-sulfur cluster
 namespace: biological_process
-def: "The incorporation of molybdenum into an iron-sulfur cluster." [GOC:ai]
-subset: gocheck_obsoletion_candidate
+def: "OBSOLETE. The incorporation of molybdenum into an iron-sulfur cluster." [GOC:ai]
+comment: The reason for obsoletion is that this term is redundant with GO:0031163 metallo-sulfur cluster assembly and its children; the data can be accurately described using those terms.
 synonym: "molybdenum incorporation into iron-sulphur cluster" EXACT []
-is_a: GO:0016226 ! iron-sulfur cluster assembly
-is_a: GO:0018289 ! molybdenum incorporation into metallo-sulfur cluster
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33031" xsd:anyURI
+is_obsolete: true
+consider: GO:0016226
+consider: GO:0044593
 
 [Term]
 id: GO:0018292
@@ -141479,7 +141609,7 @@
 synonym: "iron incorporation into iron-sulfur cluster via hexakis-L-cysteinyl hexairon hexasulfide" EXACT []
 synonym: "iron incorporation into iron-sulphur cluster via hexakis-L-cysteinyl hexairon hexasulphide" EXACT []
 is_obsolete: true
-consider: GO:0018283
+consider: GO:0016226
 
 [Term]
 id: GO:0018301
@@ -141617,14 +141747,16 @@
 
 [Term]
 id: GO:0018315
-name: molybdenum incorporation into molybdenum-molybdopterin complex
+name: obsolete molybdenum incorporation into molybdenum-molybdopterin complex
 namespace: biological_process
 alt_id: GO:0042041
-def: "The incorporation of molybdenum into a molybdenum-molybdopterin complex." [GOC:ai]
-subset: gocheck_obsoletion_candidate
+def: "OBSOLETE. The incorporation of molybdenum into a molybdenum-molybdopterin complex." [GOC:ai]
+comment: The reason for obsoletion is that this term represents a molecular function.
 synonym: "molybdenum incorporation into metallo-pterin complex" EXACT []
-is_a: GO:0042040 ! metal incorporation into metallo-molybdopterin complex
-relationship: has_part GO:0061599 ! molybdopterin molybdotransferase activity
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33031" xsd:anyURI
+is_obsolete: true
+consider: GO:0006777
+consider: GO:0061599
 
 [Term]
 id: GO:0018316
@@ -142417,12 +142549,14 @@
 
 [Term]
 id: GO:0018414
-name: nickel incorporation into metallo-sulfur cluster
+name: obsolete nickel incorporation into metallo-sulfur cluster
 namespace: biological_process
-def: "The incorporation of nickel into a metallo-sulfur cluster." [GOC:ai]
-subset: gocheck_obsoletion_candidate
+def: "OBSOLETE. The incorporation of nickel into a metallo-sulfur cluster." [GOC:ai]
+comment: The reason for obsoletion is that this term is redundant with GO:0031163 metallo-sulfur cluster assembly and its children; the data can be accurately described using those terms.
 synonym: "nickel incorporation into metallo-sulphur cluster" EXACT []
-is_a: GO:0018282 ! metal incorporation into metallo-sulfur cluster
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33031" xsd:anyURI
+is_obsolete: true
+consider: GO:0031163
 
 [Term]
 id: GO:0018415
@@ -142554,21 +142688,25 @@
 
 [Term]
 id: GO:0018427
-name: copper incorporation into metallo-sulfur cluster
+name: obsolete copper incorporation into metallo-sulfur cluster
 namespace: biological_process
-def: "The incorporation of copper into a metallo-sulfur cluster." [GOC:ai]
-subset: gocheck_obsoletion_candidate
+def: "OBSOLETE. The incorporation of copper into a metallo-sulfur cluster." [GOC:ai]
+comment: The reason for obsoletion is that this term is redundant with GO:0031163 metallo-sulfur cluster assembly and its children; the data can be accurately described using those terms.
 synonym: "copper incorporation into metallo-sulphur cluster" EXACT []
-is_a: GO:0018282 ! metal incorporation into metallo-sulfur cluster
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33031" xsd:anyURI
+is_obsolete: true
+consider: GO:0031163
 
 [Term]
 id: GO:0018428
-name: copper incorporation into copper-sulfur cluster
+name: obsolete copper incorporation into copper-sulfur cluster
 namespace: biological_process
-def: "The incorporation of copper into a copper-sulfur cluster." [GOC:ai]
-subset: gocheck_obsoletion_candidate
+def: "OBSOLETE. The incorporation of copper into a copper-sulfur cluster." [GOC:ai]
+comment: The reason for obsoletion is that this term is redundant with GO:0031163 metallo-sulfur cluster assembly and its children; the data can be accurately described using those terms.
 synonym: "copper incorporation into copper-sulphur cluster" EXACT []
-is_a: GO:0018427 ! copper incorporation into metallo-sulfur cluster
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33031" xsd:anyURI
+is_obsolete: true
+consider: GO:0031163
 
 [Term]
 id: GO:0018429
@@ -146870,17 +147008,18 @@
 id: GO:0018773
 name: acetylpyruvate hydrolase activity
 namespace: molecular_function
-def: "Catalysis of the reaction: acetylpyruvate + H2O = acetate + H+ + pyruvate." [RHEA:16097]
+def: "Catalysis of the reaction: acetylpyruvate + H2O = acetate + pyruvate + H+." [RHEA:16097]
 synonym: "2,4-dioxopentanoate acetylhydrolase activity" RELATED [EC:3.7.1.6]
 xref: EC:3.7.1.6
 xref: KEGG_REACTION:R00324
 xref: MetaCyc:ACETYLPYRUVATE-HYDROLASE-RXN
 xref: RHEA:16097
 xref: UM-BBD_reactionID:r0095
-is_a: GO:0016823 ! hydrolase activity, acting on carbon-carbon bonds, in ketonic substances
+is_a: GO:0047621 ! acylpyruvate hydrolase activity
 property_value: skos:exactMatch EC:3.7.1.6
 property_value: skos:exactMatch RHEA:16097
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/30193" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33066" xsd:anyURI
 
 [Term]
 id: GO:0018774
@@ -151660,8 +151799,8 @@
 id: GO:0019172
 name: glyoxalase III activity
 namespace: molecular_function
-def: "Catalysis of the reaction: methylglyoxal + H2O = D-lactate + H+." [PMID:21696459, PMID:7848303, RHEA:27754]
-comment: Note that this term was reinstated from obsolete. Also note that this enzymatic activity converts methylglyoxal to D-lactate in a single glutathione (GSH)-independent step. The other known route for this conversion is the two-step GSH-dependent pathway catalyzed by EC:4.4.1.5 (lactoylglutathione lyase) and EC:3.1.2.6 (hydroxyacylglutathione hydrolase).
+def: "Catalysis of the reaction: methylglyoxal + H2O = (R)-lactate + H+." [PMID:21696459, PMID:7848303, RHEA:27754]
+comment: Note that this term was reinstated from obsolete. Also note that this enzymatic activity converts methylglyoxal to (R)-lactate in a single glutathione (GSH)-independent step. The other known route for this conversion is the two-step GSH-dependent pathway catalyzed by EC:4.4.1.5 (lactoylglutathione lyase) and EC:3.1.2.6 (hydroxyacylglutathione hydrolase).
 synonym: "(R)-lactate hydro-lyase" EXACT []
 synonym: "D-lactate dehydratase" EXACT []
 synonym: "glutathione-independent glyoxalase activity" RELATED []
@@ -151673,6 +151812,7 @@
 property_value: skos:exactMatch EC:4.2.1.130
 property_value: skos:exactMatch RHEA:27754
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/30193" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33059" xsd:anyURI
 
 [Term]
 id: GO:0019174
@@ -152295,7 +152435,7 @@
 id: GO:0019244
 name: pyruvate fermentation to lactate
 namespace: biological_process
-def: "The anaerobic chemical reactions and pathways resulting in the breakdown of pyruvate into D-lactate or L-lactate." [GOC:curators]
+def: "The anaerobic chemical reactions and pathways resulting in the breakdown of pyruvate into (R)-lactate or (S)-lactate." [GOC:curators]
 synonym: "lactate anabolism from pyruvate" EXACT []
 synonym: "lactate biosynthetic process from pyruvate" EXACT []
 synonym: "lactate formation from pyruvate" EXACT []
@@ -152307,6 +152447,7 @@
 property_value: skos:narrowMatch MetaCyc:PWY-5481
 property_value: skos:narrowMatch MetaCyc:PWY-8274
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/31679" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33059" xsd:anyURI
 
 [Term]
 id: GO:0019245
@@ -154056,42 +154197,45 @@
 synonym: "caprolactam degradation" EXACT []
 xref: MetaCyc:P621-PWY
 is_a: GO:0042178 ! xenobiotic catabolic process
-is_a: GO:0072340 ! lactam catabolic process
 
 [Term]
 id: GO:0019385
-name: methanogenesis, from acetate
+name: obsolete methanogenesis, from acetate
 namespace: biological_process
-def: "A methanogenesis process in which acetate is the substrate: the methyl group of acetate is reduced to methane and the carbonyl group is oxidized to carbon dioxide." [GOC:ai, PMID:29973922]
+def: "OBSOLETE. A methanogenesis process in which acetate is the substrate: the methyl group of acetate is reduced to methane and the carbonyl group is oxidized to carbon dioxide." [GOC:ai, PMID:29973922]
+comment: The reason for obsoletion is that this term represents a specific pathway variant, which is out of scope for GO.
 synonym: "methane biosynthesis from acetate" BROAD []
 synonym: "methane biosynthetic process from acetate" BROAD []
-xref: MetaCyc:METH-ACETATE-PWY
-is_a: GO:0006083 ! acetate metabolic process
-is_a: GO:0015948 ! methanogenesis
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32902" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32905" xsd:anyURI
+is_obsolete: true
+replaced_by: GO:0015948
 
 [Term]
 id: GO:0019386
-name: methanogenesis, from carbon dioxide
+name: obsolete methanogenesis, from carbon dioxide
 namespace: biological_process
-def: "A methanogenesis process in which carbon dioxide is reduced to methane, with electrons derived from the oxidation of hydrogen or formate." [GOC:ai, PMID:29973922]
+def: "OBSOLETE. A methanogenesis process in which carbon dioxide is reduced to methane, with electrons derived from the oxidation of hydrogen or formate." [GOC:ai, PMID:29973922]
+comment: The reason for obsoletion is that this term represents a specific pathway variant, which is out of scope for GO.
 synonym: "methane biosynthesis from carbon dioxide" BROAD []
 synonym: "methane biosynthetic process from carbon dioxide" BROAD []
-xref: MetaCyc:METHANOGENESIS-PWY
-is_a: GO:0015948 ! methanogenesis
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32902" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32905" xsd:anyURI
+is_obsolete: true
+replaced_by: GO:0015948
 
 [Term]
 id: GO:0019387
-name: methanogenesis, from methanol
+name: obsolete methanogenesis, from methanol
 namespace: biological_process
-def: "A methanogenesis process in which the methyl group of methanol is reduced to methane." [GOC:ai, PMID:29973922]
+def: "OBSOLETE. A methanogenesis process in which the methyl group of methanol is reduced to methane." [GOC:ai, PMID:29973922]
+comment: The reason for obsoletion is that this term represents a specific pathway variant, which is out of scope for GO.
 synonym: "methane biosynthesis from methanol" BROAD []
 synonym: "methane biosynthetic process from methanol" BROAD []
-xref: MetaCyc:METHFORM-PWY
-is_a: GO:0015945 ! methanol metabolic process
-is_a: GO:0015948 ! methanogenesis
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32902" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32905" xsd:anyURI
+is_obsolete: true
+replaced_by: GO:0015948
 
 [Term]
 id: GO:0019388
@@ -157751,16 +157895,18 @@
 
 [Term]
 id: GO:0019680
-name: L-methylmalonyl-CoA biosynthetic process
+name: (R)-methylmalonyl-CoA biosynthetic process
 namespace: biological_process
-def: "The chemical reactions and pathways resulting in the formation of L-methylmalonyl-CoA, the L-enantiomer of 2-carboxypropanoyl-CoA." [GOC:ai, GOC:jsg, GOC:mah]
+def: "The chemical reactions and pathways resulting in the formation of (R)-methylmalonyl-CoA, the (R)-enantiomer of 2-carboxypropanoyl-CoA." [GOC:ai, GOC:jsg, GOC:mah]
 synonym: "L-methylmalonyl-CoA anabolism" EXACT []
 synonym: "L-methylmalonyl-CoA biosynthesis" EXACT []
+synonym: "L-methylmalonyl-CoA biosynthetic process" EXACT []
 synonym: "L-methylmalonyl-CoA formation" EXACT []
 synonym: "L-methylmalonyl-CoA synthesis" EXACT []
 xref: MetaCyc:PWY0-43
-is_a: GO:0046491 ! L-methylmalonyl-CoA metabolic process
+is_a: GO:0046491 ! (R)-methylmalonyl-CoA metabolic process
 is_a: GO:0071616 ! acyl-CoA biosynthetic process
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33059" xsd:anyURI
 
 [Term]
 id: GO:0019681
@@ -165590,14 +165736,14 @@
 
 [Term]
 id: GO:0022007
-name: convergent extension involved in neural plate elongation
+name: obsolete convergent extension involved in neural plate elongation
 namespace: biological_process
-def: "The process of directed cell movement in the neural plate resulting in tissue elongation via intercalation of adjacent cells in an epithelial sheet at the midline, leading to narrowing and lengthening of the neural plate." [GO_REF:0000021, GOC:cls, GOC:dgh, GOC:dph, GOC:jid, PMID:13679871, PMID:15806586]
-is_a: GO:0060027 ! convergent extension involved in gastrulation
-is_a: GO:0060029 ! convergent extension involved in organogenesis
-intersection_of: GO:0060026 ! convergent extension
-intersection_of: part_of GO:0014022 ! neural plate elongation
-relationship: part_of GO:0014022 ! neural plate elongation
+def: "OBSOLETE. The process of directed cell movement in the neural plate resulting in tissue elongation via intercalation of adjacent cells in an epithelial sheet at the midline, leading to narrowing and lengthening of the neural plate." [GO_REF:0000021, GOC:cls, GOC:dgh, GOC:dph, GOC:jid, PMID:13679871, PMID:15806586]
+comment: The reason for obsoletion is that these terms are pre-composed and should be captured using GO-CAM or annotation extensions.
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32986" xsd:anyURI
+is_obsolete: true
+consider: GO:0014022
+consider: GO:0060026
 
 [Term]
 id: GO:0022008
@@ -168111,10 +168257,13 @@
 
 [Term]
 id: GO:0030043
-name: actin filament fragmentation
+name: obsolete actin filament fragmentation
 namespace: biological_process
-def: "The severing of actin filaments into numerous short fragments, usually mediated by actin severing proteins." [GOC:mah, ISBN:0815316194]
-is_a: GO:0030042 ! actin filament depolymerization
+def: "OBSOLETE. The severing of actin filaments into numerous short fragments, usually mediated by actin severing proteins." [GOC:mah, ISBN:0815316194]
+comment: The reason for obsoletion is that this term represents a molecular function.
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/18555" xsd:anyURI
+is_obsolete: true
+consider: GO:0003789
 
 [Term]
 id: GO:0030046
@@ -168271,10 +168420,11 @@
 
 [Term]
 id: GO:0030060
-name: L-malate dehydrogenase (NAD+) activity
+name: (S)-malate dehydrogenase (NAD+) activity
 namespace: molecular_function
 def: "Catalysis of the reaction: (S)-malate + NAD+ = oxaloacetate + NADH + H+." [RHEA:21432]
 synonym: "(S)-malate:NAD+ oxidoreductase activity" RELATED [EC:1.1.1.37]
+synonym: "L-malate dehydrogenase (NAD+) activity" EXACT []
 synonym: "L-malate-NAD+ oxidoreductase activity" RELATED [EC:1.1.1.37]
 synonym: "malate (NAD) dehydrogenase activity" RELATED [EC:1.1.1.37]
 synonym: "malic acid dehydrogenase activity" RELATED [EC:1.1.1.37]
@@ -168291,11 +168441,12 @@
 xref: MetaCyc:MALATE-DEH-RXN
 xref: RHEA:21432
 is_a: GO:0016615 ! malate dehydrogenase activity
-is_a: GO:0102443 ! L-2-hydroxycarboxylate dehydrogenase (NAD+) activity
+is_a: GO:0102443 ! (2S)-2-hydroxycarboxylate dehydrogenase (NAD+) activity
 property_value: skos:exactMatch EC:1.1.1.37
 property_value: skos:exactMatch RHEA:21432
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/30193" xsd:anyURI
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32501" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33059" xsd:anyURI
 
 [Term]
 id: GO:0030061
@@ -170826,9 +170977,11 @@
 id: GO:0030290
 name: sphingolipid activator protein activity
 namespace: molecular_function
-def: "Any of a group of peptide cofactors of enzymes for the lysosomal degradation of sphingolipids. They stimulate various enzymes, including glucosylceramidase, galactosylceramidase, cerebroside-sulfatase, alpha-galactosidase, beta-galactosidase, and sphingomyelin phosphodiesterase." [ISBN:0198506732]
+def: "Binding to and increasing the activity of a lysosomal sphingolipid hydrolase, such as glucosylceramidase, galactosylceramidase, cerebroside-sulfatase, alpha-galactosidase, beta-galactosidase or sphingomyelin phosphodiesterase." [ISBN:0198506732]
+comment: This term should only be used in cases when the regulator directly interacts with the enzyme and does not itself catalyze a covalent modification of it, such as phosphorylation or proteolytic cleavage. Activator proteins that act by extracting a lipid from a membrane and presenting it to the hydrolase should instead be annotated to GO:7770043 (lipid chaperone activity).
 synonym: "saposin" NARROW []
 is_a: GO:0008047 ! enzyme activator activity
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32973" xsd:anyURI
 
 [Term]
 id: GO:0030291
@@ -171180,9 +171333,10 @@
 id: GO:0030326
 name: embryonic limb morphogenesis
 namespace: biological_process
-def: "The process, occurring in the embryo, by which the anatomical structures of the limb are generated and organized. A limb is an appendage of an animal used for locomotion or grasping." [GOC:bf, GOC:jl, ISBN:0395825172]
+def: "The process, occurring in the embryo, by which the anatomical structures of a limb or paired fin are generated and organized. Limbs and paired fins are the paired appendages of jawed vertebrates that are attached to the pectoral or pelvic girdle, e.g. the arms and legs of tetrapods or the pectoral and pelvic fins of fish." [GOC:bf, GOC:jl, ISBN:0395825172]
 is_a: GO:0035108 ! limb morphogenesis
 is_a: GO:0035113 ! embryonic appendage morphogenesis
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/18641" xsd:anyURI
 
 [Term]
 id: GO:0030327
@@ -172271,10 +172425,10 @@
 synonym: "ascospore biosynthesis" EXACT []
 synonym: "spore formation" BROAD []
 synonym: "sporulation" BROAD []
-is_a: GO:0022413 ! reproductive process in single-celled organism
 is_a: GO:0043935 ! sexual sporulation resulting in formation of a cellular spore
 is_a: GO:0048468 ! cell development
 is_a: GO:1903046 ! meiotic cell cycle process
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32675" xsd:anyURI
 
 [Term]
 id: GO:0030438
@@ -173251,12 +173405,13 @@
 id: GO:0030547
 name: signaling receptor inhibitor activity
 namespace: molecular_function
-def: "Binds to and modulates the activity of a signaling receptor." [GOC:ceb]
+def: "Binds to and decreases the activity of a signaling receptor." [GOC:ceb]
 comment: This term should only be used in cases when the regulator directly interacts with its target and does not itself catalyze a covalent modification of it, such as phosphorylation or proteolytic cleavage.
 synonym: "receptor inhibitor activity" BROAD []
 is_a: GO:0030545 ! signaling receptor regulator activity
 is_a: GO:0140678 ! molecular function inhibitor activity
 relationship: negatively_regulates GO:0038023 ! signaling receptor activity
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/14275" xsd:anyURI
 
 [Term]
 id: GO:0030548
@@ -174357,7 +174512,6 @@
 synonym: "beta-lactam antibiotic formation" EXACT []
 synonym: "beta-lactam antibiotic synthesis" EXACT []
 is_a: GO:0017000 ! antibiotic biosynthetic process
-is_a: GO:0072339 ! lactam biosynthetic process
 
 [Term]
 id: GO:0030655
@@ -174368,7 +174522,6 @@
 synonym: "beta-lactam antibiotic catabolism" EXACT []
 synonym: "beta-lactam antibiotic degradation" EXACT []
 is_a: GO:0017001 ! antibiotic catabolic process
-is_a: GO:0072340 ! lactam catabolic process
 
 [Term]
 id: GO:0030656
@@ -174538,7 +174691,7 @@
 name: protein-macromolecule adaptor activity
 namespace: molecular_function
 def: "An adaptor activity that brings together two or more macromolecules in contact, permitting those molecules to function in a coordinated way. The adaptor can bring together two proteins, or a protein and another macromolecule such as a lipid or a nucleic acid." [GOC:bf, GOC:mah, GOC:vw]
-comment: Note that protein complex scaffolds should use GO:0140378 protein complex scaffold activity.
+comment: Note that protein complex scaffolds should use protein complex scaffold activity (GO:0140378). Factors that bind subunits or subcomplexes to help a complex assemble, and that are not part of the finished complex, should use protein-containing complex assembly chaperone activity (GO:7770176).
 subset: goslim_chembl
 subset: goslim_yeast
 synonym: "protein binding, bridging" EXACT []
@@ -180332,11 +180485,13 @@
 id: GO:0031163
 name: metallo-sulfur cluster assembly
 namespace: biological_process
-def: "The incorporation of a metal and exogenous sulfur into a metallo-sulfur cluster." [GOC:jl, GOC:mah, GOC:pde, GOC:vw]
+def: "The formation of a metal-sulfur cluster as part of the maturation of a metal-sulfur protein." [GOC:jl, GOC:mah, GOC:pde, GOC:vw, PMID:33007329]
 synonym: "metal-sulfur cluster assembly" EXACT [GOC:pr]
 synonym: "metallo-sulfur cluster biosynthesis" RELATED []
 synonym: "metallo-sulphur cluster assembly" EXACT []
 is_a: GO:0022607 ! cellular component assembly
+relationship: part_of GO:0051604 ! protein maturation
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/29551" xsd:anyURI
 
 [Term]
 id: GO:0031164
@@ -190039,9 +190194,8 @@
 namespace: cellular_component
 def: "A protein complex required for the loading of a structural maintenance of chromosome (SMC) complex, such as cohesin, condensin or SMC5/SMC6, onto DNA. Appears to be eukaryotically conserved." [GOC:curators, GOC:vw, PMID:10882066]
 synonym: "chromatin loading complex" RELATED []
-synonym: "cohesin loading complex" NARROW []
-synonym: "SCC2/SCC4 loading complex" NARROW []
 is_a: GO:0140513 ! nuclear protein-containing complex
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32678" xsd:anyURI
 
 [Term]
 id: GO:0032117
@@ -193724,87 +193878,83 @@
 
 [Term]
 id: GO:0032459
-name: regulation of protein oligomerization
+name: obsolete regulation of protein oligomerization
 namespace: biological_process
-def: "Any process that modulates the frequency, rate or extent of protein oligomerization." [GOC:mah]
-is_a: GO:0043254 ! regulation of protein-containing complex assembly
-intersection_of: GO:0065007 ! biological regulation
-intersection_of: regulates GO:0051259 ! protein complex oligomerization
-relationship: regulates GO:0051259 ! protein complex oligomerization
+def: "OBSOLETE. Any process that modulates the frequency, rate or extent of protein oligomerization." [GOC:mah]
+comment: The reason for obsoletion is that capturing the stoichiometry of protein interactions is not within the scope of GO.
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33004" xsd:anyURI
+is_obsolete: true
+consider: GO:0043254
 
 [Term]
 id: GO:0032460
-name: negative regulation of protein oligomerization
+name: obsolete negative regulation of protein oligomerization
 namespace: biological_process
-def: "Any process that stops, prevents, or reduces the frequency, rate or extent of protein oligomerization." [GOC:mah]
+def: "OBSOLETE. Any process that stops, prevents, or reduces the frequency, rate or extent of protein oligomerization." [GOC:mah]
+comment: The reason for obsoletion is that capturing the stoichiometry of protein interactions is not within the scope of GO.
 synonym: "down regulation of protein oligomerization" EXACT []
 synonym: "down-regulation of protein oligomerization" EXACT []
 synonym: "downregulation of protein oligomerization" EXACT []
 synonym: "inhibition of protein oligomerization" NARROW []
-is_a: GO:0031333 ! negative regulation of protein-containing complex assembly
-is_a: GO:0032459 ! regulation of protein oligomerization
-intersection_of: GO:0065007 ! biological regulation
-intersection_of: negatively_regulates GO:0051259 ! protein complex oligomerization
-relationship: negatively_regulates GO:0051259 ! protein complex oligomerization
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33004" xsd:anyURI
+is_obsolete: true
+consider: GO:0031333
 
 [Term]
 id: GO:0032461
-name: positive regulation of protein oligomerization
+name: obsolete positive regulation of protein oligomerization
 namespace: biological_process
-def: "Any process that activates or increases the frequency, rate or extent of protein oligomerization." [GOC:mah]
+def: "OBSOLETE. Any process that activates or increases the frequency, rate or extent of protein oligomerization." [GOC:mah]
+comment: The reason for obsoletion is that capturing the stoichiometry of protein interactions is not within the scope of GO.
 synonym: "activation of protein oligomerization" NARROW []
 synonym: "induction of protein oligomerization" RELATED []
 synonym: "stimulation of protein oligomerization" NARROW []
 synonym: "up regulation of protein oligomerization" EXACT []
 synonym: "up-regulation of protein oligomerization" EXACT []
 synonym: "upregulation of protein oligomerization" EXACT []
-is_a: GO:0031334 ! positive regulation of protein-containing complex assembly
-is_a: GO:0032459 ! regulation of protein oligomerization
-intersection_of: GO:0065007 ! biological regulation
-intersection_of: positively_regulates GO:0051259 ! protein complex oligomerization
-relationship: positively_regulates GO:0051259 ! protein complex oligomerization
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33004" xsd:anyURI
+is_obsolete: true
+consider: GO:0031334
 
 [Term]
 id: GO:0032462
-name: regulation of protein homooligomerization
+name: obsolete regulation of protein homooligomerization
 namespace: biological_process
-def: "Any process that modulates the frequency, rate or extent of protein homooligomerization." [GOC:mah]
-is_a: GO:0032459 ! regulation of protein oligomerization
-intersection_of: GO:0065007 ! biological regulation
-intersection_of: regulates GO:0051260 ! protein homooligomerization
-relationship: regulates GO:0051260 ! protein homooligomerization
+def: "OBSOLETE. Any process that modulates the frequency, rate or extent of protein homooligomerization." [GOC:mah]
+comment: The reason for obsoletion is that capturing the stoichiometry of protein interactions is not within the scope of GO.
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33004" xsd:anyURI
+is_obsolete: true
+consider: GO:0043254
 
 [Term]
 id: GO:0032463
-name: negative regulation of protein homooligomerization
+name: obsolete negative regulation of protein homooligomerization
 namespace: biological_process
-def: "Any process that stops, prevents, or reduces the frequency, rate or extent of protein homooligomerization." [GOC:mah]
+def: "OBSOLETE. Any process that stops, prevents, or reduces the frequency, rate or extent of protein homooligomerization." [GOC:mah]
+comment: The reason for obsoletion is that capturing the stoichiometry of protein interactions is not within the scope of GO.
 synonym: "down regulation of protein homooligomerization" EXACT []
 synonym: "down-regulation of protein homooligomerization" EXACT []
 synonym: "downregulation of protein homooligomerization" EXACT []
 synonym: "inhibition of protein homooligomerization" NARROW []
-is_a: GO:0032460 ! negative regulation of protein oligomerization
-is_a: GO:0032462 ! regulation of protein homooligomerization
-intersection_of: GO:0065007 ! biological regulation
-intersection_of: negatively_regulates GO:0051260 ! protein homooligomerization
-relationship: negatively_regulates GO:0051260 ! protein homooligomerization
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33004" xsd:anyURI
+is_obsolete: true
+consider: GO:0031333
 
 [Term]
 id: GO:0032464
-name: positive regulation of protein homooligomerization
+name: obsolete positive regulation of protein homooligomerization
 namespace: biological_process
-def: "Any process that activates or increases the frequency, rate or extent of protein homooligomerization." [GOC:mah]
+def: "OBSOLETE. Any process that activates or increases the frequency, rate or extent of protein homooligomerization." [GOC:mah]
+comment: The reason for obsoletion is that capturing the stoichiometry of protein interactions is not within the scope of GO.
 synonym: "activation of protein homooligomerization" NARROW []
 synonym: "induction of protein homooligomerization" RELATED []
 synonym: "stimulation of protein homooligomerization" NARROW []
 synonym: "up regulation of protein homooligomerization" EXACT []
 synonym: "up-regulation of protein homooligomerization" EXACT []
 synonym: "upregulation of protein homooligomerization" EXACT []
-is_a: GO:0032461 ! positive regulation of protein oligomerization
-is_a: GO:0032462 ! regulation of protein homooligomerization
-intersection_of: GO:0065007 ! biological regulation
-intersection_of: positively_regulates GO:0051260 ! protein homooligomerization
-relationship: positively_regulates GO:0051260 ! protein homooligomerization
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33004" xsd:anyURI
+is_obsolete: true
+consider: GO:0031334
 
 [Term]
 id: GO:0032465
@@ -201244,7 +201394,6 @@
 synonym: "clavulanic acid synthesis" EXACT []
 xref: Wikipedia:Clavulanic_acid
 is_a: GO:0072330 ! monocarboxylic acid biosynthetic process
-is_a: GO:0072339 ! lactam biosynthetic process
 
 [Term]
 id: GO:0033051
@@ -201316,9 +201465,10 @@
 id: GO:0033059
 name: cellular pigmentation
 namespace: biological_process
-def: "The deposition or aggregation of coloring matter in a cell." [GOC:mtg_MIT_16mar07]
+def: "The deposition, aggregation or dispersal of coloring matter in a cell." [GOC:mtg_MIT_16mar07, PMID:32898924]
 is_a: GO:0009987 ! cellular process
 is_a: GO:0043473 ! pigmentation
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/20843" xsd:anyURI
 
 [Term]
 id: GO:0033060
@@ -201419,7 +201569,6 @@
 synonym: "ansamycin formation" EXACT []
 synonym: "ansamycin synthesis" EXACT []
 is_a: GO:0030639 ! polyketide biosynthetic process
-is_a: GO:0072339 ! lactam biosynthetic process
 
 [Term]
 id: GO:0033071
@@ -202479,7 +202628,9 @@
 def: "OBSOLETE. The modification of histone H3 by the removal of a methyl group from lysine at position 9 of the histone." [GOC:mah]
 comment: This term was obsoleted because it represents a molecular function.
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/24294" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32672" xsd:anyURI
 is_obsolete: true
+consider: GO:0032454
 
 [Term]
 id: GO:0033171
@@ -215701,14 +215852,18 @@
 
 [Term]
 id: GO:0034214
-name: protein hexamerization
+name: obsolete protein hexamerization
 namespace: biological_process
-def: "The formation of a protein hexamer, a macromolecular structure consisting of six noncovalently associated identical or nonidentical subunits." [GOC:ecd]
+def: "OBSOLETE. The formation of a protein hexamer, a macromolecular structure consisting of six noncovalently associated identical or nonidentical subunits." [GOC:ecd]
+comment: The reason for obsoletion is that capturing the stoichiometry of protein interactions is not within the scope of GO.
 synonym: "protein hexamer assembly" EXACT []
 synonym: "protein hexamer biosynthesis" EXACT []
 synonym: "protein hexamer biosynthetic process" EXACT []
 synonym: "protein hexamer formation" EXACT []
-is_a: GO:0051259 ! protein complex oligomerization
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33004" xsd:anyURI
+is_obsolete: true
+consider: GO:0032991
+consider: GO:0065003
 
 [Term]
 id: GO:0034215
@@ -216660,8 +216815,8 @@
 name: actinomycete-type spore formation
 namespace: biological_process
 def: "The process in which differentiated, resting cells are formed from a substrate mycelium; characteristic of many members of the order Actinomycetales." [GOC:ds, ISBN:0122268008]
-is_a: GO:0022413 ! reproductive process in single-celled organism
 is_a: GO:0043936 ! asexual sporulation resulting in formation of a cellular spore
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32675" xsd:anyURI
 
 [Term]
 id: GO:0034305
@@ -217995,7 +218150,7 @@
 id: GO:0034417
 name: bisphosphoglycerate 3-phosphatase activity
 namespace: molecular_function
-def: "Catalysis of the reaction: (2R)-2,3-bisphosphoglycerate + H2O = (2R)-2-phosphoglycerate + phosphate." [GOC:mah, PMID:18413611, RHEA:27381]
+def: "Catalysis of the reaction: 2,3-bisphospho-D-glycerate + H2O = 2-phospho-D-glycerate + phosphate." [GOC:mah, PMID:18413611, RHEA:27381]
 synonym: "2,3-bisphospho-D-glycerate 3-phosphohydrolase activity" RELATED [EC:3.1.3.80]
 xref: EC:3.1.3.80
 xref: KEGG_REACTION:R09532
@@ -218005,6 +218160,7 @@
 property_value: skos:exactMatch EC:3.1.3.80
 property_value: skos:exactMatch RHEA:27381
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/30193" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33059" xsd:anyURI
 
 [Term]
 id: GO:0034418
@@ -219173,14 +219329,15 @@
 id: GO:0034545
 name: fumarylpyruvate hydrolase activity
 namespace: molecular_function
-def: "Catalysis of the reaction: fumarylpyruvate + H2O = fumarate + pyruvate + H+." [UM-BBD_reactionID:r0811]
+def: "Catalysis of the reaction: 3-fumarylpyruvate + H2O = fumarate + pyruvate + H+." [RHEA:26168]
 xref: EC:3.7.1.20
 xref: RHEA:26168
 xref: UM-BBD_reactionID:r0811
-is_a: GO:0016823 ! hydrolase activity, acting on carbon-carbon bonds, in ketonic substances
+is_a: GO:0047621 ! acylpyruvate hydrolase activity
 property_value: skos:exactMatch EC:3.7.1.20
 property_value: skos:exactMatch RHEA:26168
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/30193" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33066" xsd:anyURI
 
 [Term]
 id: GO:0034546
@@ -220843,7 +221000,9 @@
 comment: This term was obsoleted because it represents a molecular function.
 synonym: "H3K4 demethylation (me1 me2 and me3)" RELATED []
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/24294" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32672" xsd:anyURI
 is_obsolete: true
+consider: GO:0032453
 
 [Term]
 id: GO:0034721
@@ -220854,7 +221013,9 @@
 synonym: "H3K4 demethylation (me3)" EXACT []
 synonym: "histone H3-K4 tridemethylation" RELATED []
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/24294" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32672" xsd:anyURI
 is_obsolete: true
+consider: GO:0034647
 
 [Term]
 id: GO:0034722
@@ -220923,7 +221084,9 @@
 synonym: "histone H3K79me" EXACT []
 synonym: "histone lysine H3 K79 methylation" EXACT []
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/24294" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32672" xsd:anyURI
 is_obsolete: true
+consider: GO:0031151
 
 [Term]
 id: GO:0034730
@@ -221431,7 +221594,9 @@
 synonym: "histone H4K20me" EXACT []
 synonym: "histone lysine H4 K20 methylation" EXACT []
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/24294" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32672" xsd:anyURI
 is_obsolete: true
+consider: GO:0042799
 
 [Term]
 id: GO:0034771
@@ -221454,7 +221619,10 @@
 synonym: "histone H4 K20 dimethylation" EXACT []
 synonym: "histone lysine H4 K20 dimethylation" EXACT []
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/24294" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32672" xsd:anyURI
 is_obsolete: true
+consider: GO:0042799
+consider: GO:0140941
 
 [Term]
 id: GO:0034773
@@ -221465,7 +221633,9 @@
 synonym: "histone H4 K20 trimethylation" EXACT []
 synonym: "histone lysine H4 K20 trimethylation" EXACT []
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/24294" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32672" xsd:anyURI
 is_obsolete: true
+consider: GO:0140943
 
 [Term]
 id: GO:0034774
@@ -223243,7 +223413,9 @@
 def: "OBSOLETE. The modification of a histone by addition of one or more methyl groups to a lysine residue." [GOC:mah, GOC:pr]
 comment: This term was obsoleted because it represents a molecular function.
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/24294" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32672" xsd:anyURI
 is_obsolete: true
+consider: GO:0042054
 
 [Term]
 id: GO:0034969
@@ -223252,7 +223424,9 @@
 def: "OBSOLETE. The modification of a histone by addition of a methyl group to an arginine residue." [GOC:mah]
 comment: This term was obsoleted because it represents a molecular function.
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/24294" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32672" xsd:anyURI
 is_obsolete: true
+consider: GO:0042054
 
 [Term]
 id: GO:0034970
@@ -223264,7 +223438,9 @@
 synonym: "histone H3R2me" EXACT []
 synonym: "histone lysine H3 R2 methylation" EXACT []
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/24294" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32672" xsd:anyURI
 is_obsolete: true
+consider: GO:0070611
 
 [Term]
 id: GO:0034971
@@ -223276,7 +223452,9 @@
 synonym: "histone H3R17me" EXACT []
 synonym: "histone lysine H3 R17 methylation" EXACT []
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/24294" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32672" xsd:anyURI
 is_obsolete: true
+consider: GO:0035642
 
 [Term]
 id: GO:0034972
@@ -223288,7 +223466,9 @@
 synonym: "histone H3R26me" EXACT []
 synonym: "histone lysine H3 R26 methylation" EXACT []
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/24294" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32672" xsd:anyURI
 is_obsolete: true
+consider: GO:0140903
 
 [Term]
 id: GO:0034973
@@ -224480,10 +224660,12 @@
 id: GO:0035108
 name: limb morphogenesis
 namespace: biological_process
-def: "The process in which the anatomical structures of a limb are generated and organized. A limb is a paired appendage of a tetrapod used for locomotion or grasping." [UBERON:0002101]
+def: "The process in which the anatomical structures of a limb or paired fin are generated and organized. Limbs and paired fins are the paired appendages of jawed vertebrates that are attached to the pectoral or pelvic girdle, e.g. the arms and legs of tetrapods or the pectoral and pelvic fins of fish." [UBERON:0004708]
 synonym: "limb bud morphogenesis" NARROW [GOC:dph]
+synonym: "paired limb/fin morphogenesis" EXACT []
 is_a: GO:0035107 ! appendage morphogenesis
 relationship: part_of GO:0060173 ! limb development
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/18641" xsd:anyURI
 
 [Term]
 id: GO:0035109
@@ -224549,18 +224731,20 @@
 name: embryonic forelimb morphogenesis
 namespace: biological_process
 alt_id: GO:0035117
-def: "The process, occurring in the embryo, by which the anatomical structures of the forelimb are generated and organized. The forelimbs are the front limbs of an animal, e.g. the arms of a human." [ISBN:0198612001]
+def: "The process, occurring in the embryo, by which the anatomical structures of the forelimb or pectoral fin are generated and organized. Forelimbs and pectoral fins are the anterior paired appendages, attached to the pectoral girdle, e.g. the arms of a human or the pectoral fins of a fish." [ISBN:0198612001]
 synonym: "embryonic arm morphogenesis" NARROW [GOC:bf, GOC:cjm]
 is_a: GO:0030326 ! embryonic limb morphogenesis
 is_a: GO:0035136 ! forelimb morphogenesis
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/18641" xsd:anyURI
 
 [Term]
 id: GO:0035116
 name: embryonic hindlimb morphogenesis
 namespace: biological_process
-def: "The process, occurring in the embryo, by which the anatomical structures of the hindlimbs are generated and organized. The hindlimbs are the posterior limbs of an animal." [ISBN:0198612001]
+def: "The process, occurring in the embryo, by which the anatomical structures of the hindlimb or pelvic fin are generated and organized. Hindlimbs and pelvic fins are the posterior paired appendages, attached to the pelvic girdle, e.g. the legs of a human or the pelvic fins of a fish." [ISBN:0198612001]
 is_a: GO:0030326 ! embryonic limb morphogenesis
 is_a: GO:0035137 ! hindlimb morphogenesis
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/18641" xsd:anyURI
 
 [Term]
 id: GO:0035118
@@ -224643,25 +224827,28 @@
 id: GO:0035127
 name: post-embryonic limb morphogenesis
 namespace: biological_process
-def: "The process, occurring after embryonic development, by which the anatomical structures of the limb are generated and organized. A limb is an appendage of an animal used for locomotion or grasping." [ISBN:0395825172]
+def: "The process, occurring after embryonic development, by which the anatomical structures of a limb or paired fin are generated and organized. Limbs and paired fins are the paired appendages of jawed vertebrates that are attached to the pectoral or pelvic girdle, e.g. the arms and legs of tetrapods or the pectoral and pelvic fins of fish." [ISBN:0395825172]
 is_a: GO:0035108 ! limb morphogenesis
 is_a: GO:0035120 ! post-embryonic appendage morphogenesis
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/18641" xsd:anyURI
 
 [Term]
 id: GO:0035128
 name: post-embryonic forelimb morphogenesis
 namespace: biological_process
-def: "The process, occurring after embryonic development, by which the anatomical structures of the forelimb are generated and organized. The forelimbs are the front limbs of an organism." [GOC:bf]
+def: "The process, occurring after embryonic development, by which the anatomical structures of the forelimb or pectoral fin are generated and organized. Forelimbs and pectoral fins are the anterior paired appendages, attached to the pectoral girdle, e.g. the arms of a human or the pectoral fins of a fish." [GOC:bf]
 is_a: GO:0035127 ! post-embryonic limb morphogenesis
 is_a: GO:0035136 ! forelimb morphogenesis
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/18641" xsd:anyURI
 
 [Term]
 id: GO:0035129
 name: post-embryonic hindlimb morphogenesis
 namespace: biological_process
-def: "The process, occurring after embryonic development, by which the anatomical structures of the hindlimb are generated and organized." [GOC:bf]
+def: "The process, occurring after embryonic development, by which the anatomical structures of the hindlimb or pelvic fin are generated and organized. Hindlimbs and pelvic fins are the posterior paired appendages, attached to the pelvic girdle, e.g. the legs of a human or the pelvic fins of a fish." [GOC:bf]
 is_a: GO:0035127 ! post-embryonic limb morphogenesis
 is_a: GO:0035137 ! hindlimb morphogenesis
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/18641" xsd:anyURI
 
 [Term]
 id: GO:0035130
@@ -224717,16 +224904,20 @@
 name: forelimb morphogenesis
 namespace: biological_process
 alt_id: GO:0035140
-def: "The process in which the anatomical structures of the forelimb are generated and organized. The forelimbs are the front limbs of an animal, e.g. the arms of a human." [GOC:curators]
+def: "The process in which the anatomical structures of the forelimb or pectoral fin are generated and organized. Forelimbs and pectoral fins are the anterior paired appendages, attached to the pectoral girdle, e.g. the arms of a human or the pectoral fins of a fish." [GOC:curators, UBERON:0004710]
 synonym: "arm morphogenesis" NARROW [GOC:bf, GOC:cjm]
+synonym: "pectoral appendage morphogenesis" EXACT []
 is_a: GO:0035108 ! limb morphogenesis
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/18641" xsd:anyURI
 
 [Term]
 id: GO:0035137
 name: hindlimb morphogenesis
 namespace: biological_process
-def: "The process in which the anatomical structures of the hindlimb are generated and organized." [GOC:curators]
+def: "The process in which the anatomical structures of the hindlimb or pelvic fin are generated and organized. Hindlimbs and pelvic fins are the posterior paired appendages, attached to the pelvic girdle, e.g. the legs of a human or the pelvic fins of a fish." [GOC:curators, UBERON:0004709]
+synonym: "pelvic appendage morphogenesis" EXACT []
 is_a: GO:0035108 ! limb morphogenesis
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/18641" xsd:anyURI
 
 [Term]
 id: GO:0035138
@@ -224734,6 +224925,7 @@
 namespace: biological_process
 def: "The process in which the anatomical structures of the pectoral fin are generated and organized. Pectoral fins are bilaterally paired fins mounted laterally and located behind the gill covers of fish. These fins are used for lateral mobility and propulsion." [GOC:dgh]
 is_a: GO:0033334 ! fin morphogenesis
+is_a: GO:0035136 ! forelimb morphogenesis
 relationship: part_of GO:0033339 ! pectoral fin development
 
 [Term]
@@ -224742,6 +224934,7 @@
 namespace: biological_process
 def: "The process in which the anatomical structures of the pelvic fin are generated and organized. Pelvic fins are bilaterally paired fins mounted in a ventral-lateral position on most fish. These fins are used primarily for lateral mobility and propulsion." [GOC:dgh]
 is_a: GO:0033334 ! fin morphogenesis
+is_a: GO:0035137 ! hindlimb morphogenesis
 relationship: part_of GO:0033340 ! pelvic fin development
 
 [Term]
@@ -229106,22 +229299,31 @@
 
 [Term]
 id: GO:0035539
-name: 8-oxo-7,8-dihydrodeoxyguanosine triphosphate diphosphatase activity
+name: 8-oxo-(d)GTP diphosphatase activity
 namespace: molecular_function
-def: "Catalysis of the reaction: 8-oxo-dGTP + H2O = 8-oxo-dGMP + diphosphate + H+. 8-oxo-dGTP is the oxidised form of the free guanine nucleotide and can act as a potent mutagenic substrate for DNA synthesis causing transversion mutations. 8-oxo-dGTPase hydrolyses 8-oxo-dGTP to its monophosphate form to prevent the misincorporation of 8-oxo-dGTP into cellular DNA." [PMID:17804481, PMID:7782328, PMID:7859359, RHEA:31575]
-synonym: "8-oxo-7,8-dihydro-2'-deoxyguanosine 5'-triphosphate pyrophosphohydrolase activity" EXACT [PMID:17804481]
-synonym: "8-oxo-7,8-dihydro-deoxyguanosine triphosphate pyrophosphatase activity" EXACT [PMID:17804481]
-synonym: "8-oxo-7,8-dihydrodeoxyguanosine triphosphatase activity" EXACT [PMID:7782328]
-synonym: "8-oxo-7,8-dihydrodeoxyguanosine triphosphate pyrophosphatase activity" EXACT []
-synonym: "8-oxo-dGTP pyrophosphohydrolase activity" EXACT [PMID:17804481]
-synonym: "8-oxo-dGTPase activity" EXACT [PMID:7782328]
+def: "Catalysis of the reaction: 8-oxo-(d)GTP + H2O = 8-oxo-(d)GMP + diphosphate + H+. 8-oxo-(d)GTP, the oxidised form of the free guanine (deoxy)ribonucleotide, can be misincorporated into DNA, where it causes transversion mutations, or into RNA. Hydrolysis to the monophosphate form prevents this misincorporation." [PMID:15878881, PMID:17804481, PMID:7782328, PMID:7859359, RHEA:31575, RHEA:67616]
+comment: Note that this term describes hydrolysis between the alpha and beta phosphates, releasing diphosphate. For removal of the terminal phosphate only, yielding 8-oxo-(d)GDP, consider instead annotating to 'GO:0008413 8-oxo-(d)GTP phosphatase activity'.
+synonym: "8-oxo-(d)GTP pyrophosphatase activity" EXACT []
+synonym: "8-oxo-7,8-dihydro(deoxy)guanosine triphosphate diphosphatase activity" EXACT []
+synonym: "8-oxo-7,8-dihydro-2'-deoxyguanosine 5'-triphosphate pyrophosphohydrolase activity" NARROW [PMID:17804481]
+synonym: "8-oxo-7,8-dihydro-deoxyguanosine triphosphate pyrophosphatase activity" NARROW [PMID:17804481]
+synonym: "8-oxo-7,8-dihydrodeoxyguanosine triphosphatase activity" NARROW [PMID:7782328]
+synonym: "8-oxo-7,8-dihydrodeoxyguanosine triphosphate diphosphatase activity" NARROW []
+synonym: "8-oxo-7,8-dihydrodeoxyguanosine triphosphate pyrophosphatase activity" NARROW []
+synonym: "8-oxo-dGTP diphosphatase activity" NARROW [EC:3.6.1.55]
+synonym: "8-oxo-dGTP pyrophosphohydrolase activity" NARROW [PMID:17804481]
+synonym: "8-oxo-dGTPase activity" NARROW [PMID:7782328]
+synonym: "8-oxo-GTP diphosphatase activity" NARROW []
 xref: EC:3.6.1.55
 xref: RHEA:31575
-is_a: GO:0047429 ! nucleoside triphosphate diphosphatase activity
-property_value: skos:exactMatch EC:3.6.1.55
-property_value: skos:exactMatch RHEA:31575
+xref: RHEA:67616
+is_a: GO:0106379 ! 8-oxo-(d)RTP hydrolase activity
+property_value: skos:narrowMatch EC:3.6.1.55
+property_value: skos:narrowMatch RHEA:31575
+property_value: skos:narrowMatch RHEA:67616
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/30193" xsd:anyURI
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32698" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32708" xsd:anyURI
 created_by: bf
 creation_date: 2010-05-07T10:54:19Z
 
@@ -229973,36 +230175,42 @@
 
 [Term]
 id: GO:0035608
-name: protein deglutamylation
+name: obsolete protein deglutamylation
 namespace: biological_process
-def: "The removal of a glutamate residue from a protein. Glutamate residues in proteins can be gene-encoded, or added as side chains during the protein modification process of polyglutamylation." [GOC:sp, PMID:21074048]
-subset: gocheck_obsoletion_candidate
+def: "OBSOLETE. The removal of a glutamate residue from a protein. Glutamate residues in proteins can be gene-encoded, or added as side chains during the protein modification process of polyglutamylation." [GOC:sp, PMID:21074048]
+comment: The reason for obsoletion is that this term represents a single-step reaction, which is a molecular function rather than a biological process.
 synonym: "protein amino acid deglutamylation" EXACT [GOC:bf]
-is_a: GO:0018200 ! peptidyl-glutamic acid modification
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33078" xsd:anyURI
+is_obsolete: true
+consider: GO:7770181
+consider: GO:7770182
 created_by: bf
 creation_date: 2010-11-18T01:04:38Z
 
 [Term]
 id: GO:0035609
-name: C-terminal protein deglutamylation
+name: obsolete C-terminal protein deglutamylation
 namespace: biological_process
-def: "The removal of a C-terminal, gene-encoded glutamate residue from a protein." [GOC:sp, PMID:21074048]
-subset: gocheck_obsoletion_candidate
+def: "OBSOLETE. The removal of a C-terminal, gene-encoded glutamate residue from a protein." [GOC:sp, PMID:21074048]
+comment: The reason for obsoletion is that this term represents a single-step reaction, which is a molecular function rather than a biological process.
 synonym: "protein primary sequence deglutamylation" EXACT [PMID:21074048]
-is_a: GO:0018410 ! C-terminal protein amino acid modification
-is_a: GO:0035608 ! protein deglutamylation
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33078" xsd:anyURI
+is_obsolete: true
+consider: GO:7770182
 created_by: bf
 creation_date: 2010-11-18T01:06:00Z
 
 [Term]
 id: GO:0035610
-name: protein side chain deglutamylation
+name: obsolete protein side chain deglutamylation
 namespace: biological_process
-def: "The removal of a glutamate residue from the side chain of a protein. Glutamate side chains are added to glutamic acid residues within the primary protein sequence during polyglutamylation." [GOC:sp, PMID:21074048]
-subset: gocheck_obsoletion_candidate
+def: "OBSOLETE. The removal of a glutamate residue from the side chain of a protein. Glutamate side chains are added to glutamic acid residues within the primary protein sequence during polyglutamylation." [GOC:sp, PMID:21074048]
+comment: The reason for obsoletion is that this term represents a single-step reaction, which is a molecular function rather than a biological process.
 synonym: "removal of posttranslational polyglutamylation" EXACT [PMID:21074048]
 synonym: "shortening of glutamate side chain" RELATED [PMID:21074048]
-is_a: GO:0035608 ! protein deglutamylation
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33078" xsd:anyURI
+is_obsolete: true
+consider: GO:7770181
 created_by: bf
 creation_date: 2010-11-18T01:09:03Z
 
@@ -233035,11 +233243,12 @@
 id: GO:0035873
 name: lactate transmembrane transport
 namespace: biological_process
-def: "The process in which lactate is transported across a membrane. Lactate is 2-hydroxypropanoate, CH3-CHOH-COOH; L(+)-lactate is formed by anaerobic glycolysis in animal tissues, and DL-lactate is found in sour milk, molasses and certain fruit juices." [GOC:mcc, ISBN:0198506732]
+def: "The process in which lactate is transported across a membrane. Lactate is 2-hydroxypropanoate, CH3-CHOH-COOH; (S)-lactate is formed by anaerobic glycolysis in animal tissues, and racemic (RS)-lactate is found in sour milk, molasses and certain fruit juices." [GOC:mcc, ISBN:0198506732]
 comment: Note that this term is not intended for use in annotating lateral movement within membranes.
 synonym: "lactate membrane transport" EXACT []
 is_a: GO:0015727 ! lactate transport
 is_a: GO:1905039 ! carboxylic acid transmembrane transport
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33059" xsd:anyURI
 created_by: bf
 creation_date: 2011-05-31T09:26:59Z
 
@@ -236140,7 +236349,9 @@
 synonym: "histone H3 K9 dimethylation" EXACT []
 synonym: "histone lysine H3 K9 dimethylation" EXACT []
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/24294" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32672" xsd:anyURI
 is_obsolete: true
+consider: GO:0140942
 created_by: bf
 creation_date: 2012-02-20T03:06:15Z
 
@@ -236151,7 +236362,9 @@
 def: "OBSOLETE. The modification of histone H3 by addition of three methyl groups to lysine at position 9 of the histone." [GOC:vw]
 comment: This term was obsoleted because it represents a molecular function.
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/24294" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32672" xsd:anyURI
 is_obsolete: true
+consider: GO:0140949
 created_by: bf
 creation_date: 2012-02-20T03:08:06Z
 
@@ -240171,11 +240384,14 @@
 
 [Term]
 id: GO:0036455
-name: iron-sulfur transferase activity
+name: obsolete iron-sulfur transferase activity
 namespace: molecular_function
-def: "Catalysis of the transfer of a iron-sulfur cluster from one compound (donor) to another (acceptor)." [GOC:bhm]
+def: "OBSOLETE. Catalysis of the transfer of a iron-sulfur cluster from one compound (donor) to another (acceptor)." [GOC:bhm]
+comment: The reason for obsoletion is that this term represents the same activity as GO:0140132 iron-sulfur cluster chaperone activity; delivering a preformed iron-sulfur cluster from a carrier to an acceptor is not the catalysis of a chemical reaction.
 synonym: "Fe-S transferase activity" EXACT [GOC:bf]
-is_a: GO:0016782 ! transferase activity, transferring sulphur-containing groups
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33138" xsd:anyURI
+is_obsolete: true
+replaced_by: GO:0140132
 created_by: bf
 creation_date: 2013-11-14T11:17:37Z
 
@@ -240617,14 +240833,16 @@
 
 [Term]
 id: GO:0036492
-name: eiF2alpha phosphorylation in response to endoplasmic reticulum stress
+name: obsolete eiF2alpha phosphorylation in response to endoplasmic reticulum stress
 namespace: biological_process
-def: "The addition of a phosphate group on to the translation initiation factor eIF2alpha, as a result of endoplasmic reticulum stress." [GOC:bf, GOC:PARL, PMID:14676213, PMID:16835242]
-subset: gocheck_obsoletion_candidate
+def: "OBSOLETE. The addition of a phosphate group on to the translation initiation factor eIF2alpha, as a result of endoplasmic reticulum stress." [GOC:bf, GOC:PARL, PMID:14676213, PMID:16835242]
+comment: The reason for obsoletion is that this term represents a molecular function.
 synonym: "eiF2alpha phosphorylation in response to ER stress" EXACT [GOC:bf]
 synonym: "regulation of translation initiation by eiF2alpha phosphorylation in response to endoplasmic reticulum stress" EXACT [GOC:bf]
-is_a: GO:0010998 ! regulation of translational initiation by eIF2 alpha phosphorylation
-is_a: GO:0036491 ! regulation of translation initiation in response to endoplasmic reticulum stress
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32615" xsd:anyURI
+is_obsolete: true
+replaced_by: GO:0036499
+consider: GO:0004694
 created_by: bf
 creation_date: 2015-02-05T09:53:21Z
 
@@ -240674,26 +240892,25 @@
 
 [Term]
 id: GO:0036496
-name: regulation of translational initiation by eIF2 alpha dephosphorylation
+name: obsolete regulation of translational initiation by eIF2 alpha dephosphorylation
 namespace: biological_process
-def: "Any process that modulates the frequency, rate or extent of translation initiation in response to stress by the dephosphorylation of eIF2 alpha." [GOC:bf, GOC:PARL]
-subset: gocheck_obsoletion_candidate
-is_a: GO:0006470 ! protein dephosphorylation
-is_a: GO:0032535 ! regulation of cellular component size
-is_a: GO:0043558 ! regulation of translational initiation in response to stress
+def: "OBSOLETE. Any process that modulates the frequency, rate or extent of translation initiation in response to stress by the dephosphorylation of eIF2 alpha." [GOC:bf, GOC:PARL]
+comment: The reason for obsoletion is that this term represents a molecular function.
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32615" xsd:anyURI
+is_obsolete: true
 created_by: bf
 creation_date: 2015-02-05T10:21:31Z
 
 [Term]
 id: GO:0036497
-name: eIF2alpha dephosphorylation in response to endoplasmic reticulum stress
+name: obsolete eIF2alpha dephosphorylation in response to endoplasmic reticulum stress
 namespace: biological_process
-def: "The removal of a phosphate group from the translation initiation factor eIF2alpha, as a result of endoplasmic reticulum stress." [GOC:bf, GOC:PARL, PMID:16835242]
-subset: gocheck_obsoletion_candidate
+def: "OBSOLETE. The removal of a phosphate group from the translation initiation factor eIF2alpha, as a result of endoplasmic reticulum stress." [GOC:bf, GOC:PARL, PMID:16835242]
+comment: The reason for obsoletion is that this term represents a molecular function.
 synonym: "eIF2alpha dephosphorylation in response to ER stress" EXACT [GOC:bf]
 synonym: "regulation of translation initiation by eIF2alpha dephosphorylation in response to endoplasmic reticulum stress" EXACT [GOC:bf]
-is_a: GO:0036491 ! regulation of translation initiation in response to endoplasmic reticulum stress
-is_a: GO:0036496 ! regulation of translational initiation by eIF2 alpha dephosphorylation
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32615" xsd:anyURI
+is_obsolete: true
 created_by: bf
 creation_date: 2015-02-05T10:24:18Z
 
@@ -240702,7 +240919,6 @@
 name: IRE1-mediated unfolded protein response
 namespace: biological_process
 def: "The series of molecular signals mediated by the endoplasmic reticulum stress sensor IRE1 (Inositol-requiring transmembrane kinase/endonuclease). Begins with activation of IRE1 in response to endoplasmic reticulum (ER) stress, and ends with regulation of a downstream cellular process, e.g. transcription. One target of activated IRE1 is the transcription factor HAC1 in yeast, or XBP1 in mammals; IRE1 cleaves an intron of a mRNA coding for HAC1/XBP1 to generate an activated HAC1/XBP1 transcription factor, which controls the up regulation of UPR-related genes. At least in mammals, IRE1 can also signal through additional intracellular pathways including JNK and NF-kappaB." [GOC:bf, GOC:PARL, PMID:22013210]
-comment: Consider also annotating to 'eiF2alpha phosphorylation in response to endoplasmic reticulum stress ; GO:0036492' or its descendants.
 synonym: "endoplasmic reticulum unfolded protein response; IRE1 signaling" EXACT [GOC:bf]
 synonym: "ERN1-mediated unfolded protein response" RELATED [HGNC:3449]
 synonym: "inositol-requiring enzyme 1-mediated unfolded protein response" RELATED [HGNC:3449]
@@ -240841,28 +241057,28 @@
 
 [Term]
 id: GO:0036507
-name: protein demannosylation
+name: obsolete protein demannosylation
 namespace: biological_process
-def: "The removal of one or more mannose residues from a mannosylated protein." [GOC:bf, GOC:PARL, PMID:25092655]
-comment: Consider also annotating to the term 'mannosyl-oligosaccharide 1,2-alpha-mannosidase activity ; GO:0004571'.
-subset: gocheck_obsoletion_candidate
+def: "OBSOLETE. The removal of one or more mannose residues from a mannosylated protein." [GOC:bf, GOC:PARL, PMID:25092655]
+comment: The reason for obsoletion is that this term represents a molecular function.
 synonym: "protein de-mannosylation" EXACT [GOC:bf]
-is_a: GO:0006517 ! protein deglycosylation
-relationship: has_part GO:0015923 ! mannosidase activity
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32472" xsd:anyURI
+is_obsolete: true
+consider: GO:0015923
 created_by: bf
 creation_date: 2015-06-11T13:57:01Z
 
 [Term]
 id: GO:0036508
-name: protein alpha-1,2-demannosylation
+name: obsolete protein alpha-1,2-demannosylation
 namespace: biological_process
-def: "The removal of one or more alpha 1,2-linked mannose residues from a mannosylated protein." [GOC:bf, GOC:PARL, PMID:21062743, PMID:25092655]
-comment: Consider also annotating to 'mannosyl-oligosaccharide 1,2-alpha-mannosidase activity ; GO:0004571'.
-subset: gocheck_obsoletion_candidate
+def: "OBSOLETE. The removal of one or more alpha 1,2-linked mannose residues from a mannosylated protein." [GOC:bf, GOC:PARL, PMID:21062743, PMID:25092655]
+comment: The reason for obsoletion is that this term represents a molecular function.
 synonym: "glycoprotein mannose trimming" RELATED [GOC:bf]
 synonym: "mannose trimming" BROAD [PMID:21062743]
-is_a: GO:0036507 ! protein demannosylation
-relationship: has_part GO:0004571 ! mannosyl-oligosaccharide 1,2-alpha-mannosidase activity
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32472" xsd:anyURI
+is_obsolete: true
+consider: GO:0004571
 created_by: bf
 creation_date: 2015-06-11T13:58:50Z
 
@@ -240883,15 +241099,18 @@
 
 [Term]
 id: GO:0036510
-name: trimming of terminal mannose on C branch
+name: obsolete trimming of terminal mannose on C branch
 namespace: biological_process
-def: "The removal of an alpha-1,2-linked mannose from the C-chain of a glycoprotein oligosaccharide in the endoplasmic reticulum." [GOC:bf, GOC:PARL, PMID:20065073]
-comment: Consider also annotating to 'mannosyl-oligosaccharide 1,2-alpha-mannosidase activity ; GO:0004571'.
-subset: gocheck_obsoletion_candidate
+def: "OBSOLETE. The removal of an alpha-1,2-linked mannose from the C-chain of a glycoprotein oligosaccharide in the endoplasmic reticulum." [GOC:bf, GOC:PARL, PMID:20065073]
+comment: The reason for obsoletion is that the data can be accurately described using GO:0097466 ubiquitin-dependent glycoprotein ERAD pathway or GO:0006491 N-glycan processing, together with GO:0004571 mannosyl-oligosaccharide 1,2-alpha-mannosidase activity.
 synonym: "conversion of (Man)9(GlcNAc)2 to (Man)8C(GlcNAc)2" RELATED [PMID:20065073]
 synonym: "conversion of M9 to M8C" RELATED [GOC:bf]
 synonym: "glycoprotein mannose trimming on C branch" EXACT [GOC:bf]
-is_a: GO:1904380 ! endoplasmic reticulum mannose trimming
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32472" xsd:anyURI
+is_obsolete: true
+consider: GO:0004571
+consider: GO:0006491
+consider: GO:0097466
 created_by: bf
 creation_date: 2015-06-11T14:10:52Z
 
@@ -247432,19 +247651,24 @@
 
 [Term]
 id: GO:0042040
-name: metal incorporation into metallo-molybdopterin complex
+name: obsolete metal incorporation into metallo-molybdopterin complex
 namespace: biological_process
-def: "The incorporation of a metal into a metallo-molybdopterin complex." [GOC:ai]
-subset: gocheck_obsoletion_candidate
-is_a: GO:0036211 ! protein modification process
+def: "OBSOLETE. The incorporation of a metal into a metallo-molybdopterin complex." [GOC:ai]
+comment: The reason for obsoletion is that this term represents a molecular function.
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33031" xsd:anyURI
+is_obsolete: true
+consider: GO:0006777
+consider: GO:0042047
 
 [Term]
 id: GO:0042042
-name: tungsten incorporation into tungsten-molybdopterin complex
+name: obsolete tungsten incorporation into tungsten-molybdopterin complex
 namespace: biological_process
-def: "The incorporation of tungsten into a tungsten-molybdopterin complex." [GOC:ai]
-subset: gocheck_obsoletion_candidate
-is_a: GO:0042040 ! metal incorporation into metallo-molybdopterin complex
+def: "OBSOLETE. The incorporation of tungsten into a tungsten-molybdopterin complex." [GOC:ai]
+comment: The reason for obsoletion is that this term represents a molecular function.
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33031" xsd:anyURI
+is_obsolete: true
+consider: GO:0042047
 
 [Term]
 id: GO:0042043
@@ -247495,7 +247719,6 @@
 synonym: "W-molybdopterin cofactor formation" EXACT []
 synonym: "W-molybdopterin cofactor synthesis" EXACT []
 is_a: GO:0032324 ! molybdopterin cofactor biosynthetic process
-relationship: has_part GO:0042042 ! tungsten incorporation into tungsten-molybdopterin complex
 
 [Term]
 id: GO:0042048
@@ -248426,7 +248649,7 @@
 def: "The directed movement of membrane-bounded vesicles from endosomes back to the trans-Golgi network where they are recycled for further rounds of transport." [GOC:jl, PMID:10873832, PMID:16936697]
 synonym: "retrograde (endosome to Golgi) transport" EXACT []
 is_a: GO:0016197 ! endosomal transport
-is_a: GO:0016482 ! cytosolic transport
+relationship: occurs_in GO:0005829 ! cytosol
 
 [Term]
 id: GO:0042148
@@ -250062,7 +250285,6 @@
 is_a: GO:0006790 ! sulfur compound metabolic process
 is_a: GO:0019748 ! secondary metabolic process
 is_a: GO:0032787 ! monocarboxylic acid metabolic process
-is_a: GO:0072338 ! lactam metabolic process
 
 [Term]
 id: GO:0042317
@@ -250416,9 +250638,15 @@
 id: GO:0042349
 name: guiding stereospecific synthesis activity
 namespace: molecular_function
-def: "The orientation of free radical substrates in such a way that only a particular stereoisomer is synthesized by an enzyme. Best characterized as a function during lignan biosynthesis." [GOC:ma]
+def: "Binding to and orienting free radical intermediates so that their coupling yields a specific regio- and stereoisomer. Best characterized in lignan biosynthesis, where dirigent proteins direct the coupling of two coniferyl alcohol radicals to (+)- or (-)-pinoresinol." [GOC:ma, PMID:27756822]
+comment: An example of the reaction directed by this activity is 2 coniferyl alcohol radical = (+)-pinoresinol (MetaCyc:RXN-8677). The coniferyl alcohol radicals are produced by a separate oxidase; the dirigent protein binds and orients them.
 synonym: "dirigent protein" NARROW []
-is_a: GO:0030234 ! enzyme regulator activity
+synonym: "dirigent protein activity" EXACT []
+xref: MetaCyc:RXN-8677
+is_a: GO:0003674 ! molecular_function
+property_value: skos:narrowMatch MetaCyc:RXN-8677
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32973" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33107" xsd:anyURI
 
 [Term]
 id: GO:0042350
@@ -255059,7 +255287,7 @@
 synonym: "oligomerization activity" BROAD []
 synonym: "protein homooligomerization activity" EXACT []
 is_obsolete: true
-replaced_by: GO:0051260
+consider: GO:0042802
 
 [Term]
 id: GO:0042805
@@ -257339,21 +257567,25 @@
 
 [Term]
 id: GO:0043027
-name: cysteine-type endopeptidase inhibitor activity involved in apoptotic process
+name: obsolete cysteine-type endopeptidase inhibitor activity involved in apoptotic process
 namespace: molecular_function
-def: "Binds to and stops, prevents or reduces the activity of a cysteine-type endopeptidase involved in the apoptotic process." [GOC:jl, GOC:mtg_apoptosis, PMID:14744432, Wikipedia:Caspase]
-comment: This term should only be used in cases when the regulator directly interacts with the enzyme and does not itself catalyze a covalent modification of it, such as phosphorylation or proteolytic cleavage.
+def: "OBSOLETE. Binds to and stops, prevents or reduces the activity of a cysteine-type endopeptidase involved in the apoptotic process." [GOC:jl, GOC:mtg_apoptosis, PMID:14744432, Wikipedia:Caspase]
+comment: The reason for obsoletion is that this term is pre-composed and should be represented as a GO-CAM model.
 synonym: "caspase inhibitor activity" BROAD []
-is_a: GO:0043028 ! cysteine-type endopeptidase regulator activity involved in apoptotic process
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33099" xsd:anyURI
+is_obsolete: true
+replaced_by: GO:0004869
 
 [Term]
 id: GO:0043028
-name: cysteine-type endopeptidase regulator activity involved in apoptotic process
+name: obsolete cysteine-type endopeptidase regulator activity involved in apoptotic process
 namespace: molecular_function
-def: "Binds to and modulates the activity of a cysteine-type endopeptidase involved in the apoptotic process." [GOC:jl, GOC:mtg_apoptosis, PMID:14744432, Wikipedia:Caspase]
-comment: This term should only be used in cases when the regulator directly interacts with the enzyme and does not itself catalyze a covalent modification of it, such as phosphorylation or proteolytic cleavage.
+def: "OBSOLETE. Binds to and modulates the activity of a cysteine-type endopeptidase involved in the apoptotic process." [GOC:jl, GOC:mtg_apoptosis, PMID:14744432, Wikipedia:Caspase]
+comment: The reason for obsoletion is that this term is pre-composed and should be represented as a GO-CAM model.
 synonym: "caspase regulator activity" BROAD []
-is_a: GO:0030234 ! enzyme regulator activity
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33099" xsd:anyURI
+is_obsolete: true
+replaced_by: GO:0061135
 
 [Term]
 id: GO:0043029
@@ -259290,10 +259522,9 @@
 synonym: "membrane-enclosed organelle" EXACT []
 xref: NIF_Subcellular:sao414196390
 is_a: GO:0043226 ! organelle
-intersection_of: GO:0043226 ! organelle
-intersection_of: has_part GO:0016020 ! membrane
 relationship: has_part GO:0016020 ! membrane
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/28153" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33121" xsd:anyURI
 
 [Term]
 id: GO:0043228
@@ -261943,10 +262174,11 @@
 
 [Term]
 id: GO:0043464
-name: L-malate catabolic process
+name: (S)-malate catabolic process
 namespace: biological_process
-def: "The chemical reactions and pathways resulting in the breakdown of L-malate." [PMID:10427020, PMID:8808948]
+def: "The chemical reactions and pathways resulting in the breakdown of (S)-malate." [PMID:10427020, PMID:8808948]
 comment: Despite the synonym 'malolactic fermentation', this is not an ATP-generating fermentation process. See MetaCyc:PWY-7685.
+synonym: "L-malate catabolic process" EXACT []
 synonym: "L-malate fermentation" BROAD []
 synonym: "malate fermentation" BROAD []
 synonym: "malo-lactate fermentation" EXACT []
@@ -261961,6 +262193,7 @@
 property_value: skos:narrowMatch MetaCyc:PWY-7686
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/29511" xsd:anyURI
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/31634" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33059" xsd:anyURI
 
 [Term]
 id: GO:0043465
@@ -262051,10 +262284,11 @@
 id: GO:0043473
 name: pigmentation
 namespace: biological_process
-def: "The accumulation of pigment in an organism, tissue or cell, either by increased deposition or by increased number of cells." [GOC:jl]
+def: "The accumulation or redistribution of pigment in an organism, tissue or cell, by increased deposition of pigment, by an increased number of pigment-containing cells, or by a change in the distribution of pigment within cells or tissues." [GOC:jl, PMID:32898924]
 subset: goslim_chembl
 subset: goslim_pir
 is_a: GO:0008150 ! biological_process
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/20843" xsd:anyURI
 
 [Term]
 id: GO:0043474
@@ -262081,24 +262315,25 @@
 
 [Term]
 id: GO:0043476
-name: pigment accumulation
+name: obsolete pigment accumulation
 namespace: biological_process
-def: "The aggregation of coloring matter in a particular location in an organism, tissue or cell, occurring in response to some external stimulus." [GOC:jl]
+def: "OBSOLETE. The aggregation of coloring matter in a particular location in an organism, tissue or cell, occurring in response to some external stimulus." [GOC:jl]
+comment: The reason for obsoletion is that this term is not clearly defined and usage has been inconsistent.
 synonym: "pigment accumulation in response to external stimulus" EXACT []
-is_a: GO:0009605 ! response to external stimulus
-is_a: GO:0043473 ! pigmentation
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/20843" xsd:anyURI
+is_obsolete: true
+replaced_by: GO:0043473
 
 [Term]
 id: GO:0043477
-name: pigment biosynthetic process involved in pigment accumulation
+name: obsolete pigment biosynthetic process involved in pigment accumulation
 namespace: biological_process
-def: "The chemical reactions and pathways resulting in the formation of a pigment, any general or particular coloring matter in living organisms, resulting in pigment accumulation." [GOC:dph, GOC:jl, GOC:tb]
+def: "OBSOLETE. The chemical reactions and pathways resulting in the formation of a pigment, any general or particular coloring matter in living organisms, resulting in pigment accumulation." [GOC:dph, GOC:jl, GOC:tb]
+comment: The reason for obsoletion is that this term is not clearly defined and usage has been inconsistent.
 synonym: "pigment biosynthetic process during pigment accumulation" RELATED [GOC:dph, GOC:tb]
-is_a: GO:0043474 ! pigment metabolic process involved in pigmentation
-is_a: GO:0046148 ! pigment biosynthetic process
-intersection_of: GO:0046148 ! pigment biosynthetic process
-intersection_of: part_of GO:0043476 ! pigment accumulation
-relationship: part_of GO:0043476 ! pigment accumulation
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/20843" xsd:anyURI
+is_obsolete: true
+replaced_by: GO:0043474
 
 [Term]
 id: GO:0043478
@@ -262106,40 +262341,47 @@
 namespace: biological_process
 def: "The aggregation of coloring matter in a particular location in an organism, tissue or cell, occurring in response to a UV light stimulus." [GOC:jl]
 is_a: GO:0009411 ! response to UV
-is_a: GO:0043476 ! pigment accumulation
+is_a: GO:0043473 ! pigmentation
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/20843" xsd:anyURI
 
 [Term]
 id: GO:0043479
-name: pigment accumulation in tissues in response to UV light
+name: obsolete pigment accumulation in tissues in response to UV light
 namespace: biological_process
-def: "The aggregation of coloring matter in a particular location in a tissue, occurring in response to a UV light stimulus." [GOC:jl]
-is_a: GO:0043478 ! pigment accumulation in response to UV light
-is_a: GO:0043480 ! pigment accumulation in tissues
+def: "OBSOLETE. The aggregation of coloring matter in a particular location in a tissue, occurring in response to a UV light stimulus." [GOC:jl]
+comment: The reason for obsoletion is that this term is not clearly defined and usage has been inconsistent.
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/20843" xsd:anyURI
+is_obsolete: true
+replaced_by: GO:0043478
 
 [Term]
 id: GO:0043480
-name: pigment accumulation in tissues
+name: obsolete pigment accumulation in tissues
 namespace: biological_process
-def: "The aggregation of coloring matter in a particular location in a tissue, occurring in response to an external stimulus." [GOC:jl]
+def: "OBSOLETE. The aggregation of coloring matter in a particular location in a tissue, occurring in response to an external stimulus." [GOC:jl]
+comment: The reason for obsoletion is that this term is not clearly defined and usage has been inconsistent.
 synonym: "organismal pigment accumulation" EXACT []
-is_a: GO:0032501 ! multicellular organismal process
-is_a: GO:0043476 ! pigment accumulation
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/20843" xsd:anyURI
+is_obsolete: true
+replaced_by: GO:0043473
 
 [Term]
 id: GO:0043481
 name: anthocyanin accumulation in tissues in response to UV light
 namespace: biological_process
 def: "The aggregation of the pigment anthocyanin in a particular location in a tissue, occurring in response to a UV light stimulus." [GOC:jl]
-is_a: GO:0043479 ! pigment accumulation in tissues in response to UV light
+is_a: GO:0032501 ! multicellular organismal process
+is_a: GO:0043478 ! pigment accumulation in response to UV light
 
 [Term]
 id: GO:0043482
-name: cellular pigment accumulation
+name: obsolete cellular pigment accumulation
 namespace: biological_process
-def: "The aggregation of coloring matter in a particular location in a cell, occurring in response to some external stimulus." [GOC:jl]
-is_a: GO:0033059 ! cellular pigmentation
-is_a: GO:0043476 ! pigment accumulation
-is_a: GO:0051716 ! cellular response to stimulus
+def: "OBSOLETE. The aggregation of coloring matter in a particular location in a cell, occurring in response to some external stimulus." [GOC:jl]
+comment: The reason for obsoletion is that this term is not clearly defined and usage has been inconsistent.
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/20843" xsd:anyURI
+is_obsolete: true
+replaced_by: GO:0033059
 
 [Term]
 id: GO:0043483
@@ -262227,7 +262469,7 @@
 xref: Wikipedia:Malate-aspartate_shuttle
 is_a: GO:0019674 ! NAD+ metabolic process
 relationship: has_part GO:0004069 ! L-aspartate:2-oxoglutarate transaminase activity
-relationship: has_part GO:0030060 ! L-malate dehydrogenase (NAD+) activity
+relationship: has_part GO:0030060 ! (S)-malate dehydrogenase (NAD+) activity
 relationship: has_part GO:1990542 ! mitochondrial transmembrane transport
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/28982" xsd:anyURI
 
@@ -264916,15 +265158,17 @@
 
 [Term]
 id: GO:0043743
-name: LPPG:FO 2-phospho-L-lactate transferase activity
+name: LPPG:FO (2S)-2-phospholactate transferase activity
 namespace: molecular_function
 def: "Catalysis of the reaction: 7,8-didemethyl-8-hydroxy-5-deazariboflavin + lactyl-2-diphospho-5'-guanosine = coenzyme F420-0 + GMP." [PMID:11888293]
+synonym: "LPPG:FO 2-phospho-L-lactate transferase activity" EXACT []
 xref: EC:2.7.8.28
 xref: RHEA:27510
 is_a: GO:0016773 ! phosphotransferase activity, alcohol group as acceptor
 property_value: skos:exactMatch EC:2.7.8.28
 property_value: skos:exactMatch RHEA:27510
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/30193" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33059" xsd:anyURI
 
 [Term]
 id: GO:0043744
@@ -265340,11 +265584,12 @@
 id: GO:0043773
 name: coenzyme F420-0 gamma-glutamyl ligase activity
 namespace: molecular_function
-def: "Catalysis of the reactions: (1) GTP + F420-0 + L-glutamate = GDP + phosphate + F420-1, and (2) GTP + F420-1 + L-glutamate = GDP + phosphate + gamma-F420-2. This is the GTP-dependent successive addition of two L-glutamates to the L-lactyl phosphodiester of 7,8-didemethyl-8-hydroxy-5-deazariboflavin (F420-0) to form F420-0-glutamyl-glutamate (F420-2), with a gamma-linkage between the two glutamates." [PMID:17669425]
+def: "Catalysis of the reactions: (1) GTP + F420-0 + L-glutamate = GDP + phosphate + F420-1, and (2) GTP + F420-1 + L-glutamate = GDP + phosphate + gamma-F420-2. This is the GTP-dependent successive addition of two L-glutamates to the (S)-lactyl phosphodiester of 7,8-didemethyl-8-hydroxy-5-deazariboflavin (F420-0) to form F420-0-glutamyl-glutamate (F420-2), with a gamma-linkage between the two glutamates." [PMID:17669425]
 synonym: "F420-0 gamma-glutamyl ligase activity" EXACT []
 is_a: GO:0016881 ! acid-amino acid ligase activity
 relationship: has_part GO:0052618 ! coenzyme F420-0:L-glutamate ligase activity
 relationship: has_part GO:0052619 ! coenzyme F420-1:gamma-L-glutamate ligase activity
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33059" xsd:anyURI
 
 [Term]
 id: GO:0043774
@@ -265576,7 +265821,7 @@
 id: GO:0043795
 name: glyceraldehyde oxidoreductase activity
 namespace: molecular_function
-def: "Catalysis of the reaction: A + D-glyceraldehyde + H2O = (R)-glycerate + AH2 + H+." [PMID:10095793, RHEA:36047]
+def: "Catalysis of the reaction: A + D-glyceraldehyde + H2O = D-glycerate + AH2 + H+." [PMID:10095793, RHEA:36047]
 xref: EC:1.2.99.8
 xref: RHEA:30783
 xref: RHEA:36047
@@ -265585,6 +265830,7 @@
 property_value: skos:exactMatch RHEA:36047
 property_value: skos:narrowMatch RHEA:30783
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/30193" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33059" xsd:anyURI
 
 [Term]
 id: GO:0043796
@@ -265857,13 +266103,14 @@
 id: GO:0043814
 name: phospholactate guanylyltransferase activity
 namespace: molecular_function
-def: "Catalysis of the reaction: 2-phospho-(S)-lactate + GTP = lactyl-2-diphospho-5'-guanosine + diphosphate." [PMID:18260642, RHEA:63424]
+def: "Catalysis of the reaction: (2S)-2-phospholactate + GTP = lactyl-2-diphospho-5'-guanosine + diphosphate." [PMID:18260642, RHEA:63424]
 xref: EC:2.7.7.68
 xref: RHEA:63424
 is_a: GO:0070568 ! guanylyltransferase activity
 property_value: skos:exactMatch EC:2.7.7.68
 property_value: skos:exactMatch RHEA:63424
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/30193" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33059" xsd:anyURI
 
 [Term]
 id: GO:0043815
@@ -266832,7 +267079,7 @@
 name: malolactic enzyme activity
 namespace: molecular_function
 def: "Catalysis of the reaction: (S)-malate + H+ = (S)-lactate + CO2." [PMID:3139053, RHEA:46276]
-comment: This function is part of the process of degradation of L-malic acid by lactic acid bacteria.
+comment: This function is part of the process of degradation of (S)-malic acid by lactic acid bacteria.
 synonym: "MleS" RELATED []
 xref: EC:4.1.1.101
 xref: MetaCyc:RXN-16819
@@ -266843,6 +267090,7 @@
 property_value: skos:exactMatch RHEA:46276
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/28324" xsd:anyURI
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/29701" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33059" xsd:anyURI
 
 [Term]
 id: GO:0043884
@@ -267034,9 +267282,8 @@
 synonym: "acetyl CoA synthetase acetyltransferase activity" EXACT []
 synonym: "Pat enzyme" BROAD []
 synonym: "protein acetyltransferase activity" BROAD []
-is_a: GO:0055104 ! ligase inhibitor activity
 is_a: GO:0061733 ! protein-lysine-acetyltransferase activity
-relationship: negatively_regulates GO:0003987 ! acetyl-CoA synthetase activity
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32973" xsd:anyURI
 
 [Term]
 id: GO:0043895
@@ -267833,15 +268080,17 @@
 
 [Term]
 id: GO:0043959
-name: L-erythro-3-methylmalyl-CoA lyase activity
+name: (2R,3S)-3-methylmalyl-CoA lyase activity
 namespace: molecular_function
 def: "Catalysis of the reaction: (2R,3S)-beta-methylmalyl-CoA = glyoxylate + propanoyl-CoA." [RHEA:38259]
 synonym: "HpcH/HpaI aldolase" RELATED []
+synonym: "L-erythro-3-methylmalyl-CoA lyase activity" EXACT []
 xref: RHEA:38259
 is_a: GO:0016833 ! oxo-acid-lyase activity
 property_value: skos:broadMatch EC:4.1.3.24
 property_value: skos:exactMatch RHEA:38259
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/28011" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33059" xsd:anyURI
 
 [Term]
 id: GO:0043960
@@ -267919,7 +268168,9 @@
 def: "OBSOLETE. The modification of histone H3 by the addition of an acetyl group." [GOC:jl]
 comment: This term was obsoleted because it represents a molecular function.
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/24294" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32672" xsd:anyURI
 is_obsolete: true
+consider: GO:0010484
 
 [Term]
 id: GO:0043967
@@ -267928,7 +268179,9 @@
 def: "OBSOLETE. The modification of histone H4 by the addition of an acetyl group." [GOC:jl]
 comment: This term was obsoleted because it represents a molecular function.
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/24294" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32672" xsd:anyURI
 is_obsolete: true
+consider: GO:0010485
 
 [Term]
 id: GO:0043968
@@ -267937,7 +268190,9 @@
 def: "OBSOLETE. The modification of histone H2A by the addition of an acetyl group." [GOC:jl]
 comment: This term was obsoleted because it represents a molecular function.
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/24294" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32672" xsd:anyURI
 is_obsolete: true
+consider: GO:0043998
 
 [Term]
 id: GO:0043969
@@ -267946,7 +268201,9 @@
 def: "OBSOLETE. The modification of histone H2B by the addition of an acetyl group." [GOC:jl]
 comment: This term was obsoleted because it represents a molecular function.
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/24294" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32672" xsd:anyURI
 is_obsolete: true
+consider: GO:0044013
 
 [Term]
 id: GO:0043970
@@ -267957,7 +268214,9 @@
 synonym: "histone H3 acetylation at K9" EXACT []
 synonym: "histone H3K9 acetylation" EXACT []
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/24294" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32672" xsd:anyURI
 is_obsolete: true
+consider: GO:0043992
 
 [Term]
 id: GO:0043971
@@ -267968,7 +268227,9 @@
 synonym: "histone H3 acetylation at K18" EXACT []
 synonym: "histone H3K18 acetylation" EXACT []
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/24294" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32672" xsd:anyURI
 is_obsolete: true
+consider: GO:0043993
 
 [Term]
 id: GO:0043972
@@ -267979,7 +268240,9 @@
 synonym: "histone H3 acetylation at K23" EXACT []
 synonym: "histone H3K23 acetylation" EXACT []
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/24294" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32672" xsd:anyURI
 is_obsolete: true
+consider: GO:0043994
 
 [Term]
 id: GO:0043973
@@ -267990,7 +268253,9 @@
 synonym: "histone H3 acetylation at K4" EXACT []
 synonym: "histone H3K4 acetylation" EXACT []
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/24294" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32672" xsd:anyURI
 is_obsolete: true
+consider: GO:0044016
 
 [Term]
 id: GO:0043974
@@ -268001,7 +268266,9 @@
 synonym: "histone H3 acetylation at K27" EXACT []
 synonym: "histone H3K27 acetylation" EXACT []
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/24294" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32672" xsd:anyURI
 is_obsolete: true
+consider: GO:0044017
 
 [Term]
 id: GO:0043975
@@ -268035,7 +268302,9 @@
 comment: This term was obsoleted because it represents a molecular function.
 synonym: "histone H2A acetylation at K5" EXACT []
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/24294" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32672" xsd:anyURI
 is_obsolete: true
+consider: GO:0043999
 
 [Term]
 id: GO:0043978
@@ -268056,7 +268325,9 @@
 comment: This term was obsoleted because it represents a molecular function.
 synonym: "histone H2B acetylation at K5" EXACT []
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/24294" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32672" xsd:anyURI
 is_obsolete: true
+consider: GO:0044014
 
 [Term]
 id: GO:0043980
@@ -268066,7 +268337,9 @@
 comment: This term was obsoleted because it represents a molecular function.
 synonym: "histone H2B acetylation at K12" EXACT []
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/24294" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32672" xsd:anyURI
 is_obsolete: true
+consider: GO:0044015
 
 [Term]
 id: GO:0043981
@@ -268076,7 +268349,9 @@
 comment: This term was obsoleted because it represents a molecular function.
 synonym: "histone H4 acetylation at K5" EXACT []
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/24294" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32672" xsd:anyURI
 is_obsolete: true
+consider: GO:0043995
 
 [Term]
 id: GO:0043982
@@ -268086,7 +268361,9 @@
 comment: This term was obsoleted because it represents a molecular function.
 synonym: "histone H4 acetylation at K8" EXACT []
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/24294" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32672" xsd:anyURI
 is_obsolete: true
+consider: GO:0043996
 
 [Term]
 id: GO:0043983
@@ -268096,7 +268373,9 @@
 comment: This term was obsoleted because it represents a molecular function.
 synonym: "histone H4 acetylation at K12" EXACT []
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/24294" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32672" xsd:anyURI
 is_obsolete: true
+consider: GO:0043997
 
 [Term]
 id: GO:0043984
@@ -268106,7 +268385,9 @@
 comment: This term was obsoleted because it represents a molecular function.
 synonym: "histone H4 acetylation at K16" EXACT []
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/24294" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32672" xsd:anyURI
 is_obsolete: true
+consider: GO:0046972
 
 [Term]
 id: GO:0043985
@@ -268118,7 +268399,9 @@
 synonym: "histone H4 R3 methylation" EXACT []
 synonym: "histone H4R3me" EXACT []
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/24294" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32672" xsd:anyURI
 is_obsolete: true
+consider: GO:0044020
 
 [Term]
 id: GO:0043987
@@ -269907,7 +270190,9 @@
 synonym: "histone H3 acetylation at K14" EXACT []
 synonym: "histone H3K14 acetylation" EXACT []
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/24294" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32672" xsd:anyURI
 is_obsolete: true
+consider: GO:0036408
 created_by: jl
 creation_date: 2009-08-11T03:40:43Z
 
@@ -270219,7 +270504,7 @@
 name: protein folding chaperone
 namespace: molecular_function
 def: "Binding to a protein or a protein-containing complex to assist the protein folding process." [GOC:mtg_cambridge_2009]
-comment: Note that a protein folding chaperone binds an unfolded protein to fold it. Do not confuse with unfolded protein holdase activity, which binds an unfolded protein and keeps it unfolded to deliver it to its final destination.
+comment: Note that a protein folding chaperone binds an unfolded protein to fold it. Do not confuse with unfolded protein holdase activity (GO:0140309), which binds an unfolded protein and keeps it unfolded to deliver it to its final destination, or with protein-containing complex assembly chaperone activity (GO:7770176), which binds a subunit or subcomplex and hands it on during complex assembly without actively folding it.
 subset: goslim_chembl
 subset: goslim_drosophila
 subset: goslim_generic
@@ -273263,7 +273548,7 @@
 synonym: "venom-mediated suppression of platelet agglutination" RELATED []
 synonym: "venom-mediated suppression of thrombocyte aggregation" EXACT []
 is_a: GO:0044483 ! venom-mediated perturbation of hemostasis
-is_a: GO:7770155 ! venom-mediated suppression of cell adhesion
+is_a: GO:7770175 ! venom-mediated suppression of cell-cell adhesion
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/18979" xsd:anyURI
 created_by: jl
 creation_date: 2012-01-19T02:36:44Z
@@ -274455,10 +274740,11 @@
 id: GO:0044571
 name: [2Fe-2S] cluster assembly
 namespace: biological_process
-def: "The incorporation of two iron atoms and two sulfur atoms into an iron-sulfur cluster." [GOC:jl, GOC:mengo_curators, GOC:pde, GOC:tt, GOC:vw, PMID:15952888]
+def: "The formation of a [2Fe-2S] cluster as part of the maturation of an iron-sulfur protein." [GOC:jl, GOC:mengo_curators, GOC:pde, GOC:tt, GOC:vw, PMID:15952888]
 synonym: "2Fe-2S cluster assembly" EXACT []
 synonym: "[2Fe-2S] cluster biosynthetic process" RELATED []
 is_a: GO:0016226 ! iron-sulfur cluster assembly
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/29551" xsd:anyURI
 created_by: jl
 creation_date: 2012-04-18T03:06:30Z
 
@@ -274466,10 +274752,11 @@
 id: GO:0044572
 name: [4Fe-4S] cluster assembly
 namespace: biological_process
-def: "The incorporation of four iron atoms and four sulfur atoms into an iron-sulfur cluster." [GOC:jl, GOC:mengo_curators, GOC:pde, GOC:tt, GOC:vw, PMID:15952888]
+def: "The formation of a [4Fe-4S] cluster as part of the maturation of an iron-sulfur protein." [GOC:jl, GOC:mengo_curators, GOC:pde, GOC:tt, GOC:vw, PMID:15952888]
 synonym: "4Fe-4S cluster assembly" EXACT []
 synonym: "[4Fe-4S] cluster biosynthetic process" RELATED []
 is_a: GO:0016226 ! iron-sulfur cluster assembly
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/29551" xsd:anyURI
 created_by: jl
 creation_date: 2012-04-18T03:19:23Z
 
@@ -275353,7 +275640,9 @@
 def: "OBSOLETE. The modification of histone H3 by addition of two methyl groups to lysine at position 4 of the histone." [GOC:jl, PMID:21875999]
 comment: This term was obsoleted because it represents a molecular function.
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/24294" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32672" xsd:anyURI
 is_obsolete: true
+consider: GO:0140946
 created_by: jl
 creation_date: 2012-07-11T01:27:33Z
 
@@ -276335,10 +276624,11 @@
 id: GO:0044751
 name: cellular response to human chorionic gonadotropin stimulus
 namespace: biological_process
-def: "Any process that results in a change in state or activity of a cell (in terms of movement, secretion, enzyme production, gene expression, etc.) as a result of a human chorionic gonadotropin stimulus." [PMID:21325635]
+def: "Any process that results in a change in state or activity of a cell (in terms of movement, secretion, enzyme production, gene expression, etc.) as a result of a human chorionic gonadotropin stimulus." [PMID:28937611]
 synonym: "cellular response to human chorionic gonadotrophin stimulus" EXACT [GOC:dph]
 is_a: GO:0044752 ! response to human chorionic gonadotropin
 is_a: GO:0071371 ! cellular response to gonadotropin stimulus
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33136" xsd:anyURI
 created_by: jl
 creation_date: 2012-11-20T16:19:45Z
 
@@ -276346,9 +276636,10 @@
 id: GO:0044752
 name: response to human chorionic gonadotropin
 namespace: biological_process
-def: "Any process that results in a change in state or activity of a cell or organism (in terms of movement, secretion, enzyme production, gene expression, etc.) as a result of a human chorionic gonadotropin stimulus." [PMID:21325635]
+def: "Any process that results in a change in state or activity of a cell or organism (in terms of movement, secretion, enzyme production, gene expression, etc.) as a result of a human chorionic gonadotropin stimulus." [PMID:28937611]
 synonym: "response to human chorionic gonadotropin stimulus" EXACT [GOC:dos]
 is_a: GO:0034698 ! response to gonadotropin
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33136" xsd:anyURI
 created_by: jl
 creation_date: 2012-11-20T16:21:08Z
 
@@ -276874,7 +277165,9 @@
 def: "OBSOLETE. The process by which G-quadruplex (also known as G4) DNA, which is a four-stranded DNA structure held together by guanine base pairing, is unwound or 'melted'." [GOC:jl, GOC:se, PMID:23657261]
 comment: The reason for obsoletion is that the term represents a molecular function.
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/29153" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32672" xsd:anyURI
 is_obsolete: true
+consider: GO:0160225
 created_by: jl
 creation_date: 2013-09-10T16:16:16Z
 
@@ -281629,6 +281922,7 @@
 synonym: "pole plasm oskar mRNA localization" RELATED []
 is_a: GO:0019094 ! germ plasm mRNA localization
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32233" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32991" xsd:anyURI
 
 [Term]
 id: GO:0045453
@@ -289390,8 +289684,10 @@
 id: GO:0046011
 name: regulation of oskar mRNA translation
 namespace: biological_process
-def: "Any process that modulates the frequency, rate or extent of oskar mRNA translation. To ensure the localization of Oskar protein at the posterior pole of the oocyte, translation of oskar mRNA is repressed during its transport to the posterior pole and activated upon localization of the mRNA at the posterior cortex." [GOC:curators, PMID:12538512]
+def: "Any process that modulates the frequency, rate or extent of translation of oskar mRNA." [GOC:curators, PMID:12538512]
+comment: To ensure the localization of Oskar protein at the posterior pole of the oocyte, translation of oskar mRNA is repressed during its transport to the posterior pole and activated upon localization of the mRNA at the posterior cortex.
 is_a: GO:0006417 ! regulation of translation
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32991" xsd:anyURI
 
 [Term]
 id: GO:0046012
@@ -294662,7 +294958,7 @@
 namespace: biological_process
 def: "The chemical reactions and pathways involving creatinine, 2-amino-1,5-dihydro-1-methyl-4H-imidazol-4-one, an end product of creatine metabolism and a normal constituent of urine." [ISBN:0198506732]
 synonym: "creatinine metabolism" EXACT []
-is_a: GO:0072338 ! lactam metabolic process
+is_a: GO:0044281 ! small molecule metabolic process
 
 [Term]
 id: GO:0046450
@@ -294688,13 +294984,16 @@
 
 [Term]
 id: GO:0046452
-name: dihydrofolate metabolic process
+name: obsolete dihydrofolate metabolic process
 namespace: biological_process
-def: "The chemical reactions and pathways involving dihydrofolate, the dihydroxylated derivative of folate." [ISBN:0198506732]
+def: "OBSOLETE. The chemical reactions and pathways involving dihydrofolate, the dihydroxylated derivative of folate." [ISBN:0198506732]
+comment: The reason for obsoletion is that the terms are not clearly defined and usage has been inconsistent.
 synonym: "dihydrofolate metabolism" EXACT []
 synonym: "dihydrofolate reduction" NARROW []
-is_a: GO:0006760 ! folic acid-containing compound metabolic process
-is_a: GO:0043648 ! dicarboxylic acid metabolic process
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33025" xsd:anyURI
+is_obsolete: true
+consider: GO:0006235
+consider: GO:0046654
 
 [Term]
 id: GO:0046453
@@ -295144,11 +295443,13 @@
 
 [Term]
 id: GO:0046491
-name: L-methylmalonyl-CoA metabolic process
+name: (R)-methylmalonyl-CoA metabolic process
 namespace: biological_process
-def: "The chemical reactions and pathways involving L-methylmalonyl-CoA, the L-enantiomer of 2-carboxypropanoyl-CoA. S-methylmalonyl-CoA is an intermediate in the beta oxidation of odd-numbered fatty acids in animals." [GOC:jsg, GOC:mah, ISBN:0198506732]
+def: "The chemical reactions and pathways involving (R)-methylmalonyl-CoA, the (R)-enantiomer of 2-carboxypropanoyl-CoA. (R)-methylmalonyl-CoA is an intermediate in the beta oxidation of odd-numbered fatty acids in animals." [GOC:jsg, GOC:mah, ISBN:0198506732]
+synonym: "L-methylmalonyl-CoA metabolic process" EXACT []
 synonym: "L-methylmalonyl-CoA metabolism" EXACT []
 is_a: GO:0006637 ! acyl-CoA metabolic process
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33059" xsd:anyURI
 
 [Term]
 id: GO:0046492
@@ -295897,11 +296198,12 @@
 
 [Term]
 id: GO:0046553
-name: D-malate dehydrogenase (decarboxylating) (NAD+) activity
+name: (R)-malate dehydrogenase (decarboxylating) (NAD+) activity
 namespace: molecular_function
 def: "Catalysis of the reaction: (R)-malate + NAD+ = CO2 + NADH + pyruvate." [RHEA:18365]
 synonym: "(R)-malate:NAD+ oxidoreductase (decarboxylating)" RELATED [EC:1.1.1.83]
 synonym: "bifunctional L(+)-tartrate dehydrogenase-D(+)-malate (decarboxylating)" RELATED [EC:1.1.1.83]
+synonym: "D-malate dehydrogenase (decarboxylating) (NAD+) activity" EXACT []
 synonym: "D-malate dehydrogenase activity" RELATED [EC:1.1.1.83]
 synonym: "D-malic enzyme" RELATED [EC:1.1.1.83]
 xref: EC:1.1.1.83
@@ -295913,13 +296215,15 @@
 property_value: skos:exactMatch EC:1.1.1.83
 property_value: skos:exactMatch RHEA:18365
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/30193" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33059" xsd:anyURI
 
 [Term]
 id: GO:0046554
-name: L-malate dehydrogenase (NADP+) activity
+name: (S)-malate dehydrogenase (NADP+) activity
 namespace: molecular_function
 def: "Catalysis of the reaction: (S)-malate + NADP+ = oxaloacetate + NADPH + H+." [RHEA:10824]
 synonym: "(S)-malate:NADP+ oxidoreductase activity" RELATED [EC:1.1.1.82, KEGG_REACTION:R00343]
+synonym: "L-malate dehydrogenase (NADP+) activity" EXACT []
 synonym: "malate NADP dehydrogenase activity" RELATED [EC:1.1.1.82]
 synonym: "malic dehydrogenase (nicotinamide adenine dinucleotide phosphate)" RELATED [EC:1.1.1.82]
 synonym: "NADP malate dehydrogenase activity" RELATED [EC:1.1.1.82]
@@ -295934,6 +296238,7 @@
 property_value: skos:exactMatch EC:1.1.1.82
 property_value: skos:exactMatch RHEA:10824
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/30193" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33059" xsd:anyURI
 
 [Term]
 id: GO:0046555
@@ -296372,7 +296677,6 @@
 synonym: "enniatin synthesis" EXACT []
 is_a: GO:0017000 ! antibiotic biosynthetic process
 is_a: GO:0050763 ! depsipeptide biosynthetic process
-is_a: GO:0072339 ! lactam biosynthetic process
 is_a: GO:1901336 ! lactone biosynthetic process
 
 [Term]
@@ -297256,7 +297560,7 @@
 namespace: biological_process
 def: "The chemical reactions and pathways involving tetrahydrofolate, 5,6,7,8-tetrahydrofolic acid, a folate derivative bearing additional hydrogens on the pterin group." [ISBN:0198506732]
 synonym: "tetrahydrofolate metabolism" EXACT []
-is_a: GO:0006760 ! folic acid-containing compound metabolic process
+is_a: GO:0006760 ! folate-containing compound metabolic process
 
 [Term]
 id: GO:0046654
@@ -297270,7 +297574,7 @@
 xref: MetaCyc:PWY-6613
 xref: MetaCyc:PWY-6614
 xref: MetaCyc:PWY2DNV-11
-is_a: GO:0009396 ! folic acid-containing compound biosynthetic process
+is_a: GO:0009396 ! folate-containing compound biosynthetic process
 is_a: GO:0046653 ! tetrahydrofolate metabolic process
 property_value: skos:narrowMatch MetaCyc:PWY-6613
 property_value: skos:narrowMatch MetaCyc:PWY-6614
@@ -297279,60 +297583,63 @@
 
 [Term]
 id: GO:0046655
-name: folic acid metabolic process
+name: folate metabolic process
 namespace: biological_process
-def: "The chemical reactions and pathways involving folic acid, pteroylglutamic acid. Folic acid is widely distributed as a member of the vitamin B complex and is essential for the synthesis of purine and pyrimidines." [ISBN:0198506732]
-synonym: "folate metabolic process" EXACT []
+def: "The chemical reactions and pathways involving folate (pteroylglutamate). Folate is widely distributed as a member of the vitamin B complex and is essential for the synthesis of purine and pyrimidines." [ISBN:0198506732]
 synonym: "folate metabolism" EXACT []
-synonym: "folic acid metabolism" EXACT []
-synonym: "vitamin B9 metabolic process" EXACT []
-synonym: "vitamin B9 metabolism" EXACT []
-synonym: "vitamin M metabolic process" EXACT []
-synonym: "vitamin M metabolism" EXACT []
+synonym: "folic acid metabolic process" RELATED []
+synonym: "folic acid metabolism" RELATED []
+synonym: "vitamin B9 metabolic process" BROAD []
+synonym: "vitamin B9 metabolism" BROAD []
+synonym: "vitamin M metabolic process" RELATED []
+synonym: "vitamin M metabolism" RELATED []
 xref: Reactome:R-HSA-196757 "Metabolism of folate and pterines"
-is_a: GO:0006760 ! folic acid-containing compound metabolic process
+is_a: GO:0006760 ! folate-containing compound metabolic process
 is_a: GO:0043648 ! dicarboxylic acid metabolic process
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33117" xsd:anyURI
 
 [Term]
 id: GO:0046656
-name: folic acid biosynthetic process
+name: folate biosynthetic process
 namespace: biological_process
-def: "The chemical reactions and pathways resulting in the formation of folic acid, pteroylglutamic acid." [GOC:ai]
+def: "The chemical reactions and pathways resulting in the formation of folate (pteroylglutamate), a vitamin B9 compound composed of a pterin, 4-aminobenzoate and L-glutamate." [GOC:ai, PMID:21275646]
 synonym: "folate biosynthesis" EXACT []
-synonym: "folate biosynthetic process" EXACT []
-synonym: "folic acid anabolism" EXACT []
-synonym: "folic acid biosynthesis" EXACT []
-synonym: "folic acid formation" EXACT []
-synonym: "folic acid synthesis" EXACT []
-synonym: "vitamin B9 biosynthesis" EXACT []
-synonym: "vitamin B9 biosynthetic process" EXACT []
-synonym: "vitamin M biosynthesis" EXACT []
-synonym: "vitamin M biosynthetic process" EXACT []
-xref: Wikipedia:Folic_acid
-is_a: GO:0009396 ! folic acid-containing compound biosynthetic process
+synonym: "folic acid anabolism" RELATED []
+synonym: "folic acid biosynthesis" RELATED []
+synonym: "folic acid biosynthetic process" RELATED []
+synonym: "folic acid formation" RELATED []
+synonym: "folic acid synthesis" RELATED []
+synonym: "vitamin B9 biosynthesis" BROAD []
+synonym: "vitamin B9 biosynthetic process" BROAD []
+synonym: "vitamin M biosynthesis" RELATED []
+synonym: "vitamin M biosynthetic process" RELATED []
+xref: Wikipedia:Folate
+is_a: GO:0009396 ! folate-containing compound biosynthetic process
 is_a: GO:0042364 ! water-soluble vitamin biosynthetic process
 is_a: GO:0043650 ! dicarboxylic acid biosynthetic process
-is_a: GO:0046655 ! folic acid metabolic process
+is_a: GO:0046655 ! folate metabolic process
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/28388" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33117" xsd:anyURI
 
 [Term]
 id: GO:0046657
-name: folic acid catabolic process
+name: folate catabolic process
 namespace: biological_process
-def: "The chemical reactions and pathways resulting in the breakdown of folic acid, pteroylglutamic acid." [GOC:ai]
-synonym: "folate catabolic process" EXACT []
+def: "The chemical reactions and pathways resulting in the breakdown of folate (pteroylglutamate)." [GOC:ai]
 synonym: "folate catabolism" EXACT []
-synonym: "folic acid breakdown" EXACT []
-synonym: "folic acid catabolism" EXACT []
-synonym: "folic acid degradation" EXACT []
-synonym: "vitamin B9 catabolic process" EXACT []
-synonym: "vitamin B9 catabolism" EXACT []
-synonym: "vitamin M catabolic process" EXACT []
-synonym: "vitamin M catabolism" EXACT []
-is_a: GO:0009397 ! folic acid-containing compound catabolic process
+synonym: "folic acid breakdown" RELATED []
+synonym: "folic acid catabolic process" RELATED []
+synonym: "folic acid catabolism" RELATED []
+synonym: "folic acid degradation" RELATED []
+synonym: "vitamin B9 catabolic process" BROAD []
+synonym: "vitamin B9 catabolism" BROAD []
+synonym: "vitamin M catabolic process" RELATED []
+synonym: "vitamin M catabolism" RELATED []
+is_a: GO:0009397 ! folate-containing compound catabolic process
 is_a: GO:0042365 ! water-soluble vitamin catabolic process
 is_a: GO:0043649 ! dicarboxylic acid catabolic process
-is_a: GO:0046655 ! folic acid metabolic process
+is_a: GO:0046655 ! folate metabolic process
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33117" xsd:anyURI
 
 [Term]
 id: GO:0046658
@@ -299774,7 +300081,7 @@
 synonym: "tetrahydrofolyl-[Glu](n) metabolic process" EXACT []
 synonym: "tetrahydrofolyl-[Glu](n) metabolism" EXACT []
 synonym: "tetrahydrofolylpolyglutamate metabolism" EXACT []
-is_a: GO:0006760 ! folic acid-containing compound metabolic process
+is_a: GO:0006760 ! folate-containing compound metabolic process
 
 [Term]
 id: GO:0046901
@@ -299790,7 +300097,7 @@
 synonym: "tetrahydrofolylpolyglutamate formation" EXACT []
 synonym: "tetrahydrofolylpolyglutamate synthesis" EXACT []
 synonym: "THF polyglutamylation" EXACT [GOC:bf, KEGG:ec00790]
-is_a: GO:0009396 ! folic acid-containing compound biosynthetic process
+is_a: GO:0009396 ! folate-containing compound biosynthetic process
 is_a: GO:0046900 ! tetrahydrofolylpolyglutamate metabolic process
 
 [Term]
@@ -300357,7 +300664,7 @@
 id: GO:0046951
 name: ketone body biosynthetic process
 namespace: biological_process
-def: "The chemical reactions and pathways resulting in the formation of ketone bodies, any one of the three substances: acetoacetate, D-3-hydroxybutyrate (beta-hydroxybutyrate) or acetone. Biosynthesis involves the formation of hydroxymethylglutaryl-CoA, which is cleaved to acetate and acetyl-CoA." [MetaCyc:PWY66-367]
+def: "The chemical reactions and pathways resulting in the formation of ketone bodies, any one of the three substances: acetoacetate, (R)-3-hydroxybutyrate (beta-hydroxybutyrate) or acetone. Biosynthesis involves the formation of hydroxymethylglutaryl-CoA, which is cleaved to acetate and acetyl-CoA." [MetaCyc:PWY66-367]
 synonym: "ketogenesis" EXACT []
 synonym: "ketone body anabolism" EXACT []
 synonym: "ketone body biosynthesis" EXACT []
@@ -300368,12 +300675,13 @@
 is_a: GO:0044283 ! small molecule biosynthetic process
 is_a: GO:1901570 ! fatty acid derivative biosynthetic process
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/31806" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33059" xsd:anyURI
 
 [Term]
 id: GO:0046952
 name: ketone body catabolic process
 namespace: biological_process
-def: "The chemical reactions and pathways resulting in the breakdown of ketone bodies, any one of the three substances: acetoacetate, D-3-hydroxybutyrate (beta-hydroxybutyrate) or acetone. Ketone bodies can be used as an energy source as an alternative to glucose. Utilization of ketone bodies in peripheral tissues involves conversion of acetoacetate to acetoacetyl-CoA, which is then converted to two molecules of acetyl-CoA." [MetaCyc:PWY66-368]
+def: "The chemical reactions and pathways resulting in the breakdown of ketone bodies, any one of the three substances: acetoacetate, (R)-3-hydroxybutyrate (beta-hydroxybutyrate) or acetone. Ketone bodies can be used as an energy source as an alternative to glucose. Utilization of ketone bodies in peripheral tissues involves conversion of acetoacetate to acetoacetyl-CoA, which is then converted to two molecules of acetyl-CoA." [MetaCyc:PWY66-368]
 synonym: "ketolysis" EXACT [MetaCyc:PWY66-368]
 synonym: "ketone body breakdown" EXACT []
 synonym: "ketone body catabolism" EXACT []
@@ -300385,6 +300693,7 @@
 is_a: GO:1901569 ! fatty acid derivative catabolic process
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/31806" xsd:anyURI
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32092" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33059" xsd:anyURI
 
 [Term]
 id: GO:0046956
@@ -301852,10 +302161,11 @@
 
 [Term]
 id: GO:0047051
-name: D-lactate dehydrogenase (cytochrome c-553) activity
+name: (R)-lactate dehydrogenase (cytochrome c-553) activity
 namespace: molecular_function
 def: "Catalysis of the reaction: (R)-lactate + 2 [Fe(III)cytochrome c553] = 2 [Fe(II)cytochrome c553] + 2 H+ + pyruvate." [RHEA:16465]
 synonym: "(R)-lactate:ferricytochrome-c-553 2-oxidoreductase activity" RELATED [EC:1.1.2.5]
+synonym: "D-lactate dehydrogenase (cytochrome c-553) activity" EXACT []
 xref: EC:1.1.2.5
 xref: MetaCyc:1.1.2.5-RXN
 xref: RHEA:16465
@@ -301863,6 +302173,7 @@
 property_value: skos:exactMatch EC:1.1.2.5
 property_value: skos:exactMatch RHEA:16465
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/30193" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33059" xsd:anyURI
 
 [Term]
 id: GO:0047052
@@ -303100,10 +303411,11 @@
 
 [Term]
 id: GO:0047124
-name: L-erythro-3,5-diaminohexanoate dehydrogenase activity
+name: (3S,5S)-3,5-diaminohexanoate dehydrogenase activity
 namespace: molecular_function
 def: "Catalysis of the reaction: (3S,5S)-3,5-diaminohexanoate + H2O + NAD+ = (S)-5-amino-3-oxo-hexanoate + H+ + NADH + NH4." [EC:1.4.1.11, RHEA:19633]
 synonym: "L-3,5-diaminohexanoate dehydrogenase activity" RELATED [EC:1.4.1.11]
+synonym: "L-erythro-3,5-diaminohexanoate dehydrogenase activity" EXACT []
 synonym: "L-erythro-3,5-diaminohexanoate:NAD+ oxidoreductase (deaminating)" RELATED [EC:1.4.1.11]
 xref: EC:1.4.1.11
 xref: KEGG_REACTION:R03349
@@ -303113,6 +303425,7 @@
 property_value: skos:exactMatch EC:1.4.1.11
 property_value: skos:exactMatch RHEA:19633
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/30193" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33059" xsd:anyURI
 
 [Term]
 id: GO:0047125
@@ -303457,7 +303770,7 @@
 id: GO:0047144
 name: 2-acylglycerol-3-phosphate O-acyltransferase activity
 namespace: molecular_function
-def: "Catalysis of the reaction: 2-acyl-sn-glycerol 3-phosphate + acyl-CoA = L-phosphatidate + CoA." [GOC:ab, RHEA:14233]
+def: "Catalysis of the reaction: 2-acyl-sn-glycerol 3-phosphate + acyl-CoA = a 1,2-diacyl-sn-glycerol 3-phosphate + CoA." [GOC:ab, RHEA:14233]
 synonym: "2-acylglycerophosphate acyltransferase activity" RELATED [EC:2.3.1.52]
 synonym: "acyl-CoA:2-acyl-sn-glycerol 3-phosphate O-acyltransferase activity" RELATED [EC:2.3.1.52]
 xref: EC:2.3.1.52
@@ -303467,6 +303780,7 @@
 property_value: skos:exactMatch EC:2.3.1.52
 property_value: skos:exactMatch RHEA:14233
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/30193" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33059" xsd:anyURI
 
 [Term]
 id: GO:0047145
@@ -303643,7 +303957,7 @@
 id: GO:0047154
 name: methylmalonyl-CoA carboxytransferase activity
 namespace: molecular_function
-def: "Catalysis of the reaction: pyruvate + D-methylmalonyl-CoA = oxaloacetic acid + propionyl-CoA." [EC:2.1.3.1, MetaCyc:2.1.3.1-RXN]
+def: "Catalysis of the reaction: pyruvate + (S)-methylmalonyl-CoA = oxaloacetic acid + propionyl-CoA." [EC:2.1.3.1, MetaCyc:2.1.3.1-RXN]
 synonym: "(S)-2-methyl-3-oxopropanoyl-CoA:pyruvate" RELATED [EC:2.1.3.1]
 synonym: "(S)-2-methyl-3-oxopropanoyl-CoA:pyruvate carboxyltransferase activity" RELATED [EC:2.1.3.1]
 synonym: "(S)-methylmalonyl-CoA:pyruvate carboxyltransferase activity" RELATED [EC:2.1.3.1]
@@ -303661,6 +303975,7 @@
 property_value: skos:exactMatch EC:2.1.3.1
 property_value: skos:exactMatch RHEA:20764
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/30193" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33059" xsd:anyURI
 
 [Term]
 id: GO:0047155
@@ -312060,7 +312375,7 @@
 id: GO:0047619
 name: acylcarnitine hydrolase activity
 namespace: molecular_function
-def: "Catalysis of the reaction: an O-acyl-L-carnitine + H2O = L-carnitine + a fatty acid + H+." [EC:3.1.1.28, MetaCyc:ACYLCARNITINE-HYDROLASE-RXN, RHEA:17101]
+def: "Catalysis of the reaction: an O-acyl-(R)-carnitine + H2O = (R)-carnitine + a fatty acid + H+." [EC:3.1.1.28, MetaCyc:ACYLCARNITINE-HYDROLASE-RXN, RHEA:17101]
 synonym: "carnitine ester hydrolase activity" RELATED [EC:3.1.1.28]
 synonym: "HACH" RELATED [EC:3.1.1.28]
 synonym: "high activity acylcarnitine hydrolase activity" RELATED [EC:3.1.1.28]
@@ -312077,6 +312392,7 @@
 property_value: skos:exactMatch RHEA:17101
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/30193" xsd:anyURI
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32928" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33059" xsd:anyURI
 
 [Term]
 id: GO:0047620
@@ -312117,7 +312433,7 @@
 id: GO:0047621
 name: acylpyruvate hydrolase activity
 namespace: molecular_function
-def: "Catalysis of the reaction: a 3-acylpyruvate + H2O = a carboxylate + pyruvate." [RHEA:19009]
+def: "Catalysis of the reaction: a 3-acylpyruvate + H2O = a carboxylate + pyruvate + H+." [RHEA:19009]
 synonym: "3-acylpyruvate acylhydrolase activity" RELATED [EC:3.7.1.5]
 xref: EC:3.7.1.5
 xref: MetaCyc:ACYLPYRUVATE-HYDROLASE-RXN
@@ -312127,6 +312443,7 @@
 property_value: skos:exactMatch EC:3.7.1.5
 property_value: skos:exactMatch RHEA:19009
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/30193" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33066" xsd:anyURI
 
 [Term]
 id: GO:0047622
@@ -315573,12 +315890,12 @@
 
 [Term]
 id: GO:0047808
-name: D(-)-tartrate dehydratase activity
+name: D-tartrate dehydratase activity
 namespace: molecular_function
 def: "Catalysis of the reaction: D-tartrate = H2O + oxaloacetate." [EC:4.2.1.81, RHEA:18289]
 synonym: "(S,S)-tartrate hydro-lyase (oxaloacetate-forming)" RELATED [EC:4.2.1.81]
 synonym: "(S,S)-tartrate hydro-lyase activity" RELATED [EC:4.2.1.81]
-synonym: "D-tartrate dehydratase activity" RELATED [EC:4.2.1.81]
+synonym: "D(-)-tartrate dehydratase activity" EXACT []
 xref: EC:4.2.1.81
 xref: KEGG_REACTION:R00340
 xref: MetaCyc:D--TARTRATE-DEHYDRATASE-RXN
@@ -315587,16 +315904,17 @@
 property_value: skos:exactMatch EC:4.2.1.81
 property_value: skos:exactMatch RHEA:18289
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/30193" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33059" xsd:anyURI
 
 [Term]
 id: GO:0047809
-name: D-lactate dehydrogenase activity
+name: (R)-lactate dehydrogenase activity
 namespace: molecular_function
 def: "Catalysis of the reaction: (R)-lactate + A = AH(2) + pyruvate." [RHEA:15089]
 synonym: "(R)-2-hydroxy-acid:(acceptor) 2-oxidoreductase activity" RELATED [EC:1.1.99.6]
-synonym: "(R)-lactate dehydrogenase activity" EXACT []
 synonym: "2-hydroxy acid dehydrogenase activity" RELATED [EC:1.1.99.6]
 synonym: "D-2-hydroxy-acid dehydrogenase activity" BROAD []
+synonym: "D-lactate dehydrogenase activity" EXACT []
 xref: EC:1.1.99.6
 xref: KEGG_REACTION:R00297
 xref: MetaCyc:D-2-HYDROXY-ACID-DEHYDROGENASE-RXN
@@ -315609,6 +315927,7 @@
 property_value: skos:narrowMatch RHEA:62968
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/30132" xsd:anyURI
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/30193" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33059" xsd:anyURI
 
 [Term]
 id: GO:0047810
@@ -315867,10 +316186,11 @@
 
 [Term]
 id: GO:0047825
-name: D-lactate-2-sulfatase activity
+name: (R)-lactate-2-sulfatase activity
 namespace: molecular_function
 def: "Catalysis of the reaction: (R)-2-O-sulfolactate + H2O = (R)-lactate + H+ + sulfate." [EC:3.1.6.17, RHEA:20337]
 synonym: "(S)-2-O-sulfolactate 2-sulfohydrolase activity" RELATED [EC:3.1.6.17]
+synonym: "D-lactate-2-sulfatase activity" EXACT []
 synonym: "D-lactate-2-sulphatase activity" EXACT []
 xref: EC:3.1.6.17
 xref: KEGG_REACTION:R01448
@@ -315880,6 +316200,7 @@
 property_value: skos:exactMatch EC:3.1.6.17
 property_value: skos:exactMatch RHEA:20337
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/30193" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33059" xsd:anyURI
 
 [Term]
 id: GO:0047826
@@ -318905,7 +319226,7 @@
 id: GO:0047998
 name: hyoscyamine (6S)-dioxygenase activity
 namespace: molecular_function
-def: "Catalysis of the reaction: 2-oxoglutarate + L-hyoscyamine + O2 = (6S)-6-hydroxyhyoscyamine + CO2 + succinate." [EC:1.14.11.11, RHEA:12629]
+def: "Catalysis of the reaction: 2-oxoglutarate + (S)-hyoscyamine + O2 = (6S)-6-hydroxyhyoscyamine + CO2 + succinate." [EC:1.14.11.11, RHEA:12629]
 synonym: "hyoscyamine (6S)-hydroxylase activity" RELATED [EC:1.14.11.11]
 synonym: "hyoscyamine 6-beta-hydroxylase activity" RELATED [EC:1.14.11.11]
 synonym: "hyoscyamine 6-hydroxylase activity" RELATED [EC:1.14.11.11]
@@ -318920,6 +319241,7 @@
 property_value: skos:exactMatch EC:1.14.11.11
 property_value: skos:exactMatch RHEA:12629
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/30193" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33059" xsd:anyURI
 
 [Term]
 id: GO:0047999
@@ -319136,18 +319458,19 @@
 name: receptor ligand activity
 namespace: molecular_function
 alt_id: GO:0071884
-def: "The activity of a gene product that interacts with a receptor to effect a change in the activity of the receptor. Ligands may be produced by the same cell that expresses the receptor. Ligands may also be expressed at the plasma membrane of an adjacent cell (e.g. Notch ligands) or be secreted and diffuse extracellularly from their point of origin to the receiving cell (e.g. interleukins)." [GOC:kv, GOC:molecular_function_refactoring, GOC:pdt]
+def: "The activity of a gene product that interacts with a receptor to activate it. Ligands may be produced by the same cell that expresses the receptor. Ligands may also be expressed at the plasma membrane of an adjacent cell (e.g. Notch ligands) or be secreted and diffuse extracellularly from their point of origin to the receiving cell (e.g. interleukins)." [GOC:kv, GOC:molecular_function_refactoring, GOC:pdt]
 subset: goslim_chembl
 subset: goslim_drosophila
 subset: goslim_generic
 synonym: "agonist" BROAD []
-synonym: "receptor agonist activity" RELATED [GOC:molecular_function_refactoring]
+synonym: "receptor agonist activity" EXACT [GOC:molecular_function_refactoring]
 synonym: "signaling molecule" BROAD []
 synonym: "signaling receptor ligand activity" EXACT []
 is_a: GO:0030546 ! signaling receptor activator activity
 relationship: has_part GO:0005102 ! signaling receptor binding
 relationship: part_of GO:0007165 ! signal transduction
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/14220" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/14275" xsd:anyURI
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/27076" xsd:anyURI
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/31015" xsd:anyURI
 created_by: mah
@@ -319159,9 +319482,9 @@
 namespace: molecular_function
 def: "The activity of a gene product that interacts with a receptor to decrease the ability of the receptor agonist to bind and activate the receptor." [GOC:ceb, ISBN:0198506732]
 comment: This term should only be used in cases when the regulator directly interacts with its target and does not itself catalyze a covalent modification of it, such as phosphorylation or proteolytic cleavage.
-synonym: "receptor ligand activity" BROAD [GOC:mtg_signaling]
 is_a: GO:0030547 ! signaling receptor inhibitor activity
 relationship: has_part GO:0005102 ! signaling receptor binding
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/14275" xsd:anyURI
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/31015" xsd:anyURI
 
 [Term]
@@ -319580,9 +319903,11 @@
 id: GO:0048066
 name: developmental pigmentation
 namespace: biological_process
-def: "The developmental process that results in the deposition of coloring matter in an organism, tissue or cell." [ISBN:0582227089]
+def: "The developmental process that results in the establishment of the pigmentation pattern of an organism, tissue or organ." [ISBN:0582227089]
 synonym: "pigmentation during development" RELATED []
+is_a: GO:0032502 ! developmental process
 is_a: GO:0043473 ! pigmentation
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/20843" xsd:anyURI
 
 [Term]
 id: GO:0048067
@@ -319604,12 +319929,14 @@
 id: GO:0048070
 name: regulation of developmental pigmentation
 namespace: biological_process
-def: "Any process that modulates the frequency, rate or extent of the developmental process that results in the deposition of coloring matter in an organism." [GOC:dph, GOC:jid, GOC:tb]
+def: "Any process that modulates the frequency, rate or extent of developmental pigmentation." [GOC:dph, GOC:jid, GOC:tb]
 synonym: "regulation of pigmentation during development" EXACT [GOC:dph, GOC:tb]
+is_a: GO:0050793 ! regulation of developmental process
 is_a: GO:0120305 ! regulation of pigmentation
 intersection_of: GO:0065007 ! biological regulation
 intersection_of: regulates GO:0048066 ! developmental pigmentation
 relationship: regulates GO:0048066 ! developmental pigmentation
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/20843" xsd:anyURI
 
 [Term]
 id: GO:0048071
@@ -319732,7 +320059,6 @@
 synonym: "inhibition of cuticle pigmentation" NARROW []
 is_a: GO:0048079 ! regulation of cuticle pigmentation
 is_a: GO:0048086 ! negative regulation of developmental pigmentation
-is_a: GO:0051093 ! negative regulation of developmental process
 is_a: GO:0051241 ! negative regulation of multicellular organismal process
 intersection_of: GO:0065007 ! biological regulation
 intersection_of: negatively_regulates GO:0048067 ! cuticle pigmentation
@@ -319750,7 +320076,6 @@
 synonym: "upregulation of cuticle pigmentation" EXACT []
 is_a: GO:0048079 ! regulation of cuticle pigmentation
 is_a: GO:0048087 ! positive regulation of developmental pigmentation
-is_a: GO:0051094 ! positive regulation of developmental process
 is_a: GO:0051240 ! positive regulation of multicellular organismal process
 intersection_of: GO:0065007 ! biological regulation
 intersection_of: positively_regulates GO:0048067 ! cuticle pigmentation
@@ -319813,32 +320138,34 @@
 id: GO:0048086
 name: negative regulation of developmental pigmentation
 namespace: biological_process
-def: "Any process that decreases the frequency, rate or extent of the developmental process that results in the deposition of coloring matter in an organism." [GOC:dph, GOC:jid, GOC:tb]
+def: "Any process that decreases the frequency, rate or extent of developmental pigmentation." [GOC:dph, GOC:jid, GOC:tb]
 synonym: "down regulation of developmental pigmentation" EXACT [GOC:dph, GOC:tb]
 synonym: "down-regulation of developmental pigmentation" EXACT [GOC:dph, GOC:tb]
 synonym: "downregulation of developmental pigmentation" EXACT [GOC:dph, GOC:tb]
 synonym: "inhibition of pigmentation" NARROW []
 is_a: GO:0048070 ! regulation of developmental pigmentation
-is_a: GO:0048519 ! negative regulation of biological process
+is_a: GO:0051093 ! negative regulation of developmental process
 intersection_of: GO:0065007 ! biological regulation
 intersection_of: negatively_regulates GO:0048066 ! developmental pigmentation
 relationship: negatively_regulates GO:0048066 ! developmental pigmentation
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/20843" xsd:anyURI
 
 [Term]
 id: GO:0048087
 name: positive regulation of developmental pigmentation
 namespace: biological_process
-def: "Any process that increases the frequency, rate or extent of the developmental process that results in the deposition of coloring matter in an organism." [GOC:dph, GOC:jid, GOC:tb]
+def: "Any process that increases the frequency, rate or extent of developmental pigmentation." [GOC:dph, GOC:jid, GOC:tb]
 synonym: "activation of developmental pigmentation" NARROW [GOC:dph, GOC:tb]
 synonym: "stimulation of developmental pigmentation" NARROW [GOC:dph, GOC:tb]
 synonym: "up regulation of developmental pigmentation" EXACT [GOC:dph]
 synonym: "up-regulation of developmental pigmentation" EXACT [GOC:dph, GOC:tb]
 synonym: "upregulation of developmental pigmentation" EXACT [GOC:dph, GOC:tb]
 is_a: GO:0048070 ! regulation of developmental pigmentation
-is_a: GO:0048518 ! positive regulation of biological process
+is_a: GO:0051094 ! positive regulation of developmental process
 intersection_of: GO:0065007 ! biological regulation
 intersection_of: positively_regulates GO:0048066 ! developmental pigmentation
 relationship: positively_regulates GO:0048066 ! developmental pigmentation
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/20843" xsd:anyURI
 
 [Term]
 id: GO:0048088
@@ -319846,7 +320173,6 @@
 namespace: biological_process
 def: "Any process that modulates the frequency, rate or extent of establishment of a pattern of pigment in males." [GOC:jid]
 is_a: GO:0048070 ! regulation of developmental pigmentation
-is_a: GO:0050793 ! regulation of developmental process
 is_a: GO:2000241 ! regulation of reproductive process
 intersection_of: GO:0065007 ! biological regulation
 intersection_of: regulates GO:0048094 ! male pigmentation
@@ -319858,7 +320184,6 @@
 namespace: biological_process
 def: "Any process that modulates the frequency, rate or extent of establishment of a pattern of pigment in females." [GOC:jid]
 is_a: GO:0048070 ! regulation of developmental pigmentation
-is_a: GO:0050793 ! regulation of developmental process
 is_a: GO:2000241 ! regulation of reproductive process
 intersection_of: GO:0065007 ! biological regulation
 intersection_of: regulates GO:0048095 ! female pigmentation
@@ -319875,7 +320200,6 @@
 synonym: "inhibition of female pigmentation" NARROW []
 is_a: GO:0048086 ! negative regulation of developmental pigmentation
 is_a: GO:0048089 ! regulation of female pigmentation
-is_a: GO:0051093 ! negative regulation of developmental process
 is_a: GO:0051241 ! negative regulation of multicellular organismal process
 is_a: GO:2000242 ! negative regulation of reproductive process
 intersection_of: GO:0065007 ! biological regulation
@@ -319894,7 +320218,6 @@
 synonym: "upregulation of female pigmentation" EXACT []
 is_a: GO:0048087 ! positive regulation of developmental pigmentation
 is_a: GO:0048089 ! regulation of female pigmentation
-is_a: GO:0051094 ! positive regulation of developmental process
 is_a: GO:0051240 ! positive regulation of multicellular organismal process
 is_a: GO:2000243 ! positive regulation of reproductive process
 intersection_of: GO:0065007 ! biological regulation
@@ -319912,7 +320235,6 @@
 synonym: "inhibition of male pigmentation" NARROW []
 is_a: GO:0048086 ! negative regulation of developmental pigmentation
 is_a: GO:0048088 ! regulation of male pigmentation
-is_a: GO:0051093 ! negative regulation of developmental process
 is_a: GO:0051241 ! negative regulation of multicellular organismal process
 is_a: GO:2000242 ! negative regulation of reproductive process
 intersection_of: GO:0065007 ! biological regulation
@@ -319931,7 +320253,6 @@
 synonym: "upregulation of male pigmentation" EXACT []
 is_a: GO:0048087 ! positive regulation of developmental pigmentation
 is_a: GO:0048088 ! regulation of male pigmentation
-is_a: GO:0051094 ! positive regulation of developmental process
 is_a: GO:0051240 ! positive regulation of multicellular organismal process
 is_a: GO:2000243 ! positive regulation of reproductive process
 intersection_of: GO:0065007 ! biological regulation
@@ -320561,9 +320882,12 @@
 name: Golgi vesicle transport
 namespace: biological_process
 def: "The directed movement of substances into, out of or within the Golgi apparatus, mediated by vesicles." [GOC:jid, ISBN:0716731363, PMID:10219233]
+comment: This term should not be used for direct annotation. It should be possible to make a more specific annotation to one of the children of this term.
+subset: gocheck_do_not_annotate
 subset: goslim_yeast
 synonym: "Golgi-derived vesicle transport" RELATED []
 is_a: GO:0016192 ! vesicle-mediated transport
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33051" xsd:anyURI
 
 [Term]
 id: GO:0048194
@@ -325945,8 +326269,9 @@
 namespace: biological_process
 def: "Steps required to form a membrane-bounded organelle into a pigment granule containing pigment. Maturation is a developmental process, independent of morphogenetic (shape) change, that is required for a cell or structure to attain its fully functional state." [GOC:dgh, GOC:jid, GOC:mh]
 is_a: GO:0021700 ! developmental maturation
-is_a: GO:0043482 ! cellular pigment accumulation
+is_a: GO:0033059 ! cellular pigmentation
 relationship: part_of GO:0050931 ! pigment cell differentiation
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/20843" xsd:anyURI
 
 [Term]
 id: GO:0048758
@@ -333206,7 +333531,7 @@
 id: GO:0050320
 name: tartrate epimerase activity
 namespace: molecular_function
-def: "Catalysis of the reaction: L-tartrate = (2R,3S)-tartrate." [EC:5.1.2.5, RHEA:22212]
+def: "Catalysis of the reaction: L-tartrate = meso-tartrate." [EC:5.1.2.5, RHEA:22212]
 synonym: "tartaric racemase activity" RELATED [EC:5.1.2.5]
 xref: EC:5.1.2.5
 xref: KEGG_REACTION:R02546
@@ -333216,6 +333541,7 @@
 property_value: skos:exactMatch EC:5.1.2.5
 property_value: skos:exactMatch RHEA:22212
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/30193" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33059" xsd:anyURI
 
 [Term]
 id: GO:0050321
@@ -336339,18 +336665,21 @@
 id: GO:0050511
 name: undecaprenyldiphospho-muramoylpentapeptide beta-N-acetylglucosaminyltransferase activity
 namespace: molecular_function
-def: "Catalysis of the reaction: Mur2Ac(oyl-L-Ala-gamma-D-Glu-L-Lys-D-Ala-D-Ala)-di-trans,octa-cis-undecaprenyl diphosphate + UDP-N-acetyl-alpha-D-glucosamine = beta-D-GlcNAc-(1->4)-Mur2Ac(oyl-L-Ala-gamm-D-Glu-L-Lys-D-Ala-D-Ala)-di-trans,octa-cis-undecaprenyl diphosphate + H+ + UDP." [RHEA:23192]
+def: "Catalysis of the reaction: di-trans,octa-cis-undecaprenyl diphospho-N-acetyl-alpha-D-muramoyl-pentapeptide + UDP-N-acetyl-alpha-D-glucosamine = di-trans,octa-cis-undecaprenyl diphospho-[N-acetyl-beta-D-glucosaminyl-(1->4)]-N-acetyl-alpha-D-muramoyl-pentapeptide + H+ + UDP." [EC:2.4.1.227, PMID:1649817]
+comment: This term covers any stem peptide. The third residue of the L-alanyl-gamma-D-glutamyl-X-D-alanyl-D-alanine stem peptide is L-lysine in most Gram-positive bacteria and meso-2,6-diaminopimelate in Gram-negative and some Gram-positive bacteria. For the meso-2,6-diaminopimelate-specific activity, consider GO:0051991.
 synonym: "MurG transferase activity" RELATED [EC:2.4.1.227]
 synonym: "UDP-N-acetyl-D-glucosamine:N-acetyl-alpha-D-muramyl(oyl-L-Ala- gamma-D-Glu-L-Lys-D-Ala-D-Ala)-diphosphoundecaprenol beta-1,4-N-acetylglucosaminyltransferase activity" RELATED [EC:2.4.1.227]
 synonym: "UDP-N-acetylglucosamine--N-acetylmuramyl-(pentapeptide) pyrophosphoryl-undecaprenol N-acetylglucosamine transferase activity" RELATED [EC:2.4.1.227]
 synonym: "undecaprenyl-PP-MurNAc-pentapeptide-UDPGlcNAc GlcNAc transferase activity" RELATED [EC:2.4.1.227]
 synonym: "undecaprenyldiphospho-muramoylpentapeptide b-N-acetylglucosaminyltransferase activity" EXACT []
+xref: EC:2.4.1.227
 xref: MetaCyc:RXN-8976
 xref: RHEA:23192
 is_a: GO:0008375 ! acetylglucosaminyltransferase activity
-property_value: skos:broadMatch EC:2.4.1.227
-property_value: skos:exactMatch RHEA:23192
+property_value: skos:exactMatch EC:2.4.1.227
+property_value: skos:narrowMatch RHEA:23192
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/28070" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32882" xsd:anyURI
 
 [Term]
 id: GO:0050512
@@ -343407,7 +343736,7 @@
 comment: This term was made obsolete because it represents a process.
 synonym: "protein tetramerization activity" EXACT []
 is_obsolete: true
-replaced_by: GO:0051262
+consider: GO:0005515
 
 [Term]
 id: GO:0051075
@@ -343822,7 +344151,7 @@
 id: GO:0051108
 name: carnitine-CoA ligase activity
 namespace: molecular_function
-def: "Catalysis of the reaction: D-carnitine + CoA + ATP = AMP + diphosphate + D-carnitinyl-CoA." [MetaCyc:DCARNCOALIG-RXN]
+def: "Catalysis of the reaction: (S)-carnitine + CoA + ATP = AMP + diphosphate + (S)-carnitinyl-CoA." [PMID:18266698, RHEA:30543]
 synonym: "carnitine synthetase activity" EXACT []
 synonym: "crotonobetaine/carnitine-CoA ligase activity" BROAD []
 xref: MetaCyc:DCARNCOALIG-RXN
@@ -343830,14 +344159,18 @@
 is_a: GO:0016405 ! CoA-ligase activity
 property_value: skos:exactMatch RHEA:30543
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/30193" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32927" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33059" xsd:anyURI
 
 [Term]
 id: GO:0051109
-name: crotonobetaine-CoA ligase activity
+name: crotonobetaine/carnitine-CoA ligase activity
 namespace: molecular_function
 def: "Catalysis of the reaction: (R)-carnitine + ATP + CoA = (R)-carnitinyl-CoA + AMP + diphosphate. Also catalyzes the transfer of CoA to crotonobetaine and gamma-butyrobetaine." [EC:6.2.1.48]
-synonym: "crotonobetaine-CoA synthase activity" EXACT []
-synonym: "crotonobetaine/carnitine-CoA ligase activity" BROAD []
+synonym: "carnitine--CoA ligase activity" RELATED [EC:6.2.1.48]
+synonym: "crotonobetaine-CoA ligase activity" NARROW []
+synonym: "crotonobetaine-CoA synthase activity" NARROW []
+synonym: "trimethylammonium betaine-CoA ligase activity" RELATED []
 xref: EC:6.2.1.48
 xref: MetaCyc:CROTCOALIG-RXN
 xref: RHEA:28514
@@ -343845,11 +344178,13 @@
 xref: RHEA:55960
 is_a: GO:0016405 ! CoA-ligase activity
 property_value: skos:exactMatch EC:6.2.1.48
+property_value: skos:narrowMatch MetaCyc:CROTCOALIG-RXN
 property_value: skos:narrowMatch RHEA:28514
 property_value: skos:narrowMatch RHEA:30079
 property_value: skos:narrowMatch RHEA:55960
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/30193" xsd:anyURI
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/31616" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33049" xsd:anyURI
 
 [Term]
 id: GO:0051110
@@ -344114,6 +344449,7 @@
 namespace: biological_process
 alt_id: GO:0034619
 def: "The aggregation, arrangement and bonding together of a set of components to form a protein complex, mediated by chaperone molecules that do not form part of the finished complex." [GOC:ai]
+comment: For the molecular function of the assembly factors that carry out this process, consider protein-containing complex assembly chaperone activity (GO:7770176). Proteins that only fold subunits should be annotated to protein folding chaperone (GO:0044183).
 synonym: "cellular chaperone-mediated protein complex assembly" EXACT []
 synonym: "chaperone activity" RELATED []
 synonym: "protein complex assembly, multichaperone pathway" EXACT []
@@ -344664,10 +345000,13 @@
 name: nuclear transport
 namespace: biological_process
 def: "The directed movement of substances into, out of, or within the nucleus." [GOC:ai]
+comment: This term should not be used for direct annotation. It should be possible to make a more specific annotation to one of the children of this term.
+subset: gocheck_do_not_annotate
 subset: goslim_yeast
 synonym: "nucleus transport" EXACT []
 xref: Wikipedia:Nuclear_transport
 is_a: GO:0046907 ! intracellular transport
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33051" xsd:anyURI
 
 [Term]
 id: GO:0051170
@@ -345747,31 +346086,39 @@
 
 [Term]
 id: GO:0051259
-name: protein complex oligomerization
+name: obsolete protein complex oligomerization
 namespace: biological_process
 alt_id: GO:0035786
-def: "The process of creating protein oligomers, compounds composed of a small number, usually between three and ten, of component monomers; protein oligomers may be composed of different or identical monomers. Oligomers may be formed by the polymerization of a number of monomers or the depolymerization of a large protein polymer." [GOC:ai, PMID:18293929]
+def: "OBSOLETE. The process of creating protein oligomers, compounds composed of a small number, usually between three and ten, of component monomers; protein oligomers may be composed of different or identical monomers. Oligomers may be formed by the polymerization of a number of monomers or the depolymerization of a large protein polymer." [GOC:ai, PMID:18293929]
+comment: The reason for obsoletion is that capturing the stoichiometry of protein interactions is not within the scope of GO.
 synonym: "protein multimerization" RELATED [GOC:bf]
 synonym: "protein oligomer assembly" EXACT []
 synonym: "protein oligomer biosynthesis" BROAD []
 synonym: "protein oligomer biosynthetic process" BROAD []
 synonym: "protein oligomer formation" EXACT []
 synonym: "protein oligomerization" EXACT []
-is_a: GO:0065003 ! protein-containing complex assembly
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33004" xsd:anyURI
+is_obsolete: true
+consider: GO:0032991
+consider: GO:0065003
 created_by: bf
 creation_date: 2011-04-05T09:57:49Z
 
 [Term]
 id: GO:0051260
-name: protein homooligomerization
+name: obsolete protein homooligomerization
 namespace: biological_process
-def: "The process of creating protein oligomers, compounds composed of a small number, usually between three and ten, of identical component monomers. Oligomers may be formed by the polymerization of a number of monomers or the depolymerization of a large protein polymer." [GOC:ai]
+def: "OBSOLETE. The process of creating protein oligomers, compounds composed of a small number, usually between three and ten, of identical component monomers. Oligomers may be formed by the polymerization of a number of monomers or the depolymerization of a large protein polymer." [GOC:ai]
+comment: The reason for obsoletion is that capturing the stoichiometry of protein interactions is not within the scope of GO.
 synonym: "protein homooligomer assembly" EXACT []
 synonym: "protein homooligomer biosynthesis" EXACT []
 synonym: "protein homooligomer biosynthetic process" EXACT []
 synonym: "protein homooligomer formation" EXACT []
 synonym: "protein homooligomerization activity" RELATED []
-is_a: GO:0051259 ! protein complex oligomerization
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33004" xsd:anyURI
+is_obsolete: true
+consider: GO:0032991
+consider: GO:0065003
 
 [Term]
 id: GO:0051261
@@ -345787,14 +346134,18 @@
 
 [Term]
 id: GO:0051262
-name: protein tetramerization
+name: obsolete protein tetramerization
 namespace: biological_process
-def: "The formation of a protein tetramer, a macromolecular structure consisting of four noncovalently associated identical or nonidentical subunits." [GOC:ecd]
+def: "OBSOLETE. The formation of a protein tetramer, a macromolecular structure consisting of four noncovalently associated identical or nonidentical subunits." [GOC:ecd]
+comment: The reason for obsoletion is that capturing the stoichiometry of protein interactions is not within the scope of GO.
 synonym: "protein tetramer assembly" EXACT []
 synonym: "protein tetramer biosynthesis" EXACT []
 synonym: "protein tetramer biosynthetic process" EXACT []
 synonym: "protein tetramer formation" EXACT []
-is_a: GO:0051259 ! protein complex oligomerization
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33004" xsd:anyURI
+is_obsolete: true
+consider: GO:0032991
+consider: GO:0065003
 
 [Term]
 id: GO:0051263
@@ -346150,38 +346501,48 @@
 
 [Term]
 id: GO:0051289
-name: protein homotetramerization
+name: obsolete protein homotetramerization
 namespace: biological_process
-def: "The formation of a protein homotetramer, a macromolecular structure consisting of four noncovalently associated identical subunits." [GOC:curators]
+def: "OBSOLETE. The formation of a protein homotetramer, a macromolecular structure consisting of four noncovalently associated identical subunits." [GOC:curators]
+comment: The reason for obsoletion is that capturing the stoichiometry of protein interactions is not within the scope of GO.
 synonym: "protein homotetramer assembly" EXACT []
 synonym: "protein homotetramer biosynthesis" EXACT []
 synonym: "protein homotetramer biosynthetic process" EXACT []
 synonym: "protein homotetramer formation" EXACT []
-is_a: GO:0051260 ! protein homooligomerization
-is_a: GO:0051262 ! protein tetramerization
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33004" xsd:anyURI
+is_obsolete: true
+consider: GO:0032991
+consider: GO:0065003
 
 [Term]
 id: GO:0051290
-name: protein heterotetramerization
+name: obsolete protein heterotetramerization
 namespace: biological_process
-def: "The formation of a protein heterotetramer, a macromolecular structure consisting of four noncovalently associated subunits, of which not all are identical." [GOC:curators]
+def: "OBSOLETE. The formation of a protein heterotetramer, a macromolecular structure consisting of four noncovalently associated subunits, of which not all are identical." [GOC:curators]
+comment: The reason for obsoletion is that capturing the stoichiometry of protein interactions is not within the scope of GO.
 synonym: "protein heterotetramer assembly" EXACT []
 synonym: "protein heterotetramer biosynthesis" EXACT []
 synonym: "protein heterotetramer biosynthetic process" EXACT []
 synonym: "protein heterotetramer formation" EXACT []
-is_a: GO:0051262 ! protein tetramerization
-is_a: GO:0051291 ! protein heterooligomerization
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33004" xsd:anyURI
+is_obsolete: true
+consider: GO:0032991
+consider: GO:0065003
 
 [Term]
 id: GO:0051291
-name: protein heterooligomerization
+name: obsolete protein heterooligomerization
 namespace: biological_process
-def: "The process of creating protein oligomers, compounds composed of a small number, usually between three and ten, of component monomers that are not all identical. Oligomers may be formed by the polymerization of a number of monomers or the depolymerization of a large protein polymer." [GOC:ai]
+def: "OBSOLETE. The process of creating protein oligomers, compounds composed of a small number, usually between three and ten, of component monomers that are not all identical. Oligomers may be formed by the polymerization of a number of monomers or the depolymerization of a large protein polymer." [GOC:ai]
+comment: The reason for obsoletion is that capturing the stoichiometry of protein interactions is not within the scope of GO.
 synonym: "protein heterooligomer assembly" EXACT []
 synonym: "protein heterooligomer biosynthesis" EXACT []
 synonym: "protein heterooligomer biosynthetic process" EXACT []
 synonym: "protein heterooligomer formation" EXACT []
-is_a: GO:0051259 ! protein complex oligomerization
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33004" xsd:anyURI
+is_obsolete: true
+consider: GO:0032991
+consider: GO:0065003
 
 [Term]
 id: GO:0051292
@@ -349466,7 +349827,9 @@
 synonym: "histone H3K9me" EXACT []
 synonym: "histone lysine H3 K9 methylation" EXACT []
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/24294" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32672" xsd:anyURI
 is_obsolete: true
+consider: GO:0046974
 
 [Term]
 id: GO:0051568
@@ -349478,7 +349841,9 @@
 synonym: "histone H3K4me" EXACT []
 synonym: "histone lysine H3 K4 methylation" EXACT []
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/24294" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32672" xsd:anyURI
 is_obsolete: true
+consider: GO:0042800
 
 [Term]
 id: GO:0051569
@@ -354471,13 +354836,13 @@
 id: GO:0051991
 name: UDP-N-acetyl-D-glucosamine:N-acetylmuramoyl-L-alanyl-D-glutamyl-meso-2,6-diaminopimelyl-D-alanyl-D-alanine-diphosphoundecaprenol 4-beta-N-acetylglucosaminyltransferase activity
 namespace: molecular_function
-def: "Catalysis of the reaction: di-trans-octa-cis-undecaprenyl diphospho-N-acetyl-alpha-D-muramoyl-L-alanyl-D-glutamyl-meso-2,6-diaminopimeloyl-D-alanyl-D-alanine + UDP-N-acetyl-alpha-D-glucosamine = di-trans-octa-cis-undecaprenyl diphospho-[N-acetyl-alpha-D-glucosaminyl-(1->4)]-N-acetyl-alpha-D-muramoyl-L-alanyl-D-glutamyl-meso-2,6-diaminopimeloyl-D-alanyl-D-alanine + H+ + UDP." [RHEA:31227]
+def: "Catalysis of the reaction: di-trans-octa-cis-undecaprenyl diphospho-N-acetyl-alpha-D-muramoyl-L-alanyl-D-glutamyl-meso-2,6-diaminopimeloyl-D-alanyl-D-alanine + UDP-N-acetyl-alpha-D-glucosamine = di-trans-octa-cis-undecaprenyl diphospho-[N-acetyl-beta-D-glucosaminyl-(1->4)]-N-acetyl-alpha-D-muramoyl-L-alanyl-D-glutamyl-meso-2,6-diaminopimeloyl-D-alanyl-D-alanine + H+ + UDP." [RHEA:31227]
 xref: MetaCyc:NACGLCTRANS-RXN
 xref: RHEA:31227
-is_a: GO:0008375 ! acetylglucosaminyltransferase activity
-property_value: skos:broadMatch EC:2.4.1.227
+is_a: GO:0050511 ! undecaprenyldiphospho-muramoylpentapeptide beta-N-acetylglucosaminyltransferase activity
 property_value: skos:exactMatch RHEA:31227
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/28070" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32882" xsd:anyURI
 created_by: ai
 creation_date: 2010-07-06T11:53:19Z
 
@@ -354486,14 +354851,13 @@
 name: UDP-N-acetylmuramoyl-L-alanyl-D-glutamyl-meso-2,6-diaminopimelyl-D-alanyl-D-alanine:undecaprenyl-phosphate transferase activity
 namespace: molecular_function
 def: "Catalysis of the reaction: di-trans,octa-cis-undecaprenyl phosphate + UDP-N-acetyl-alpha-D-muramoyl-L-alanyl-gamma-D-glutamyl-meso-2,6-diaminopimeloyl-D-alanyl-D-alanine = di-trans-octa-cis-undecaprenyl diphospho-N-acetyl-alpha-D-muramoyl-L-alanyl-D-glutamyl-meso-2,6-diaminopimeloyl-D-alanyl-D-alanine + UMP." [RHEA:28386]
-comment: Note that EC classifies 'UDP-N-acetylmuramoyl-L-alanyl-D-glutamyl-meso-2,6-diaminopimelyl-D-alanyl-D-alanine:undecaprenyl-phosphate transferase activity ; GO:0051992' and 'phospho-N-acetylmuramoyl-pentapeptide-transferase activity ; GO:0008963' under the same EC number, EC:2.7.8.13.
 subset: goslim_chembl
 xref: MetaCyc:PHOSNACMURPENTATRANS-RXN
 xref: RHEA:28386
-is_a: GO:0016780 ! phosphotransferase activity, for other substituted phosphate groups
-property_value: skos:broadMatch EC:2.7.8.13
+is_a: GO:0008963 ! phospho-N-acetylmuramoyl-pentapeptide-transferase activity
 property_value: skos:exactMatch RHEA:28386
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/28070" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32882" xsd:anyURI
 created_by: ai
 creation_date: 2010-07-06T12:10:01Z
 
@@ -366488,40 +366852,45 @@
 id: GO:0060026
 name: convergent extension
 namespace: biological_process
-def: "The morphogenetic process in which an epithelium narrows along one axis and lengthens in a perpendicular axis." [GOC:dgf, GOC:dph, PMID:12062082]
+def: "The morphogenetic process in which a tissue narrows along one axis and lengthens along the perpendicular axis, mainly through polarized cell rearrangements such as cell intercalation. Convergent extension occurs in both epithelial and mesenchymal tissues." [GOC:dgf, GOC:dph, PMID:12062082, PMID:17008934, PMID:19737641]
 xref: Wikipedia:Convergent_extension
-is_a: GO:0002009 ! morphogenesis of an epithelium
+is_a: GO:0048729 ! tissue morphogenesis
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33044" xsd:anyURI
 
 [Term]
 id: GO:0060027
-name: convergent extension involved in gastrulation
+name: obsolete convergent extension involved in gastrulation
 namespace: biological_process
-def: "The morphogenetic process in which an epithelium narrows along one axis and lengthens in a perpendicular axis usually resulting in the formation of the three primary germ layers, ectoderm, mesoderm and endoderm." [GOC:dph, PMID:12062082]
-is_a: GO:0048598 ! embryonic morphogenesis
-is_a: GO:0060026 ! convergent extension
-intersection_of: GO:0060026 ! convergent extension
-intersection_of: part_of GO:0007369 ! gastrulation
-relationship: part_of GO:0007369 ! gastrulation
+def: "OBSOLETE. The morphogenetic process in which a tissue narrows along one axis and lengthens along the perpendicular axis, contributing to the shaping of the germ layers and the elongation of the embryo during gastrulation." [GOC:dph, PMID:12062082]
+comment: The reason for obsoletion is that these terms are pre-composed and should be captured using GO-CAM or annotation extensions.
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32986" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33044" xsd:anyURI
+is_obsolete: true
+consider: GO:0007369
+consider: GO:0060026
 
 [Term]
 id: GO:0060028
-name: convergent extension involved in axis elongation
+name: obsolete convergent extension involved in axis elongation
 namespace: biological_process
-def: "The morphogenetic process in which an epithelium narrows along one axis and lengthens in a perpendicular axis contributing to the lengthening of the axis of an organism." [GOC:dph, PMID:12062082]
-is_a: GO:0060026 ! convergent extension
-intersection_of: GO:0060026 ! convergent extension
-intersection_of: part_of GO:0003401 ! axis elongation
-relationship: part_of GO:0003401 ! axis elongation
+def: "OBSOLETE. The morphogenetic process in which an epithelium narrows along one axis and lengthens in a perpendicular axis contributing to the lengthening of the axis of an organism." [GOC:dph, PMID:12062082]
+comment: The reason for obsoletion is that these terms are pre-composed and should be captured using GO-CAM or annotation extensions.
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32986" xsd:anyURI
+is_obsolete: true
+consider: GO:0003401
+consider: GO:0060026
 
 [Term]
 id: GO:0060029
-name: convergent extension involved in organogenesis
+name: obsolete convergent extension involved in organogenesis
 namespace: biological_process
-def: "The morphogenetic process in which an epithelium narrows along one axis and lengthens in a perpendicular axis contribution to the shaping of an organ." [GOC:dph, PMID:12062082]
-is_a: GO:0060026 ! convergent extension
-intersection_of: GO:0060026 ! convergent extension
-intersection_of: part_of GO:0048513 ! animal organ development
-relationship: part_of GO:0048513 ! animal organ development
+def: "OBSOLETE. The morphogenetic process in which a tissue narrows along one axis and lengthens along the perpendicular axis, contributing to the shaping of an organ." [GOC:dph, PMID:12062082]
+comment: The reason for obsoletion is that these terms are pre-composed and should be captured using GO-CAM or annotation extensions.
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32986" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33044" xsd:anyURI
+is_obsolete: true
+consider: GO:0048513
+consider: GO:0060026
 
 [Term]
 id: GO:0060030
@@ -366529,7 +366898,7 @@
 namespace: biological_process
 def: "The directed migration of individual cells and small groups of cells toward the dorsal midline during gastrulation. This process does not require cell rearrangement." [GOC:dgf, GOC:dph, PMID:12062082]
 is_a: GO:0042074 ! cell migration involved in gastrulation
-relationship: part_of GO:0060027 ! convergent extension involved in gastrulation
+relationship: part_of GO:0060026 ! convergent extension
 
 [Term]
 id: GO:0060031
@@ -366537,7 +366906,7 @@
 namespace: biological_process
 def: "The interdigitation of cells along the mediolateral axis during gastrulation." [GOC:dgf, GOC:dph, PMID:12062082]
 is_a: GO:0042074 ! cell migration involved in gastrulation
-relationship: part_of GO:0060027 ! convergent extension involved in gastrulation
+relationship: part_of GO:0060026 ! convergent extension
 
 [Term]
 id: GO:0060032
@@ -368010,11 +368379,13 @@
 id: GO:0060174
 name: limb bud formation
 namespace: biological_process
-def: "The process pertaining to the initial formation of a limb bud from unspecified parts. This process begins with the formation of a local condensation of mesenchyme cells within the prospective limb field, and ends when a limb bud is recognizable." [GOC:dgh, GOC:dph]
+def: "The process pertaining to the initial formation of a limb bud or paired fin bud from unspecified parts. This process begins with the formation of a local condensation of mesenchyme cells within the prospective limb or fin field, and ends when a limb or fin bud is recognizable." [GOC:dgh, GOC:dph]
 synonym: "limb formation" EXACT []
 synonym: "limbbud formation" EXACT []
+synonym: "paired fin bud formation" NARROW []
 is_a: GO:0048646 ! anatomical structure formation involved in morphogenesis
 relationship: part_of GO:0035108 ! limb morphogenesis
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/18641" xsd:anyURI
 
 [Term]
 id: GO:0060175
@@ -370799,12 +371170,14 @@
 
 [Term]
 id: GO:0060447
-name: bud outgrowth involved in lung branching
+name: obsolete bud outgrowth involved in lung branching
 namespace: biological_process
-def: "The process in which a region of the lung epithelium initiates an outgrowth." [GOC:dph, GOC:mtg_lung]
+def: "OBSOLETE. The process in which a region of the lung epithelium initiates an outgrowth." [GOC:dph, GOC:mtg_lung]
+comment: The reason for obsoletion is that these terms are pre-composed and should be captured using GO-CAM or annotation extensions.
 synonym: "bud formation involved in lung branching" EXACT [GOC:dph, GOC:mtg_lung]
-is_a: GO:0060602 ! branch elongation of an epithelium
-relationship: part_of GO:0060441 ! epithelial tube branching involved in lung morphogenesis
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32986" xsd:anyURI
+is_obsolete: true
+consider: GO:0060441
 
 [Term]
 id: GO:0060448
@@ -370819,11 +371192,14 @@
 
 [Term]
 id: GO:0060449
-name: bud elongation involved in lung branching
+name: obsolete bud elongation involved in lung branching
 namespace: biological_process
-def: "The process in which a bud in the lung grows out from the point where it is formed." [GOC:dph, GOC:mtg_lung]
-is_a: GO:0060602 ! branch elongation of an epithelium
-relationship: part_of GO:0060441 ! epithelial tube branching involved in lung morphogenesis
+def: "OBSOLETE. The process in which a bud in the lung grows out from the point where it is formed." [GOC:dph, GOC:mtg_lung]
+comment: The reason for obsoletion is that these terms are pre-composed and should be captured using GO-CAM or annotation extensions.
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32986" xsd:anyURI
+is_obsolete: true
+consider: GO:0060441
+consider: GO:0060602
 
 [Term]
 id: GO:0060450
@@ -371358,12 +371734,15 @@
 
 [Term]
 id: GO:0060503
-name: bud dilation involved in lung branching
+name: obsolete bud dilation involved in lung branching
 namespace: biological_process
-def: "The process in which a bud in the lung increases radially." [GOC:dph]
+def: "OBSOLETE. The process in which a bud in the lung increases radially." [GOC:dph]
+comment: The reason for obsoletion is that these terms are pre-composed and should be captured using GO-CAM or annotation extensions.
 synonym: "bud expansion" EXACT [GOC:dph]
-is_a: GO:0003401 ! axis elongation
-relationship: part_of GO:0060441 ! epithelial tube branching involved in lung morphogenesis
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32986" xsd:anyURI
+is_obsolete: true
+consider: GO:0060441
+consider: GO:0060560
 
 [Term]
 id: GO:0060504
@@ -371507,13 +371886,14 @@
 
 [Term]
 id: GO:0060517
-name: epithelial cell proliferation involved in prostatic bud elongation
+name: obsolete epithelial cell proliferation involved in prostatic bud elongation
 namespace: biological_process
-def: "The multiplication of epithelial cells, contributing to the expansion of the primary prostatic bud." [GOC:dph, PMID:18977204]
-is_a: GO:0060767 ! epithelial cell proliferation involved in prostate gland development
-intersection_of: GO:0050673 ! epithelial cell proliferation
-intersection_of: part_of GO:0060516 ! primary prostatic bud elongation
-relationship: part_of GO:0060516 ! primary prostatic bud elongation
+def: "OBSOLETE. The multiplication of epithelial cells, contributing to the expansion of the primary prostatic bud." [GOC:dph, PMID:18977204]
+comment: The reason for obsoletion is that these terms are pre-composed and should be captured using GO-CAM or annotation extensions.
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32986" xsd:anyURI
+is_obsolete: true
+consider: GO:0050673
+consider: GO:0060516
 
 [Term]
 id: GO:0060518
@@ -372410,14 +372790,15 @@
 
 [Term]
 id: GO:0060598
-name: dichotomous subdivision of terminal units involved in mammary gland duct morphogenesis
+name: obsolete dichotomous subdivision of terminal units involved in mammary gland duct morphogenesis
 namespace: biological_process
-def: "The process in which the terminal end of a mammary duct bifurcates." [GOC:dph, PMID:17120154]
+def: "OBSOLETE. The process in which the terminal end of a mammary duct bifurcates." [GOC:dph, PMID:17120154]
+comment: The reason for obsoletion is that these terms are pre-composed and should be captured using GO-CAM or annotation extensions.
 synonym: "primary mammary duct branching" EXACT [GOC:dph]
-is_a: GO:0060600 ! dichotomous subdivision of an epithelial terminal unit
-intersection_of: GO:0060600 ! dichotomous subdivision of an epithelial terminal unit
-intersection_of: part_of GO:0060751 ! branch elongation involved in mammary gland duct branching
-relationship: part_of GO:0060751 ! branch elongation involved in mammary gland duct branching
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32986" xsd:anyURI
+is_obsolete: true
+consider: GO:0060444
+consider: GO:0060600
 created_by: dph
 creation_date: 2009-05-13T12:16:29Z
 
@@ -372460,8 +372841,9 @@
 name: branch elongation of an epithelium
 namespace: biological_process
 def: "The growth process in which a branch increases in length from its base to its tip." [GOC:dph]
-is_a: GO:0003401 ! axis elongation
+is_a: GO:0060560 ! developmental growth involved in morphogenesis
 relationship: part_of GO:0061138 ! morphogenesis of a branching epithelium
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32986" xsd:anyURI
 created_by: dph
 creation_date: 2009-05-14T02:45:44Z
 
@@ -373061,7 +373443,7 @@
 name: mammary gland cord elongation
 namespace: biological_process
 def: "The process in which the mammary gland sprout grows along its axis." [GOC:dph, PMID:12558599]
-is_a: GO:0060751 ! branch elongation involved in mammary gland duct branching
+is_a: GO:0060602 ! branch elongation of an epithelium
 relationship: part_of GO:0060652 ! mammary gland cord morphogenesis
 created_by: dph
 creation_date: 2009-05-29T09:26:15Z
@@ -373091,13 +373473,14 @@
 
 [Term]
 id: GO:0060657
-name: regulation of mammary gland cord elongation by mammary fat precursor cell-epithelial cell signaling
+name: obsolete regulation of mammary gland cord elongation by mammary fat precursor cell-epithelial cell signaling
 namespace: biological_process
-def: "Any process that modulates the rate, frequency, or extent of mammary gland cord elongation as a result of a signal being created by a mesenchymal cell that is a precursor to the mammary fat and its subsequent reception and interpretation by an mammary cord epithelial cell." [GOC:dph, PMID:12558599]
+def: "OBSOLETE. Any process that modulates the rate, frequency, or extent of mammary gland cord elongation as a result of a signal being created by a mesenchymal cell that is a precursor to the mammary fat and its subsequent reception and interpretation by an mammary cord epithelial cell." [GOC:dph, PMID:12558599]
+comment: The reason for obsoletion is that these terms are pre-composed and should be captured using GO-CAM or annotation extensions.
 synonym: "regulation of mammary gland cord elongation by mammary fat precursor cell-epithelial cell signalling" EXACT [GOC:mah]
-is_a: GO:0007267 ! cell-cell signaling
-is_a: GO:0048638 ! regulation of developmental growth
-relationship: regulates GO:0060654 ! mammary gland cord elongation
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32986" xsd:anyURI
+is_obsolete: true
+consider: GO:0060654
 created_by: dph
 creation_date: 2009-05-29T09:43:08Z
 
@@ -373208,13 +373591,14 @@
 
 [Term]
 id: GO:0060667
-name: branch elongation involved in salivary gland morphogenesis
+name: obsolete branch elongation involved in salivary gland morphogenesis
 namespace: biological_process
-def: "The differential growth of the salivary branches along their axis, resulting in the growth of a branch." [GOC:dph]
-is_a: GO:0060602 ! branch elongation of an epithelium
-intersection_of: GO:0060602 ! branch elongation of an epithelium
-intersection_of: part_of GO:0007435 ! salivary gland morphogenesis
-relationship: part_of GO:0060445 ! branching involved in salivary gland morphogenesis
+def: "OBSOLETE. The differential growth of the salivary branches along their axis, resulting in the growth of a branch." [GOC:dph]
+comment: The reason for obsoletion is that these terms are pre-composed and should be captured using GO-CAM or annotation extensions.
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32986" xsd:anyURI
+is_obsolete: true
+consider: GO:0007435
+consider: GO:0060602
 created_by: dph
 creation_date: 2009-06-01T09:42:13Z
 
@@ -373371,14 +373755,14 @@
 
 [Term]
 id: GO:0060681
-name: branch elongation involved in ureteric bud branching
+name: obsolete branch elongation involved in ureteric bud branching
 namespace: biological_process
-def: "The growth of a branch of the ureteric bud along its axis." [GOC:dph, PMID:16916378]
-is_a: GO:0060602 ! branch elongation of an epithelium
-intersection_of: GO:0060602 ! branch elongation of an epithelium
-intersection_of: part_of GO:0001658 ! branching involved in ureteric bud morphogenesis
-relationship: part_of GO:0001658 ! branching involved in ureteric bud morphogenesis
-relationship: part_of GO:0060677 ! ureteric bud elongation
+def: "OBSOLETE. The growth of a branch of the ureteric bud along its axis." [GOC:dph, PMID:16916378]
+comment: The reason for obsoletion is that these terms are pre-composed and should be captured using GO-CAM or annotation extensions.
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32986" xsd:anyURI
+is_obsolete: true
+consider: GO:0001658
+consider: GO:0060602
 created_by: dph
 creation_date: 2009-06-02T02:52:55Z
 
@@ -373987,35 +374371,31 @@
 
 [Term]
 id: GO:0060734
-name: regulation of endoplasmic reticulum stress-induced eIF2 alpha phosphorylation
+name: obsolete regulation of endoplasmic reticulum stress-induced eIF2 alpha phosphorylation
 namespace: biological_process
-def: "Any process that modulates the rate, frequency, or extent of eIF2 alpha phosphorylation as a cellular response to endoplasmic reticulum stress." [GOC:dph, GOC:tb]
-subset: gocheck_obsoletion_candidate
+def: "OBSOLETE. Any process that modulates the rate, frequency, or extent of eIF2 alpha phosphorylation as a cellular response to endoplasmic reticulum stress." [GOC:dph, GOC:tb]
+comment: The reason for obsoletion is that this term represents a molecular function.
 synonym: "regulation of eIF2 alpha phosphorylation by endoplasmic reticulum stress" EXACT []
 synonym: "regulation of eIF2 alpha phosphorylation by ER stress" EXACT [GOC:dph, GOC:tb]
 synonym: "regulation of ER stress-induced eIF2 alpha phosphorylation" EXACT [GOC:bf]
-is_a: GO:0001932 ! regulation of protein phosphorylation
-is_a: GO:0006446 ! regulation of translational initiation
-is_a: GO:1905897 ! regulation of response to endoplasmic reticulum stress
-relationship: regulates GO:0036492 ! eiF2alpha phosphorylation in response to endoplasmic reticulum stress
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/28278" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32615" xsd:anyURI
+is_obsolete: true
+replaced_by: GO:0036499
 created_by: dph
 creation_date: 2009-06-12T02:15:16Z
 
 [Term]
 id: GO:0060735
-name: regulation of eIF2 alpha phosphorylation by dsRNA
+name: obsolete regulation of eIF2 alpha phosphorylation by dsRNA
 namespace: biological_process
-def: "Any process that modulates the rate, frequency, or extent of eIF2 alpha phosphorylation as a cellular response to double-stranded RNA." [GOC:dph, GOC:tb]
-subset: gocheck_obsoletion_candidate
+def: "OBSOLETE. Any process that modulates the rate, frequency, or extent of eIF2 alpha phosphorylation as a cellular response to double-stranded RNA." [GOC:dph, GOC:tb]
+comment: The reason for obsoletion is that this term represents a molecular function.
 synonym: "regulation of eIF2 alpha phosphorylation by double-stranded RNA" EXACT [GOC:dph]
 synonym: "regulation of eIF2 alpha phosphorylation by PKR" NARROW [GOC:dph, GOC:tb]
-is_a: GO:0001932 ! regulation of protein phosphorylation
-is_a: GO:0006446 ! regulation of translational initiation
-is_a: GO:0080135 ! regulation of cellular response to stress
-relationship: part_of GO:0071359 ! cellular response to dsRNA
-relationship: regulates GO:0010998 ! regulation of translational initiation by eIF2 alpha phosphorylation
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/28278" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32615" xsd:anyURI
+is_obsolete: true
 created_by: dph
 creation_date: 2009-06-12T02:27:14Z
 
@@ -374183,26 +374563,28 @@
 
 [Term]
 id: GO:0060750
-name: epithelial cell proliferation involved in mammary gland duct elongation
+name: obsolete epithelial cell proliferation involved in mammary gland duct elongation
 namespace: biological_process
-def: "The multiplication or reproduction of mammary gland branch epithelial cells, resulting in the elongation of the branch. The mammary gland branch differs from the bud in that it is not the initial curved portion of the outgrowth." [GOC:dph]
-is_a: GO:0033598 ! mammary gland epithelial cell proliferation
-intersection_of: GO:0033598 ! mammary gland epithelial cell proliferation
-intersection_of: part_of GO:0060751 ! branch elongation involved in mammary gland duct branching
-relationship: part_of GO:0060751 ! branch elongation involved in mammary gland duct branching
+def: "OBSOLETE. The multiplication or reproduction of mammary gland branch epithelial cells, resulting in the elongation of the branch. The mammary gland branch differs from the bud in that it is not the initial curved portion of the outgrowth." [GOC:dph]
+comment: The reason for obsoletion is that these terms are pre-composed and should be captured using GO-CAM or annotation extensions.
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32986" xsd:anyURI
+is_obsolete: true
+consider: GO:0033598
+consider: GO:0060603
 created_by: dph
 creation_date: 2009-06-22T10:58:12Z
 
 [Term]
 id: GO:0060751
-name: branch elongation involved in mammary gland duct branching
+name: obsolete branch elongation involved in mammary gland duct branching
 namespace: biological_process
-def: "The developmental growth process in which a branch of a mammary gland duct elongates." [GOC:dph]
+def: "OBSOLETE. The developmental growth process in which a branch of a mammary gland duct elongates." [GOC:dph]
+comment: The reason for obsoletion is that these terms are pre-composed and should be captured using GO-CAM or annotation extensions.
 synonym: "mammary gland duct branch elongation" EXACT [GOC:dph]
-is_a: GO:0060602 ! branch elongation of an epithelium
-intersection_of: GO:0060602 ! branch elongation of an epithelium
-intersection_of: part_of GO:0060603 ! mammary gland duct morphogenesis
-relationship: part_of GO:0060444 ! branching involved in mammary gland duct morphogenesis
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32986" xsd:anyURI
+is_obsolete: true
+consider: GO:0060602
+consider: GO:0060603
 created_by: dph
 creation_date: 2009-06-22T11:02:44Z
 
@@ -376794,7 +377176,7 @@
 synonym: "cardioblast midline convergence" EXACT [GOC:mtg_heart]
 is_a: GO:0003260 ! cardioblast migration
 is_a: GO:0003318 ! cell migration to the midline involved in heart development
-relationship: part_of GO:0060029 ! convergent extension involved in organogenesis
+relationship: part_of GO:0060026 ! convergent extension
 created_by: dph
 creation_date: 2009-10-06T10:59:36Z
 
@@ -378353,7 +378735,7 @@
 comment: This term was obsoleted because it is a pre-composed term that should be captured as a GO-CAM model.
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/31254" xsd:anyURI
 is_obsolete: true
-consider: GO:0060447
+consider: GO:0061048
 created_by: dph
 creation_date: 2010-05-05T11:20:42Z
 
@@ -384558,10 +384940,13 @@
 
 [Term]
 id: GO:0061671
-name: Cbp3p-Cbp6 complex
+name: Cbp3-Cbp6 complex
 namespace: cellular_component
-def: "A protein complex located at the mitochondrial ribosome tunnel exit that is involved in efficient translation and protein complex assembly." [GOC:dph, GOC:rb, PMID:21670217]
+def: "A protein complex associated with the matrix side of the mitochondrial inner membrane that binds newly synthesized cytochrome b and is required for its maturation and assembly into respiratory chain complex III. In Saccharomyces cerevisiae the complex consists of Cbp3 and Cbp6, in humans UQCC1 and UQCC2." [GOC:dph, GOC:rb, PMID:21670217, PMID:24385928]
+synonym: "Cbp3p-Cbp6 complex" EXACT []
+synonym: "UQCC1-UQCC2 complex" EXACT [PMID:24385928]
 is_a: GO:0098798 ! mitochondrial protein-containing complex
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33055" xsd:anyURI
 created_by: dph
 creation_date: 2014-11-18T15:08:30Z
 
@@ -385366,13 +385751,14 @@
 
 [Term]
 id: GO:0061736
-name: engulfment of target by autophagosome
+name: obsolete engulfment of target by autophagosome
 namespace: biological_process
-def: "The membrane invagination process by which an autophagosomal membrane surrounds an object that will be degraded by macroautophagy." [GOC:autophagy, GOC:dph, GOC:pad, GOC:PARL]
-is_a: GO:0010324 ! membrane invagination
-intersection_of: GO:0010324 ! membrane invagination
-intersection_of: part_of GO:0000045 ! autophagosome assembly
-relationship: part_of GO:0000045 ! autophagosome assembly
+def: "OBSOLETE. The membrane invagination process by which an autophagosomal membrane surrounds an object that will be degraded by macroautophagy." [GOC:autophagy, GOC:dph, GOC:pad, GOC:PARL]
+comment: The reason for obsoletion is that this term is a pre-composed "X involved in autophagy" term that adds no specificity over the autophagy process it is part of; the individual steps are better represented by molecular functions in GO-CAM models.
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32783" xsd:anyURI
+is_obsolete: true
+consider: GO:0000045
+consider: GO:0016237
 created_by: dph
 creation_date: 2015-09-14T14:10:24Z
 
@@ -385398,31 +385784,25 @@
 
 [Term]
 id: GO:0061739
-name: protein lipidation involved in autophagosome assembly
+name: obsolete protein lipidation involved in autophagosome assembly
 namespace: biological_process
-def: "The protein lipidation process by which phosphatidylethanolamine is conjugated to a protein of the ATG8 family, leading to membrane insertion of the protein as a step in autophagosome assembly." [GOC:autophagy, GOC:dph, PMID:11096062, PMID:11100732, PMID:15277523]
-subset: gocheck_obsoletion_candidate
-is_a: GO:0006501 ! C-terminal protein lipidation
-intersection_of: GO:0006501 ! C-terminal protein lipidation
-intersection_of: part_of GO:0000045 ! autophagosome assembly
-relationship: has_part GO:0019776 ! Atg8-family ligase activity
-relationship: has_part GO:0019779 ! Atg8 activating enzyme activity
-relationship: part_of GO:0000045 ! autophagosome assembly
+def: "OBSOLETE. The protein lipidation process by which phosphatidylethanolamine is conjugated to a protein of the ATG8 family, leading to membrane insertion of the protein as a step in autophagosome assembly." [GOC:autophagy, GOC:dph, PMID:11096062, PMID:11100732, PMID:15277523]
+comment: The reason for obsoletion is that this term is a pre-composed "X involved in autophagy" term that adds no specificity over the autophagy process it is part of; the individual steps are better represented by molecular functions in GO-CAM models.
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32783" xsd:anyURI
+is_obsolete: true
+replaced_by: GO:0000045
 created_by: dph
 creation_date: 2015-10-14T12:02:01Z
 
 [Term]
 id: GO:0061740
-name: protein targeting to lysosome involved in chaperone-mediated autophagy
+name: obsolete protein targeting to lysosome involved in chaperone-mediated autophagy
 namespace: biological_process
-def: "The targeting of a protein to the lysosome process in which an input protein binds to a chaperone and subsequently to a lysosomal receptor." [GOC:dph, GOC:pad, GOC:PARL, PMID:22748206]
-is_a: GO:0006622 ! protein targeting to lysosome
-is_a: GO:0071211 ! protein targeting to vacuole involved in autophagy
-intersection_of: GO:0006622 ! protein targeting to lysosome
-intersection_of: part_of GO:0061684 ! chaperone-mediated autophagy
-relationship: has_part GO:0005102 ! signaling receptor binding
-relationship: has_part GO:0051087 ! protein-folding chaperone binding
-relationship: part_of GO:0061684 ! chaperone-mediated autophagy
+def: "OBSOLETE. The targeting of a protein to the lysosome process in which an input protein binds to a chaperone and subsequently to a lysosomal receptor." [GOC:dph, GOC:pad, GOC:PARL, PMID:22748206]
+comment: The reason for obsoletion is that this term is a pre-composed "X involved in autophagy" term that adds no specificity over the autophagy process it is part of; the individual steps are better represented by molecular functions in GO-CAM models.
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32783" xsd:anyURI
+is_obsolete: true
+replaced_by: GO:0061684
 created_by: dph
 creation_date: 2015-10-21T08:41:29Z
 
@@ -385862,7 +386242,9 @@
 def: "OBSOLETE. The protein localization to chromatin by which a cohesin ring complex is topologically linked to DNA as part of the mitotic cell cycle." [GOC:dph, GOC:vw]
 comment: The reason for obsoletion is that this term represents a molecular function.
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/23400" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32672" xsd:anyURI
 is_obsolete: true
+consider: GO:0061775
 created_by: dph
 creation_date: 2016-08-23T13:00:34Z
 
@@ -385873,7 +386255,9 @@
 def: "OBSOLETE. Negative regulation of sister chromatid cohesion by the topological unlinking of a cohesin ring to DNA as part of the mitotic cell cycle." [GOC:dph, GOC:mah, GOC:vw]
 comment: The reason for obsoletion is that this term represents a molecular function.
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/23400" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32672" xsd:anyURI
 is_obsolete: true
+consider: GO:0140670
 created_by: dph
 creation_date: 2016-08-24T09:43:07Z
 
@@ -388163,7 +388547,9 @@
 def: "OBSOLETE. The protein localization to chromatin by which a cohesin ring complex is topologically linked to dsDNA (leading strand) as part of the mitotic cell cycle." [GOC:vw, PMID:29358048]
 comment: The reason for obsoletion is that this term represents a molecular function.
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/23400" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32672" xsd:anyURI
 is_obsolete: true
+consider: GO:0061775
 created_by: dph
 creation_date: 2018-04-06T13:04:41Z
 
@@ -388175,7 +388561,9 @@
 comment: The reason for obsoletion is that this term represents a molecular function.
 synonym: "second-DNA capture" EXACT [GOC:vw]
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/23400" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32672" xsd:anyURI
 is_obsolete: true
+consider: GO:0061775
 created_by: dph
 creation_date: 2018-04-06T13:06:36Z
 
@@ -391384,7 +391772,9 @@
 def: "OBSOLETE. The modification of a histone by the removal of a methyl group from a lysine residue." [GOC:mah]
 comment: This term was obsoleted because it represents a molecular function.
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/24294" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32672" xsd:anyURI
 is_obsolete: true
+consider: GO:0032452
 
 [Term]
 id: GO:0070077
@@ -391403,7 +391793,9 @@
 def: "OBSOLETE. The modification of histone H3 by the removal of a methyl group from arginine at position 2 of the histone." [GOC:BHF, GOC:vk]
 comment: This term was obsoleted because it represents a molecular function.
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/24294" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32672" xsd:anyURI
 is_obsolete: true
+consider: GO:0033746
 
 [Term]
 id: GO:0070079
@@ -391412,7 +391804,9 @@
 def: "OBSOLETE. The modification of histone H4 by the removal of a methyl group from arginine at position 3 of the histone." [GOC:BHF, GOC:vk]
 comment: This term was obsoleted because it represents a molecular function.
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/24294" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32672" xsd:anyURI
 is_obsolete: true
+consider: GO:0033749
 
 [Term]
 id: GO:0070080
@@ -392731,38 +393125,48 @@
 
 [Term]
 id: GO:0070206
-name: protein trimerization
+name: obsolete protein trimerization
 namespace: biological_process
-def: "The formation of a protein trimer, a macromolecular structure consisting of three noncovalently associated identical or nonidentical subunits." [GOC:hjd]
+def: "OBSOLETE. The formation of a protein trimer, a macromolecular structure consisting of three noncovalently associated identical or nonidentical subunits." [GOC:hjd]
+comment: The reason for obsoletion is that capturing the stoichiometry of protein interactions is not within the scope of GO.
 synonym: "protein trimer assembly" EXACT [GOC:hjd]
 synonym: "protein trimer biosynthesis" EXACT [GOC:hjd]
 synonym: "protein trimer biosynthetic process" EXACT [GOC:hjd]
 synonym: "protein trimer formation" EXACT [GOC:hjd]
-is_a: GO:0051259 ! protein complex oligomerization
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33004" xsd:anyURI
+is_obsolete: true
+consider: GO:0032991
+consider: GO:0065003
 
 [Term]
 id: GO:0070207
-name: protein homotrimerization
+name: obsolete protein homotrimerization
 namespace: biological_process
-def: "The formation of a protein homotrimer, a macromolecular structure consisting of three noncovalently associated identical subunits." [GOC:hjd]
+def: "OBSOLETE. The formation of a protein homotrimer, a macromolecular structure consisting of three noncovalently associated identical subunits." [GOC:hjd]
+comment: The reason for obsoletion is that capturing the stoichiometry of protein interactions is not within the scope of GO.
 synonym: "protein homotrimer assembly" EXACT [GOC:hjd]
 synonym: "protein homotrimer biosynthesis" EXACT [GOC:hjd]
 synonym: "protein homotrimer biosynthetic process" EXACT [GOC:hjd]
 synonym: "protein homotrimer formation" EXACT [GOC:hjd]
-is_a: GO:0051260 ! protein homooligomerization
-is_a: GO:0070206 ! protein trimerization
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33004" xsd:anyURI
+is_obsolete: true
+consider: GO:0032991
+consider: GO:0065003
 
 [Term]
 id: GO:0070208
-name: protein heterotrimerization
+name: obsolete protein heterotrimerization
 namespace: biological_process
-def: "The formation of a protein heterotrimer, a macromolecular structure consisting of three noncovalently associated subunits, of which not all are identical." [GOC:hjd]
+def: "OBSOLETE. The formation of a protein heterotrimer, a macromolecular structure consisting of three noncovalently associated subunits, of which not all are identical." [GOC:hjd]
+comment: The reason for obsoletion is that capturing the stoichiometry of protein interactions is not within the scope of GO.
 synonym: "protein heterotrimer assembly" EXACT [GOC:hjd]
 synonym: "protein heterotrimer biosynthesis" EXACT [GOC:hjd]
 synonym: "protein heterotrimer biosynthetic process" EXACT [GOC:hjd]
 synonym: "protein heterotrimer formation" EXACT [GOC:hjd]
-is_a: GO:0051291 ! protein heterooligomerization
-is_a: GO:0070206 ! protein trimerization
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33004" xsd:anyURI
+is_obsolete: true
+consider: GO:0032991
+consider: GO:0065003
 
 [Term]
 id: GO:0070209
@@ -396462,7 +396866,9 @@
 comment: This term was obsoleted because it represents a molecular function.
 synonym: "H3K36 demethylation" RELATED []
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/24294" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32672" xsd:anyURI
 is_obsolete: true
+consider: GO:0051864
 
 [Term]
 id: GO:0070545
@@ -398769,7 +399175,9 @@
 synonym: "histone H3K27me" EXACT [GOC:mah]
 synonym: "histone lysine H3 K27 methylation" EXACT [GOC:mah]
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/24294" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32672" xsd:anyURI
 is_obsolete: true
+consider: GO:0046976
 created_by: mah
 creation_date: 2009-06-19T11:44:37Z
 
@@ -401135,7 +401543,9 @@
 def: "OBSOLETE. The modification of histone H3 by the removal of one or more acetyl groups." [GOC:BHF, GOC:rl]
 comment: This term was obsoleted because it represents a molecular function.
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/24294" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32672" xsd:anyURI
 is_obsolete: true
+consider: GO:0141050
 created_by: mah
 creation_date: 2009-09-16T04:50:55Z
 
@@ -401146,7 +401556,9 @@
 def: "OBSOLETE. The modification of histone H4 by the removal of one or more acetyl groups." [GOC:BHF, GOC:rl]
 comment: This term was obsoleted because it represents a molecular function.
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/24294" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32672" xsd:anyURI
 is_obsolete: true
+consider: GO:0141051
 created_by: mah
 creation_date: 2009-09-16T04:53:06Z
 
@@ -403746,8 +404158,9 @@
 synonym: "pre-IC complex assembly" EXACT []
 is_a: GO:0022402 ! cell cycle process
 is_a: GO:0065004 ! protein-DNA complex assembly
-relationship: part_of GO:0033260 ! nuclear DNA replication
+relationship: part_of GO:1902315 ! nuclear cell cycle DNA replication initiation
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/10596" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32646" xsd:anyURI
 created_by: mah
 creation_date: 2009-11-19T11:13:41Z
 
@@ -404277,14 +404690,14 @@
 
 [Term]
 id: GO:0071211
-name: protein targeting to vacuole involved in autophagy
+name: obsolete protein targeting to vacuole involved in autophagy
 namespace: biological_process
-def: "The process of directing proteins towards the vacuole using signals contained within the protein, occurring as part of autophagy, the process in which cells digest parts of their own cytoplasm." [GOC:mah]
+def: "OBSOLETE. The process of directing proteins towards the vacuole using signals contained within the protein, occurring as part of autophagy, the process in which cells digest parts of their own cytoplasm." [GOC:mah]
+comment: The reason for obsoletion is that this term is a pre-composed "X involved in autophagy" term that adds no specificity over the autophagy process it is part of; the individual steps are better represented by molecular functions in GO-CAM models.
 synonym: "protein targeting to autophagosome" RELATED [GOC:pad]
-is_a: GO:0006623 ! protein targeting to vacuole
-intersection_of: GO:0006623 ! protein targeting to vacuole
-intersection_of: part_of GO:0006914 ! autophagy
-relationship: part_of GO:0006914 ! autophagy
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32783" xsd:anyURI
+is_obsolete: true
+consider: GO:0006914
 created_by: mah
 creation_date: 2009-11-25T02:25:27Z
 
@@ -408420,7 +408833,9 @@
 comment: This term was obsoleted because it represents a molecular function.
 synonym: "H3K27 demethylation" RELATED [GOC:mah]
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/24294" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32672" xsd:anyURI
 is_obsolete: true
+consider: GO:0071558
 created_by: mah
 creation_date: 2010-01-15T10:59:50Z
 
@@ -408590,7 +409005,9 @@
 def: "OBSOLETE. The modification of histone H3 by the removal of an acetyl group from lysine at position 56 of the histone." [GOC:mah]
 comment: This term was obsoleted because it represents a molecular function.
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/24294" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32672" xsd:anyURI
 is_obsolete: true
+consider: GO:0140765
 created_by: mah
 creation_date: 2010-01-20T04:50:03Z
 
@@ -408796,10 +409213,11 @@
 id: GO:0071588
 name: hydrogen peroxide mediated signaling pathway
 namespace: biological_process
-def: "The series of molecular signals mediated by the detection of hydrogen peroxide (H2O2)." [GOC:mah, PMID:17043891]
+def: "A signal transduction process in which hydrogen peroxide (H2O2) acts as the signal. A dedicated sensor detects it, either a receptor or a protein whose thiols are oxidized by H2O2, and relays the signal to downstream effectors." [GOC:mah, PMID:12437921, PMID:17043891, PMID:32076270]
 synonym: "H2O2 mediated signaling pathway" EXACT [GOC:mah]
 synonym: "hydrogen peroxide mediated signalling pathway" EXACT [GOC:mah]
 is_a: GO:0007165 ! signal transduction
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/28060" xsd:anyURI
 created_by: mah
 creation_date: 2010-01-29T11:18:58Z
 
@@ -411300,7 +411718,7 @@
 id: GO:0071793
 name: bacillithiol biosynthetic process
 namespace: biological_process
-def: "The chemical reactions and pathways resulting in the formation of bacillithiol, the alpha-anomeric glycoside of L-cysteinyl-D-glucosamine with L-malic acid. Bacillithiol, produced widely in the Firmicutes and sporadically in other bacterial lineages, is a low-molecular-weight thiol analogous to mycothiol in the Actinomycetes and glutathione in many species." [GOC:dh, PMID:20308541]
+def: "The chemical reactions and pathways resulting in the formation of bacillithiol, the alpha-anomeric glycoside of L-cysteinyl-D-glucosamine with (S)-malic acid. Bacillithiol, produced widely in the Firmicutes and sporadically in other bacterial lineages, is a low-molecular-weight thiol analogous to mycothiol in the Actinomycetes and glutathione in many species." [GOC:dh, PMID:20308541]
 synonym: "bacillithiol anabolism" EXACT [GOC:mah]
 synonym: "bacillithiol biosynthesis" EXACT [GOC:mah]
 synonym: "bacillithiol formation" EXACT [GOC:mah]
@@ -411308,6 +411726,7 @@
 is_a: GO:0016138 ! glycoside biosynthetic process
 is_a: GO:0044272 ! sulfur compound biosynthetic process
 is_a: GO:0046394 ! carboxylic acid biosynthetic process
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33059" xsd:anyURI
 created_by: mah
 creation_date: 2010-09-02T11:16:04Z
 
@@ -412378,7 +412797,9 @@
 synonym: "fission yeast H2B K119 ubiquitination" NARROW [GOC:vw]
 synonym: "mammalian H2B K120 ubiquitination" NARROW [GOC:vw]
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/24294" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32672" xsd:anyURI
 is_obsolete: true
+consider: GO:0140850
 created_by: mah
 creation_date: 2010-09-14T03:43:46Z
 
@@ -412689,7 +413110,9 @@
 synonym: "cohesin localisation to chromatin" EXACT [GOC:mah]
 synonym: "cohesin localization to chromatin" EXACT [GOC:vw]
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/23400" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32672" xsd:anyURI
 is_obsolete: true
+consider: GO:0061775
 created_by: mah
 creation_date: 2010-09-28T11:07:26Z
 
@@ -414037,13 +414460,14 @@
 
 [Term]
 id: GO:0072045
-name: convergent extension involved in nephron morphogenesis
+name: obsolete convergent extension involved in nephron morphogenesis
 namespace: biological_process
-def: "The morphogenetic process in which the renal epithelium narrows along one axis and lengthens in a perpendicular axis that contributes to the shaping of a nephron." [GOC:mtg_kidney_jan10]
-is_a: GO:0060029 ! convergent extension involved in organogenesis
-intersection_of: GO:0060026 ! convergent extension
-intersection_of: part_of GO:0072028 ! nephron morphogenesis
-relationship: part_of GO:0072028 ! nephron morphogenesis
+def: "OBSOLETE. The morphogenetic process in which the renal epithelium narrows along one axis and lengthens in a perpendicular axis that contributes to the shaping of a nephron." [GOC:mtg_kidney_jan10]
+comment: The reason for obsoletion is that these terms are pre-composed and should be captured using GO-CAM or annotation extensions.
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32986" xsd:anyURI
+is_obsolete: true
+consider: GO:0060026
+consider: GO:0072028
 created_by: mah
 creation_date: 2010-01-25T03:22:47Z
 
@@ -414561,13 +414985,13 @@
 
 [Term]
 id: GO:0072095
-name: regulation of branch elongation involved in ureteric bud branching
+name: obsolete regulation of branch elongation involved in ureteric bud branching
 namespace: biological_process
-def: "Any process that modulates the frequency, rate or extent of branch elongation involved in ureteric bud branching, the growth of a branch of the ureteric bud along its axis." [GOC:mtg_kidney_jan10]
-is_a: GO:0048638 ! regulation of developmental growth
-intersection_of: GO:0065007 ! biological regulation
-intersection_of: regulates GO:0060681 ! branch elongation involved in ureteric bud branching
-relationship: regulates GO:0060681 ! branch elongation involved in ureteric bud branching
+def: "OBSOLETE. Any process that modulates the frequency, rate or extent of branch elongation involved in ureteric bud branching, the growth of a branch of the ureteric bud along its axis." [GOC:mtg_kidney_jan10]
+comment: The reason for obsoletion is that these terms are pre-composed and should be captured using GO-CAM or annotation extensions.
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32986" xsd:anyURI
+is_obsolete: true
+consider: GO:0090189
 created_by: mah
 creation_date: 2010-02-10T01:41:18Z
 
@@ -414579,7 +415003,7 @@
 comment: This term was obsoleted because it is a pre-composed term that should be captured as a GO-CAM model.
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/31254" xsd:anyURI
 is_obsolete: true
-consider: GO:0060681
+consider: GO:0090191
 created_by: mah
 creation_date: 2010-02-10T01:52:09Z
 
@@ -417273,41 +417697,52 @@
 
 [Term]
 id: GO:0072338
-name: lactam metabolic process
+name: obsolete lactam metabolic process
 namespace: biological_process
-def: "The chemical reactions and pathways involving lactams, any cyclic amides of amino carboxylic acids, having a 1-azacycloalkan-2-one structure, or analogues having unsaturation or heteroatoms replacing one or more carbon atoms of the ring." [GOC:mah]
+def: "OBSOLETE. The chemical reactions and pathways involving lactams, any cyclic amides of amino carboxylic acids, having a 1-azacycloalkan-2-one structure, or analogues having unsaturation or heteroatoms replacing one or more carbon atoms of the ring." [GOC:mah]
+comment: The reason for obsoletion is that this term is an unnecessary grouping term. It groups processes by a chemical substructure (a cyclic amide) shared by unrelated compounds, such as creatinine, caprolactam, beta-lactam antibiotics and some fungal secondary metabolites.
 synonym: "cellular lactam metabolic process" EXACT []
 synonym: "cellular lactam metabolism" EXACT [GOC:mah]
-is_a: GO:0044281 ! small molecule metabolic process
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32990" xsd:anyURI
+is_obsolete: true
+consider: GO:0030654
+consider: GO:0030655
+consider: GO:0046449
 created_by: mah
 creation_date: 2010-11-04T04:31:21Z
 
 [Term]
 id: GO:0072339
-name: lactam biosynthetic process
+name: obsolete lactam biosynthetic process
 namespace: biological_process
-def: "The chemical reactions and pathways resulting in the formation of lactams, any cyclic amides of amino carboxylic acids, having a 1-azacycloalkan-2-one structure, or analogues having unsaturation or heteroatoms replacing one or more carbon atoms of the ring." [GOC:mah]
+def: "OBSOLETE. The chemical reactions and pathways resulting in the formation of lactams, any cyclic amides of amino carboxylic acids, having a 1-azacycloalkan-2-one structure, or analogues having unsaturation or heteroatoms replacing one or more carbon atoms of the ring." [GOC:mah]
+comment: The reason for obsoletion is that this term is an unnecessary grouping term. It groups processes by a chemical substructure (a cyclic amide) shared by unrelated compounds, such as creatinine, caprolactam, beta-lactam antibiotics and some fungal secondary metabolites.
 synonym: "cellular lactam anabolism" EXACT [GOC:mah]
 synonym: "cellular lactam biosynthesis" EXACT [GOC:mah]
 synonym: "cellular lactam biosynthetic process" EXACT []
 synonym: "cellular lactam formation" EXACT [GOC:mah]
 synonym: "cellular lactam synthesis" EXACT [GOC:mah]
-is_a: GO:0009058 ! biosynthetic process
-is_a: GO:0072338 ! lactam metabolic process
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32990" xsd:anyURI
+is_obsolete: true
+consider: GO:0030654
 created_by: mah
 creation_date: 2010-11-04T04:33:01Z
 
 [Term]
 id: GO:0072340
-name: lactam catabolic process
+name: obsolete lactam catabolic process
 namespace: biological_process
-def: "The chemical reactions and pathways resulting in the breakdown of lactams, any cyclic amides of amino carboxylic acids, having a 1-azacycloalkan-2-one structure, or analogues having unsaturation or heteroatoms replacing one or more carbon atoms of the ring." [GOC:mah]
+def: "OBSOLETE. The chemical reactions and pathways resulting in the breakdown of lactams, any cyclic amides of amino carboxylic acids, having a 1-azacycloalkan-2-one structure, or analogues having unsaturation or heteroatoms replacing one or more carbon atoms of the ring." [GOC:mah]
+comment: The reason for obsoletion is that this term is an unnecessary grouping term. It groups processes by a chemical substructure (a cyclic amide) shared by unrelated compounds, such as creatinine, caprolactam, beta-lactam antibiotics and some fungal secondary metabolites.
 synonym: "cellular lactam breakdown" EXACT [GOC:mah]
 synonym: "cellular lactam catabolic process" EXACT []
 synonym: "cellular lactam catabolism" EXACT [GOC:mah]
 synonym: "cellular lactam degradation" EXACT [GOC:mah]
-is_a: GO:0009056 ! catabolic process
-is_a: GO:0072338 ! lactam metabolic process
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32990" xsd:anyURI
+is_obsolete: true
+consider: GO:0006602
+consider: GO:0019384
+consider: GO:0030655
 created_by: mah
 creation_date: 2010-11-04T04:33:22Z
 
@@ -421684,9 +422119,10 @@
 def: "The process in which melanin is produced in the appressorium of the symbiont. Melanization of the appressorium increases turgor pressure in the appressorium." [GOC:pamgo_curators, PMID:28165657, Wikipedia:Appressorium]
 synonym: "maintenance of turgor in appressorium by melanization" RELATED []
 synonym: "melanization of appressorium to maintain turgor pressure" EXACT []
-is_a: GO:0043476 ! pigment accumulation
+is_a: GO:0043473 ! pigmentation
 relationship: has_part GO:0042438 ! melanin biosynthetic process
 relationship: part_of GO:0075035 ! appressorium maturation
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/20843" xsd:anyURI
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/21505" xsd:anyURI
 
 [Term]
@@ -427045,7 +427481,9 @@
 def: "OBSOLETE. The modification of histone H3 by addition of three methyl groups to lysine at position 4 of the histone." [GOC:BHF, GOC:se, GOC:tb]
 comment: This term was obsoleted because it represents a molecular function.
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/24294" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32672" xsd:anyURI
 is_obsolete: true
+consider: GO:0140999
 created_by: dhl
 creation_date: 2011-08-10T04:18:36Z
 
@@ -427553,7 +427991,7 @@
 id: GO:0085034
 name: symbiont-mediated suppression of host NF-kappaB cascade
 namespace: biological_process
-def: "A process in which a symbiont interferes with, inhibits or disrupts an NF-kappaB-mediated signaling cascade in its host organism. The host is defined as the larger of the organisms involved in a symbiotic interaction." [PMID:18250452, PMID:22442494, PMID:24648522, PMID:33567255]
+def: "A process in which a symbiont interferes with, inhibits or disrupts an NF-kappaB-mediated signaling cascade in its host organism. The host is defined as the larger of the organisms involved in a symbiotic interaction." [PMID:18250452, PMID:22442494, PMID:33567255]
 synonym: "disruption of host canonical NF-kappaB cascade" RELATED []
 synonym: "disruption of host I-kappaB kinase/NF-kappaB cascade" EXACT []
 synonym: "negative regulation by symbiont of host I-kappaB kinase/NF-kappaB cascade" EXACT []
@@ -427565,6 +428003,7 @@
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/25571" xsd:anyURI
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/25581" xsd:anyURI
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/26686" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33136" xsd:anyURI
 created_by: jl
 creation_date: 2010-07-27T03:32:44Z
 
@@ -430430,8 +430869,8 @@
 namespace: biological_process
 def: "The directed movement of cholesterol, cholest-5-en-3-beta-ol, or cholesterol-containing compounds, by membrane-bounded vesicles." [GOC:ascb_2009, GOC:dph, GOC:tb]
 is_a: GO:0016192 ! vesicle-mediated transport
-is_a: GO:0016482 ! cytosolic transport
 is_a: GO:0032367 ! intracellular cholesterol transport
+relationship: occurs_in GO:0005829 ! cytosol
 created_by: tb
 creation_date: 2009-12-07T12:14:37Z
 
@@ -430909,7 +431348,7 @@
 def: "The directed movement of substances from the Golgi to lysosomes." [GOC:ascb_2009, GOC:dph, GOC:tb]
 is_a: GO:0006896 ! Golgi to vacuole transport
 is_a: GO:0007041 ! lysosomal transport
-is_a: GO:0016482 ! cytosolic transport
+relationship: occurs_in GO:0005829 ! cytosol
 created_by: tb
 creation_date: 2009-12-08T08:35:13Z
 
@@ -431933,55 +432372,57 @@
 
 [Term]
 id: GO:0090245
-name: axis elongation involved in somitogenesis
+name: obsolete axis elongation involved in somitogenesis
 namespace: biological_process
-def: "The developmental growth that results in the elongation of the rostral-caudal axis that contributes to somitogenesis." [GOC:ascb_2009, GOC:dph, GOC:tb]
-is_a: GO:0003401 ! axis elongation
-intersection_of: GO:0003401 ! axis elongation
-intersection_of: part_of GO:0001756 ! somitogenesis
-relationship: part_of GO:0001756 ! somitogenesis
+def: "OBSOLETE. The developmental growth that results in the elongation of the rostral-caudal axis that contributes to somitogenesis." [GOC:ascb_2009, GOC:dph, GOC:tb]
+comment: The reason for obsoletion is that these terms are pre-composed and should be captured using GO-CAM or annotation extensions.
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32986" xsd:anyURI
+is_obsolete: true
+consider: GO:0001756
+consider: GO:0003401
 created_by: tb
 creation_date: 2010-01-22T10:54:29Z
 
 [Term]
 id: GO:0090246
-name: convergent extension involved in somitogenesis
+name: obsolete convergent extension involved in somitogenesis
 namespace: biological_process
-def: "The morphogenetic process in which a presomitic mesoderm narrows along the left-right axis and lengthens in the rostral-caudal axis contributing to somitogenesis." [GOC:ascb_2009, GOC:dph, GOC:tb]
-is_a: GO:0060027 ! convergent extension involved in gastrulation
-is_a: GO:0060028 ! convergent extension involved in axis elongation
-intersection_of: GO:0060026 ! convergent extension
-intersection_of: part_of GO:0001756 ! somitogenesis
-relationship: part_of GO:0090245 ! axis elongation involved in somitogenesis
+def: "OBSOLETE. The morphogenetic process in which a presomitic mesoderm narrows along the left-right axis and lengthens in the rostral-caudal axis contributing to somitogenesis." [GOC:ascb_2009, GOC:dph, GOC:tb]
+comment: The reason for obsoletion is that these terms are pre-composed and should be captured using GO-CAM or annotation extensions.
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32986" xsd:anyURI
+is_obsolete: true
+consider: GO:0001756
+consider: GO:0060026
 created_by: tb
 creation_date: 2010-01-22T10:59:06Z
 
 [Term]
 id: GO:0090248
-name: cell migration involved in somitogenic axis elongation
+name: obsolete cell migration involved in somitogenic axis elongation
 namespace: biological_process
 alt_id: GO:0090247
-def: "Any process involved in the controlled self-propelled movement of a cell that contributes to somitogenic axis elongation." [GOC:ascb_2009, GOC:dph, GOC:tb]
+def: "OBSOLETE. Any process involved in the controlled self-propelled movement of a cell that contributes to somitogenic axis elongation." [GOC:ascb_2009, GOC:dph, GOC:tb]
+comment: The reason for obsoletion is that these terms are pre-composed and should be captured using GO-CAM or annotation extensions.
 synonym: "cell motility involved in somitogenic axis elongation" BROAD []
-is_a: GO:0016477 ! cell migration
-intersection_of: GO:0016477 ! cell migration
-intersection_of: part_of GO:0090245 ! axis elongation involved in somitogenesis
-relationship: part_of GO:0090245 ! axis elongation involved in somitogenesis
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/15967" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32986" xsd:anyURI
+is_obsolete: true
+consider: GO:0003401
+consider: GO:0016477
 created_by: tb
 creation_date: 2010-01-22T11:13:59Z
 
 [Term]
 id: GO:0090249
-name: regulation of cell migration involved in somitogenic axis elongation
+name: obsolete regulation of cell migration involved in somitogenic axis elongation
 namespace: biological_process
-def: "Any process that modulates the frequency, rate, or extent of the controlled self-propelled movement of a cell that contributes to somitogenic axis elongation." [GOC:ascb_2009, GOC:dph, GOC:tb]
+def: "OBSOLETE. Any process that modulates the frequency, rate, or extent of the controlled self-propelled movement of a cell that contributes to somitogenic axis elongation." [GOC:ascb_2009, GOC:dph, GOC:tb]
+comment: The reason for obsoletion is that these terms are pre-composed and should be captured using GO-CAM or annotation extensions.
 synonym: "regulation of cell motility involved in somitogenic axis elongation" BROAD []
-is_a: GO:0030334 ! regulation of cell migration
-intersection_of: GO:0065007 ! biological regulation
-intersection_of: regulates GO:0090248 ! cell migration involved in somitogenic axis elongation
-relationship: regulates GO:0090248 ! cell migration involved in somitogenic axis elongation
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/15967" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32986" xsd:anyURI
+is_obsolete: true
+consider: GO:0030334
 created_by: tb
 creation_date: 2010-01-22T11:20:05Z
 
@@ -436110,7 +436551,9 @@
 comment: This term was obsoleted because it represents a molecular function.
 synonym: "PCNA unloading" RELATED [GOC:rb, PMID:23499004]
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/23461" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32672" xsd:anyURI
 is_obsolete: true
+consider: GO:0061860
 created_by: tb
 creation_date: 2014-10-29T12:57:05Z
 
@@ -436897,11 +437340,18 @@
 
 [Term]
 id: GO:0090694
-name: Scc2-Scc4 cohesin loading complex
+name: cohesin loading complex
 namespace: cellular_component
-def: "A eukaryotically conserved heterodimeric protein complex (comprising adherin and the chromatid cohesion factor MAU2/Scc4/Ssl3) required for the loading of a cohesin, complex onto DNA." [GOC:vw, PMID:24291789]
+def: "A heterodimeric protein complex that loads the cohesin complex onto chromatin. It consists of a HEAT-repeat subunit (Scc2 in S. cerevisiae, Mis4 in S. pombe, NIPBL in human) that stimulates cohesin's ATPase activity and drives loading, and a TPR-repeat subunit (Scc4, Ssl3, MAU2) that binds the N-terminus of the HEAT-repeat subunit and targets the complex to loading sites such as centromeres. Conserved in fungi, animals and plants." [GOC:vw, PMID:10882066, PMID:16682347, PMID:16682348, PMID:24291789, PMID:26038942, PMID:26212329, PMID:28137757]
+comment: The HEAT-repeat subunit (Scc2/NIPBL) can load or activate cohesin without the TPR-repeat subunit (Scc4/MAU2) in some settings; such activities should be captured with molecular function and biological process annotations rather than with this cellular component term.
 synonym: "Mis4-Ssl3 cohesin loading complex" EXACT [GOC:vw]
+synonym: "NIPBL-MAU2 complex" EXACT [PMID:16682347]
+synonym: "Nipped-B-Mau2 complex" EXACT [PMID:16802858]
+synonym: "Scc2-Scc4 cohesin loading complex" EXACT [PMID:10882066]
+synonym: "SCC2-SCC4 complex" EXACT [PMID:28137757]
+synonym: "SCC2/SCC4 loading complex" EXACT []
 is_a: GO:0032116 ! SMC loading complex
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32678" xsd:anyURI
 created_by: tb
 creation_date: 2016-08-24T17:09:11Z
 
@@ -437866,7 +438316,9 @@
 def: "OBSOLETE. The modification of histone H3 by the addition of an acetyl group to a lysine residue at position 56 of the histone." [GOC:bf, GOC:pr]
 comment: This term was obsoleted because it represents a molecular function.
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/24294" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32672" xsd:anyURI
 is_obsolete: true
+consider: GO:0032931
 created_by: pr
 creation_date: 2011-04-19T05:18:29Z
 
@@ -439595,7 +440047,9 @@
 def: "OBSOLETE. The modification of histone H3 by addition of three methyl groups to lysine at position 36 of the histone." [GOC:se, PMID:17948059]
 comment: This term was obsoleted because it represents a molecular function.
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/24294" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32672" xsd:anyURI
 is_obsolete: true
+consider: GO:0140955
 created_by: pr
 creation_date: 2011-12-05T01:19:45Z
 
@@ -440721,7 +441175,7 @@
 synonym: "activation of effector caspase activity" NARROW []
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/22455" xsd:anyURI
 is_obsolete: true
-consider: GO:0016505
+consider: GO:0140608
 created_by: pr
 creation_date: 2012-05-02T03:23:01Z
 
@@ -444871,7 +445325,9 @@
 def: "OBSOLETE. The modification of histone H3 by addition of two methyl groups to lysine at position 36 of the histone." [GOC:lb, PMID:21187428]
 comment: This term was obsoleted because it represents a molecular function.
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/24294" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32672" xsd:anyURI
 is_obsolete: true
+consider: GO:0140954
 created_by: pr
 creation_date: 2014-11-04T10:38:05Z
 
@@ -445021,7 +445477,9 @@
 def: "OBSOLETE. The modification of histone H3 by addition of one methyl group to lysine at position 4 of the histone." [GOC:jh2, PMID:26320581]
 comment: This term was obsoleted because it represents a molecular function.
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/24294" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32672" xsd:anyURI
 is_obsolete: true
+consider: GO:0140945
 created_by: pr
 creation_date: 2015-11-05T11:23:15Z
 
@@ -445030,7 +445488,7 @@
 name: ocelloid
 namespace: cellular_component
 def: "Eye-like subcellular structure found in dinoflagellates (a large group of single-celled eukaryotes). Consists of subcellular analogues to a cornea, lens, iris, and retina. Ocelloids are built from pre-existing organelles, including a cornea-like layer made of mitochondria and a retinal body made of anastomosing plastids." [GOC:ar, PMID:26131935]
-is_a: GO:0043231 ! intracellular membrane-bounded organelle
+is_a: GO:0043229 ! intracellular organelle
 relationship: has_part GO:0005739 ! mitochondrion
 relationship: has_part GO:0009536 ! plastid
 created_by: pr
@@ -446462,7 +446920,9 @@
 def: "OBSOLETE. The modification of histone H3 by addition of three methyl groups to lysine at position 27 of the histone." [PMID:19270745]
 comment: This term was obsoleted because it represents a molecular function.
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/24294" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32672" xsd:anyURI
 is_obsolete: true
+consider: GO:0140951
 created_by: dos
 creation_date: 2013-10-18T14:11:17Z
 
@@ -448854,7 +449314,7 @@
 id: GO:0098772
 name: molecular function regulator activity
 namespace: molecular_function
-def: "A molecular function regulator regulates the activity of its target via non-covalent binding that does not result in covalent modification to the target. Examples of molecular function regulators include regulatory subunits of multimeric enzymes and channels. Mechanisms of regulation include allosteric changes in the target and competitive inhibition." [GOC:dos, GOC:pt]
+def: "A molecular function regulator regulates the activity of its target via direct binding, without itself catalyzing a covalent modification of the target. Examples of molecular function regulators include regulatory subunits of multimeric enzymes and channels. Mechanisms of regulation include allosteric changes in the target and competitive inhibition." [GOC:dos, GOC:pt]
 comment: This term should only be used in cases when the regulator directly interacts with its target and does not itself catalyze a covalent modification of it, such as phosphorylation or proteolytic cleavage.
 subset: gocheck_do_not_annotate
 subset: goslim_euk_cellular_processes_ribbon
@@ -448869,6 +449329,7 @@
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/20854" xsd:anyURI
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/20862" xsd:anyURI
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/25165" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32973" xsd:anyURI
 
 [Term]
 id: GO:0098773
@@ -455785,21 +456246,23 @@
 
 [Term]
 id: GO:0102029
-name: D-lactate dehydrogenase (quinone) activity
+name: (R)-lactate dehydrogenase (quinone) activity
 namespace: molecular_function
 def: "Catalysis of the reaction: (R)-lactate + an ubiquinone = pyruvate + an ubiquinol." [PMID:10944213, PMID:4575624, RHEA:51468]
+synonym: "D-lactate dehydrogenase (quinone) activity" EXACT []
 synonym: "D-lactate dehydrogenase activity" BROAD []
 xref: EC:1.1.5.12
 xref: MetaCyc:DLACTDEHYDROGFAD-RXN
 xref: RHEA:29079
 xref: RHEA:51468
-is_a: GO:0047809 ! D-lactate dehydrogenase activity
+is_a: GO:0047809 ! (R)-lactate dehydrogenase activity
 is_a: GO:1990464 ! (2R)-hydroxyacid dehydrogenase (quinone) activity
 property_value: skos:exactMatch EC:1.1.5.12
 property_value: skos:exactMatch RHEA:51468
 property_value: skos:narrowMatch RHEA:29079
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/30138" xsd:anyURI
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/30193" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33059" xsd:anyURI
 
 [Term]
 id: GO:0102030
@@ -456058,14 +456521,15 @@
 id: GO:0102054
 name: maleylpyruvate hydrolase activity
 namespace: molecular_function
-def: "Catalysis of the reaction: 3-maleylpyruvate(2-) + H2O = H+ + maleate(2-) + pyruvate." [GOC:pz, PMID:7400101, RHEA:47956]
+def: "Catalysis of the reaction: 3-maleylpyruvate + H2O = maleate + pyruvate + H+." [PMID:7400101, RHEA:47956]
 xref: EC:3.7.1.23
 xref: MetaCyc:RXN-10447
 xref: RHEA:47956
-is_a: GO:0016823 ! hydrolase activity, acting on carbon-carbon bonds, in ketonic substances
+is_a: GO:0047621 ! acylpyruvate hydrolase activity
 property_value: skos:exactMatch EC:3.7.1.23
 property_value: skos:exactMatch RHEA:47956
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/30193" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33066" xsd:anyURI
 
 [Term]
 id: GO:0102055
@@ -459953,9 +460417,10 @@
 
 [Term]
 id: GO:0102443
-name: L-2-hydroxycarboxylate dehydrogenase (NAD+) activity
+name: (2S)-2-hydroxycarboxylate dehydrogenase (NAD+) activity
 namespace: molecular_function
 def: "Catalysis of the reaction: a (2S)-2-hydroxycarboxylate + NAD+ = a 2-oxocarboxylate + NADH + H+." [RHEA:34555]
+synonym: "L-2-hydroxycarboxylate dehydrogenase (NAD+) activity" EXACT []
 xref: EC:1.1.1.337
 xref: MetaCyc:RXN-13927
 xref: RHEA:10176
@@ -459969,6 +460434,7 @@
 property_value: skos:narrowMatch RHEA:15533
 property_value: skos:narrowMatch RHEA:36371
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/30193" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33059" xsd:anyURI
 
 [Term]
 id: GO:0102444
@@ -460479,6 +460945,7 @@
 comment: This term has been obsoleted because it represents two molecular functions, 'nucleoside diphosphate phosphatase activity' and 'ribonucleoside triphosphate phosphatase activity'.
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/23454" xsd:anyURI
 is_obsolete: true
+consider: GO:0008413
 consider: GO:0017110
 consider: GO:0017111
 
@@ -461078,7 +461545,7 @@
 id: GO:0102546
 name: mannosylglycerate hydrolase activity
 namespace: molecular_function
-def: "Catalysis of the reaction: (2R)-2-O-(alpha-D-mannosyl)-glycerate + H2O = (R)-glycerate + D-mannose." [RHEA:58456]
+def: "Catalysis of the reaction: 2-O-(alpha-D-mannosyl)-D-glycerate + H2O = D-glycerate + D-mannose." [RHEA:58456]
 xref: EC:3.2.1.170
 xref: MetaCyc:RXN-14900
 xref: RHEA:58456
@@ -461087,12 +461554,13 @@
 property_value: skos:exactMatch MetaCyc:RXN-14900
 property_value: skos:exactMatch RHEA:58456
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/28776" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33059" xsd:anyURI
 
 [Term]
 id: GO:0102547
 name: glucosylglycerate hydrolase activity
 namespace: molecular_function
-def: "Catalysis of the reaction: (2R)-2-O-(alpha-D-glucopyranosyl)-glycerate + H2O = (R)-glycerate + D-glucose." [RHEA:32059]
+def: "Catalysis of the reaction: 2-O-(alpha-D-glucopyranosyl)-D-glycerate + H2O = D-glycerate + D-glucose." [RHEA:32059]
 xref: EC:3.2.1.208
 xref: MetaCyc:RXN-14901
 xref: RHEA:32059
@@ -461101,6 +461569,7 @@
 property_value: skos:exactMatch MetaCyc:RXN-14901
 property_value: skos:exactMatch RHEA:32059
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/28776" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33059" xsd:anyURI
 
 [Term]
 id: GO:0102549
@@ -464776,12 +465245,14 @@
 
 [Term]
 id: GO:0102910
-name: dirigent protein activity
+name: obsolete dirigent protein activity
 namespace: molecular_function
-def: "Catalysis of the reaction: 2 H+ + 2 coniferol + O2 = (+)-pinoresinol + 2 H2O. The The protein encoding this activity has been termed 'dirigent protein' because it does not express any catalytic activity and serves only to bind and orientate the coniferyl alcohol-derived free radicals." [GOC:pz, MetaCyc:RXN-8677, PMID:37202648]
-xref: MetaCyc:RXN-8677
-is_a: GO:0003674 ! molecular_function
+def: "OBSOLETE. Catalysis of the reaction: 2 H+ + 2 coniferol + O2 = (+)-pinoresinol + 2 H2O. The The protein encoding this activity has been termed 'dirigent protein' because it does not express any catalytic activity and serves only to bind and orientate the coniferyl alcohol-derived free radicals." [GOC:pz, MetaCyc:RXN-8677, PMID:37202648]
+comment: The reason for obsoletion is that this term duplicates GO:0042349 (guiding stereospecific synthesis activity). Dirigent proteins do not catalyze the reaction; they bind and orient the radical intermediates.
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/28942" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33107" xsd:anyURI
+is_obsolete: true
+replaced_by: GO:0042349
 
 [Term]
 id: GO:0102911
@@ -471735,12 +472206,24 @@
 
 [Term]
 id: GO:0106434
-name: retinal isomerization
+name: visual cycle
 namespace: biological_process
-def: "The reactions involved in isomerization of all trans to all cis retnal." [PMID:21447403]
+def: "A retinoid metabolic process by which the all-trans-retinal released from photobleached visual pigments is converted back into 11-cis-retinal, which recombines with opsin to regenerate light-sensitive visual pigment. In vertebrates, all-trans-retinal is reduced to all-trans-retinol in photoreceptor cells. In the canonical pathway, all-trans-retinol is carried to the retinal pigment epithelium, esterified, isomerohydrolysed to 11-cis-retinol and oxidized to 11-cis-retinal, which is returned to photoreceptor outer segments. A second, intraretinal pathway through Muller glia supplies 11-cis-retinoid mainly to cone photoreceptors." [PMID:21447403, PMID:22809103, PMID:23905688]
 comment: This process term replaces 'retinal isomerase' because the Enzyme Commission has determined that the reaction is known to be catalyzed by a pathway involving multiple steps, catalyzed by EC:1.1.1.300, EC:2.3.1.135, EC:3.1.1.64, and EC:1.1.1.315.
+synonym: "canonical visual cycle" NARROW []
+synonym: "chromophore regeneration" RELATED []
+synonym: "intraretinal visual cycle" NARROW []
+synonym: "retinal isomerization" RELATED []
+synonym: "retinoid cycle" EXACT []
+synonym: "retinoid visual cycle" EXACT []
+synonym: "rhodopsin regeneration" NARROW []
+synonym: "visual pigment regeneration" RELATED []
+xref: Reactome:R-HSA-2187335 "The retinoid cycle in cones (daylight vision)"
+xref: Reactome:R-HSA-2453902 "The canonical retinoid cycle in rods (twilight vision)"
 is_a: GO:0042574 ! retinal metabolic process
+relationship: part_of GO:0007601 ! visual perception
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/23669" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33034" xsd:anyURI
 created_by: hjd
 creation_date: 2022-09-28T16:44:26Z
 
@@ -472608,7 +473091,7 @@
 id: GO:0110068
 name: glucosylglycerate phosphorylase activity
 namespace: molecular_function
-def: "Catalysis of the reaction: (2R)-2-O-(alpha-D-glucopyranosyl)-glycerate + phosphate = (R)-glycerate + alpha-D-glucose 1-phosphate." [PMID:28754708, RHEA:55268]
+def: "Catalysis of the reaction: 2-O-(alpha-D-glucopyranosyl)-D-glycerate + phosphate = D-glycerate + alpha-D-glucose 1-phosphate." [PMID:28754708, RHEA:55268]
 xref: EC:2.4.1.352
 xref: MetaCyc:RXN-18999
 xref: RHEA:55268
@@ -472617,6 +473100,7 @@
 property_value: skos:exactMatch MetaCyc:RXN-18999
 property_value: skos:exactMatch RHEA:55268
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/30910" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33059" xsd:anyURI
 created_by: kmv
 creation_date: 2017-11-21T21:50:10Z
 
@@ -477670,12 +478154,13 @@
 id: GO:0120305
 name: regulation of pigmentation
 namespace: biological_process
-def: "Any process that modulates the frequency, rate or extent of the deposition or modulates the distribution of coloring matter in an organism." [GOC:krc]
+def: "Any process that modulates the frequency, rate or extent of pigmentation." [GOC:krc]
 is_a: GO:0050789 ! regulation of biological process
 intersection_of: GO:0065007 ! biological regulation
 intersection_of: regulates GO:0043473 ! pigmentation
 relationship: regulates GO:0043473 ! pigmentation
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/20524" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/20843" xsd:anyURI
 created_by: krc
 creation_date: 2021-02-09T19:37:35Z
 
@@ -478302,13 +478787,14 @@
 id: GO:0120509
 name: hydroxypyruvate reductase (NADPH) activity
 namespace: molecular_function
-def: "Catalysis of the reaction: (R)-glycerate + NADP+ = 3-hydroxypyruvate + NADPH + H+." [RHEA:18657]
+def: "Catalysis of the reaction: D-glycerate + NADP+ = 3-hydroxypyruvate + NADPH + H+." [RHEA:18657]
 xref: MetaCyc:RXN0-300
 xref: RHEA:18657
 is_a: GO:0016618 ! hydroxypyruvate reductase [NAD(P)H] activity
 property_value: skos:exactMatch RHEA:18657
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/25789" xsd:anyURI
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/30193" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33059" xsd:anyURI
 created_by: sjm
 creation_date: 2024-05-10T14:03:36Z
 
@@ -478854,13 +479340,14 @@
 id: GO:0120533
 name: glyceraldehyde-3-phosphate dehydrogenase (non-phosphorylating, [NAD(P)+] ) activity
 namespace: molecular_function
-def: "Catalysis of the reaction: D-glyceraldehyde 3-phosphate + NAD(P)+ + H2O = (2R)-3-phosphoglycerate + NAD(P)H + 2 H+." [EC:1.2.1.90]
+def: "Catalysis of the reaction: D-glyceraldehyde 3-phosphate + NAD(P)+ + H2O = 3-phospho-D-glycerate + NAD(P)H + 2 H+." [EC:1.2.1.90]
 synonym: "GAPN activity" BROAD [EC:1.2.1.90]
 synonym: "non-phosphorylating glyceraldehyde-3-phosphate dehydrogenase activity" BROAD [EC:1.2.1.90]
 xref: EC:1.2.1.90
 is_a: GO:0016620 ! oxidoreductase activity, acting on the aldehyde or oxo group of donors, NAD or NADP as acceptor
 property_value: skos:exactMatch EC:1.2.1.90
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/28144" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33059" xsd:anyURI
 created_by: sjm
 creation_date: 2024-11-28T16:08:56Z
 
@@ -479411,9 +479898,10 @@
 
 [Term]
 id: GO:0120572
-name: L-lactate oxidase activity
+name: (S)-lactate oxidase activity
 namespace: molecular_function
 def: "Catalysis of the reaction: (S)-lactate + O2 = pyruvate + H2O2." [PMID:34555022, PMID:8589073, RHEA:55868]
+synonym: "L-lactate oxidase activity" EXACT []
 xref: KEGG_REACTION:R11996
 xref: MetaCyc:LACTATE-2-MONOOXYGENASE-RXN
 xref: RHEA:55868
@@ -479422,6 +479910,7 @@
 property_value: skos:exactMatch MetaCyc:LACTATE-2-MONOOXYGENASE-RXN
 property_value: skos:exactMatch RHEA:55868
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/30905#issuecomment-3389060260" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33059" xsd:anyURI
 created_by: sjm
 creation_date: 2026-01-20T09:45:52Z
 
@@ -481094,10 +481583,13 @@
 name: iron-sulfur cluster chaperone activity
 namespace: molecular_function
 def: "Binding to an iron-sulfur cluster and delivering it to an acceptor molecule." [PMID:22966982, PMID:29051382]
+synonym: "Fe-S transferase activity" RELATED [GOC:bf]
 synonym: "iron-sulfur cluster carrier activity" EXACT []
+synonym: "iron-sulfur transferase activity" RELATED []
 is_a: GO:0016530 ! metallochaperone activity
 relationship: has_part GO:0051536 ! iron-sulfur cluster binding
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/14539" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33138" xsd:anyURI
 created_by: pg
 creation_date: 2017-11-10T08:55:38Z
 
@@ -481304,7 +481796,7 @@
 namespace: cellular_component
 def: "Hydrogel filling the interstitial extracellular matrix space. Composed of proteoglycans such as hyaluronan and lectin-binding proteoglycans, SPOCK proteoglycans and small leucin-rich proteoglycan (SLRP)." [PMID:21123617, PMID:25701227, PMID:33605520, PMID:39223427]
 is_a: GO:0030312 ! external encapsulating structure
-relationship: part_of GO:0005614 ! interstitial matrix
+relationship: part_of GO:0005614 ! interstitial extracellular matrix
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/29269" xsd:anyURI
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/29488" xsd:anyURI
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/29489" xsd:anyURI
@@ -481318,7 +481810,7 @@
 namespace: cellular_component
 def: "The solid compartment of the interstitial matrix, including interstitial collagens such as fibrillar and fibril-associated collagens and non-collagenous glycoproteins like fibronectin and elastin." [PMID:3284468, PMID:34807416]
 is_a: GO:0030312 ! external encapsulating structure
-relationship: part_of GO:0005614 ! interstitial matrix
+relationship: part_of GO:0005614 ! interstitial extracellular matrix
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/29505" xsd:anyURI
 created_by: pg
 creation_date: 2025-03-20T11:44:22Z
@@ -481550,25 +482042,29 @@
 
 [Term]
 id: GO:0140170
-name: D-lactate dehydrogenase (FAD) activity
+name: (R)-lactate dehydrogenase (FAD) activity
 namespace: molecular_function
 def: "Catalysis of the reaction: (R)-lactate + FAD + H+ = FADH2 + pyruvate." [RHEA:82479]
+synonym: "D-lactate dehydrogenase (FAD) activity" EXACT []
 xref: RHEA:82479
-is_a: GO:0047809 ! D-lactate dehydrogenase activity
+is_a: GO:0047809 ! (R)-lactate dehydrogenase activity
 is_a: GO:0140174 ! (2R)-2-hydroxycarboxylate dehydrogenase (FAD) activity
 property_value: skos:exactMatch RHEA:82479
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/30132" xsd:anyURI
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32501" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33059" xsd:anyURI
 created_by: pg
 creation_date: 2025-04-17T08:20:22Z
 
 [Term]
 id: GO:0140171
-name: L-lactate dehydrogenase activity
+name: (S)-lactate dehydrogenase activity
 namespace: molecular_function
 def: "Catalysis of the reaction: (S)-lactate + A = AH(2) + pyruvate." [GOC:pg]
+synonym: "L-lactate dehydrogenase activity" EXACT []
 is_a: GO:0004457 ! lactate dehydrogenase activity
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/30132" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33059" xsd:anyURI
 created_by: pg
 creation_date: 2025-04-17T08:24:35Z
 
@@ -483367,7 +483863,7 @@
 name: unfolded protein holdase activity
 namespace: molecular_function
 def: "A protein carrier activity that binds to a protein in an unfolded state and escorts it to an acceptor molecule or to a specific location. The unfolded protein carrier prevents aggregation of the target protein until it is delivered to its final destination." [PMID:39488384]
-comment: Note that an holdase binds an unfolded protein and keeps it unfolded, unlike a protein folding chaperone, which binds an unfolded protein to fold it.
+comment: Note that a holdase binds an unfolded protein and keeps it unfolded, unlike a protein folding chaperone (GO:0044183), which binds an unfolded protein to fold it. For factors that bind a subunit or subcomplex and hand it on to an assembly intermediate or partner subunits during complex assembly, use protein-containing complex assembly chaperone activity (GO:7770176).
 synonym: "carbohydrate-binding holdase" NARROW []
 synonym: "holdase" EXACT []
 synonym: "holdase-carrier chaperone" EXACT []
@@ -484218,6 +484714,7 @@
 name: protein complex scaffold activity
 namespace: molecular_function
 def: "A structural molecule activity of a protein-containing complex component that serves to hold the complex together. Protein complex scaffolds are integral members of complexes." [PMID:41298522]
+comment: Note that a protein complex scaffold is a stable component of the complex. Assembly factors that bind subunits or subcomplexes during assembly and leave before the complex is complete should use protein-containing complex assembly chaperone activity (GO:7770176).
 synonym: "protein-complex scaffolding activity" EXACT []
 synonym: "protein-containing complex scaffold activity" EXACT []
 is_a: GO:0005198 ! structural molecule activity
@@ -486148,7 +486645,6 @@
 namespace: biological_process
 def: "The aggregation, arrangement and bonding together of a set of components to form the CMG complex, a protein complex that contains the GINS complex, Cdc45p, and the heterohexameric MCM complex, and that is involved in unwinding DNA during replication. The process begins when additional proteins (e.g. Cdc45 and Sld3) join the loaded, inactive double MCM hexamer at replication origins, and ends when Mcm10 triggers the separation of the Mcm2-7 double hexamers, forming two active CMG complexes." [PMID:22718908, PMID:28501329]
 is_a: GO:0071163 ! DNA replication preinitiation complex assembly
-relationship: part_of GO:1902315 ! nuclear cell cycle DNA replication initiation
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/16570" xsd:anyURI
 created_by: pg
 creation_date: 2020-10-12T16:42:17Z
@@ -487764,7 +488260,7 @@
 id: GO:0140665
 name: ATP-dependent H3-H4 histone complex chaperone activity
 namespace: molecular_function
-def: "A histone chaperone that carries a H3-H4 histone complex, driven by ATP hydrolysis." [PMID:31848341, PMID:33658433]
+def: "Binding to an H3-H4 histone complex and carrying it to or from DNA or another histone chaperone, driven by ATP hydrolysis. This activity may also involve shielding the histone complex from non-productive interactions." [PMID:31848341, PMID:33658433]
 synonym: "ATP-dependent H3-H4 histone complex loader activity" NARROW []
 synonym: "H3-H4 dimer loading activity" EXACT []
 synonym: "H3-H4 histone chaperone" BROAD []
@@ -487777,6 +488273,7 @@
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/21580" xsd:anyURI
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/21733" xsd:anyURI
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/28520" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33102" xsd:anyURI
 created_by: pg
 creation_date: 2021-06-22T13:57:16Z
 
@@ -487906,7 +488403,7 @@
 name: ATP-dependent histone chaperone activity
 namespace: molecular_function
 alt_id: GO:0140675
-def: "Binding to and carrying a histone or a histone complex to unload or deposit it as a nucleosome, driven by ATP hydrolysis." [PMID:26459557]
+def: "Binding to a histone or histone complex and carrying it to or from DNA or another histone chaperone, thereby mediating nucleosome assembly, disassembly or histone exchange, driven by ATP hydrolysis. This activity may also involve shielding the histone from non-productive interactions." [PMID:26459557]
 synonym: "ATP-dependent histone loader activity" NARROW []
 synonym: "ATP-dependent histone unloader activity" NARROW []
 synonym: "histone loader activity" NARROW []
@@ -487918,6 +488415,7 @@
 is_a: GO:0140713 ! histone chaperone activity
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/21733" xsd:anyURI
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/22129" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33102" xsd:anyURI
 created_by: pg
 creation_date: 2021-06-29T12:42:57Z
 
@@ -487938,11 +488436,12 @@
 id: GO:0140677
 name: molecular function activator activity
 namespace: molecular_function
-def: "A molecular function regulator that activates or increases the activity of its target via non-covalent binding that does not result in covalent modification to the target." [GOC:curators]
+def: "A molecular function regulator that activates or increases the activity of its target via direct binding, without itself catalyzing a covalent modification of the target." [GOC:curators]
 comment: This term should only be used in cases when the regulator directly interacts with its target and does not itself catalyze a covalent modification of it, such as phosphorylation or proteolytic cleavage.
 is_a: GO:0098772 ! molecular function regulator activity
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/21782" xsd:anyURI
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/25165" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32973" xsd:anyURI
 created_by: pg
 creation_date: 2021-07-07T07:24:16Z
 
@@ -487950,11 +488449,12 @@
 id: GO:0140678
 name: molecular function inhibitor activity
 namespace: molecular_function
-def: "A molecular function regulator that inhibits or decreases the activity of its target via non-covalent binding that does not result in covalent modification to the target." [GOC:curators]
+def: "A molecular function regulator that inhibits or decreases the activity of its target via direct binding, without itself catalyzing a covalent modification of the target." [GOC:curators]
 comment: This term should only be used in cases when the regulator directly interacts with its target and does not itself catalyze a covalent modification of it, such as phosphorylation or proteolytic cleavage.
 is_a: GO:0098772 ! molecular function regulator activity
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/21782" xsd:anyURI
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/25165" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32973" xsd:anyURI
 created_by: pg
 creation_date: 2021-07-07T07:24:32Z
 
@@ -488385,13 +488885,16 @@
 id: GO:0140713
 name: histone chaperone activity
 namespace: molecular_function
-def: "Binding to and carrying a histone or a histone complex to unload or deposit it as a nucleosome. The histone can be newly synthesized or result from nucleosome disassembly (either spontaneously, or by a histone chaperone)." [PMID:26459557]
+def: "Binding to a histone or histone complex and carrying it to or from DNA or another histone chaperone, thereby mediating nucleosome assembly, disassembly or histone exchange. This activity may also involve shielding the histone from non-productive interactions." [PMID:26459557, PMID:28053344]
 synonym: "histone carrier activity" EXACT []
 synonym: "nucleosome remodeling activity" RELATED []
 is_a: GO:0140597 ! protein carrier activity
+is_a: GO:7770177 ! protein-containing complex chaperone activity
 relationship: has_part GO:0042393 ! histone binding
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/22126" xsd:anyURI
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/22129" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33071" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33102" xsd:anyURI
 created_by: pg
 creation_date: 2021-09-10T15:22:31Z
 
@@ -489241,7 +489744,7 @@
 namespace: molecular_function
 def: "A molecular function that involves direct binding to one of the subunits of a protein-containing complex and promoting the dissociation of one or many subunits. This often happens by changing the conformation of the protein being bound, which decreases its affinity for the rest of the complex." [PMID:23727094, PMID:29779865, PMID:34836783]
 synonym: "protein unfoldase activity" BROAD []
-is_a: GO:0003674 ! molecular_function
+is_a: GO:7770177 ! protein-containing complex chaperone activity
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/23065" xsd:anyURI
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/23088" xsd:anyURI
 created_by: pg
@@ -489252,7 +489755,7 @@
 name: protein-containing complex stabilizing activity
 namespace: molecular_function
 def: "A molecular function that involves direct binding to one of the subunits of a protein-containing complex, thus preventing an interaction with a factor that would promote dissociation of the complex." [PMID:34040253]
-is_a: GO:0003674 ! molecular_function
+is_a: GO:7770177 ! protein-containing complex chaperone activity
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/23065" xsd:anyURI
 created_by: pg
 creation_date: 2022-03-23T12:57:00Z
@@ -490286,7 +490789,7 @@
 id: GO:0140849
 name: ATP-dependent H2AZ histone chaperone activity
 namespace: molecular_function
-def: "A histone chaperone that mediates the exchange of histone H2A-H2B dimer and histone H2AZ-H2B dimers in a nucleosome, driven by ATP hydrolysis. Some chaperones insert H2AZ-H2B dimers and remove H2A-H2B, while others do the opposite." [PMID:21241891, PMID:23580526, PMID:30309918]
+def: "Binding to histone H2A-H2B and histone H2AZ-H2B dimers and exchanging one for the other in a nucleosome, driven by ATP hydrolysis. Some chaperones insert H2AZ-H2B dimers and remove H2A-H2B dimers, while others do the opposite. This activity may also involve shielding the histone dimers from non-productive interactions." [PMID:21241891, PMID:23580526, PMID:30309918]
 comment: Drosophila H2AV corresponds to histone H2AZ.
 synonym: "ATP-dependent H2A.Z histone chaperone activity" EXACT []
 synonym: "H2AZ histone exchange activity" RELATED []
@@ -490294,6 +490797,7 @@
 property_value: skos:broadMatch RHEA:13065
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/23463" xsd:anyURI
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/28520" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33102" xsd:anyURI
 created_by: pg
 creation_date: 2022-06-09T07:45:18Z
 
@@ -490911,10 +491415,11 @@
 id: GO:0140890
 name: H1 histone chaperone activity
 namespace: molecular_function
-def: "A histone chaperone that carries a H1 histone." [PMID:12509435]
+def: "Binding to an H1 histone and carrying it to or from DNA or another histone chaperone. This activity may also involve shielding the histone from non-productive interactions." [PMID:12509435]
 synonym: "H1 histone carrier activity" EXACT []
 is_a: GO:0140713 ! histone chaperone activity
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/23679" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33102" xsd:anyURI
 created_by: pg
 creation_date: 2022-07-12T12:24:11Z
 
@@ -491451,11 +491956,13 @@
 xref: RHEA:65384
 xref: RHEA:65388
 is_a: GO:0016462 ! pyrophosphatase activity
+is_a: GO:0140098 ! catalytic activity, acting on RNA
 property_value: skos:exactMatch EC:3.6.1.59
 property_value: skos:narrowMatch RHEA:37099
 property_value: skos:narrowMatch RHEA:37103
 property_value: skos:narrowMatch RHEA:65384
 property_value: skos:narrowMatch RHEA:65388
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/24720" xsd:anyURI
 created_by: pg
 creation_date: 2022-10-24T15:37:32Z
 
@@ -491471,12 +491978,14 @@
 xref: RHEA:60872
 xref: RHEA:67484
 is_a: GO:0016462 ! pyrophosphatase activity
+is_a: GO:0140098 ! catalytic activity, acting on RNA
 property_value: skos:exactMatch EC:3.6.1.62
 property_value: skos:exactMatch RHEA:67484
 property_value: skos:narrowMatch RHEA:37371
 property_value: skos:narrowMatch RHEA:60868
 property_value: skos:narrowMatch RHEA:60872
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/23290" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/24720" xsd:anyURI
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/30193" xsd:anyURI
 created_by: pg
 creation_date: 2022-10-24T15:48:42Z
@@ -498942,13 +499451,15 @@
 
 [Term]
 id: GO:0160193
-name: L-lactate dehydrogenase inhibitor activity
+name: (S)-lactate dehydrogenase inhibitor activity
 namespace: molecular_function
-def: "Binds to and stops, prevents or reduces the activity of L-lactate dehydrogenase." [PMID:33406399]
+def: "Binds to and stops, prevents or reduces the activity of (S)-lactate dehydrogenase." [PMID:33406399]
 comment: This term should only be used in cases when the regulator directly interacts with the enzyme and does not itself catalyze a covalent modification of it, such as phosphorylation or proteolytic cleavage.
+synonym: "L-lactate dehydrogenase inhibitor activity" EXACT []
 is_a: GO:0004857 ! enzyme inhibitor activity
-relationship: negatively_regulates GO:0004459 ! L-lactate dehydrogenase (NAD+) activity
+relationship: negatively_regulates GO:0004459 ! (S)-lactate dehydrogenase (NAD+) activity
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/28309" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33059" xsd:anyURI
 created_by: rynl
 creation_date: 2024-07-08T17:25:44Z
 
@@ -499505,7 +500016,7 @@
 synonym: "aldehyde oxidative decarbonylase activity" BROAD []
 xref: RHEA:83559
 xref: RHEA:83563
-is_a: GO:0016830 ! carbon-carbon lyase activity
+is_a: GO:0016712 ! oxidoreductase activity, acting on paired donors, with incorporation or reduction of molecular oxygen, reduced flavin or flavoprotein as one donor, and incorporation of one atom of oxygen
 property_value: skos:exactMatch RHEA:83563
 property_value: skos:narrowMatch RHEA:83559
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/28217" xsd:anyURI
@@ -500619,12 +501130,14 @@
 
 [Term]
 id: GO:0170008
-name: mRNA phosphatase activator activity
+name: m(7)GpppN-mRNA hydrolase activator activity
 namespace: molecular_function
-def: "Binds to and increases the activity of mRNA phosphatase." [PMID:22323607]
+def: "Binds to and increases the activity of an m(7)GpppN-mRNA hydrolase, an enzyme that removes the 5' N7-methylguanosine cap from mRNA, releasing N7-methyl-GDP." [PMID:22323607]
 comment: This term should only be used in cases when the regulator directly interacts with the enzyme and does not itself catalyze a covalent modification of it, such as phosphorylation or proteolytic cleavage.
+synonym: "5'-(N(7)-methylguanosine 5'-triphospho)-[mRNA] hydrolase activator activity" EXACT []
+synonym: "mRNA phosphatase activator activity" RELATED []
 is_a: GO:0008047 ! enzyme activator activity
-relationship: positively_regulates GO:0140818 ! mRNA 5'-triphosphate monophosphatase activity
+relationship: positively_regulates GO:0140933 ! 5'-(N(7)-methylguanosine 5'-triphospho)-[mRNA] hydrolase activity
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/24720" xsd:anyURI
 created_by: ew
 creation_date: 2023-01-25T18:31:14Z
@@ -501462,6 +501975,33 @@
 creation_date: 2026-11-17T22:34:30Z
 
 [Term]
+id: GO:0170090
+name: cohibitin complex
+namespace: cellular_component
+def: "An inner mitochondrial membrane protein complex that in S. cerevisiae consists of Aim11, Iai11, Gep7 and Mtc3. The complex has been implicated in the TIM22 complex-dependent insertion of carrier proteins into the inner membrane and in the biogenesis of cytochrome c oxidase and ATP synthase." [PMID:42839116, PMID:43147151]
+synonym: "Aim11-Mtc3-Iai11-Gep7 assembly complex" EXACT [PMID:42839116]
+synonym: "AMIGa complex" EXACT [PMID:42839116]
+synonym: "comrade-of-prohibitin complex" EXACT [PMID:43147151]
+is_a: GO:0098800 ! inner mitochondrial membrane protein complex
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33097" xsd:anyURI
+created_by: ew
+creation_date: 2026-12-11T23:12:45Z
+
+[Term]
+id: GO:0170091
+name: nucleus-vacuole junction remodeling
+namespace: biological_process
+def: "A cellular component organization process that alters the molecular composition, size, or function of an existing nucleus-vacuole junction; includes the recruitment of additional proteins to the junction. In S. cerevisiae, the nucleus-vacuole junction expands and recruits stress-specific proteins in response to metabolic or proteostatic stress." [PMID:33053148, PMID:34124572, PMID:42227952, PMID:43059573]
+comment: Formation of the junction is captured by GO:0071562 nucleus-vacuole junction assembly; do not annotate the junction tethers here. Proteins that only localize to the junction during remodeling should be annotated to GO:0071561 nucleus-vacuole junction rather than to this process.
+synonym: "nucleus-vacuole junction remodelling" EXACT []
+synonym: "NVJ expansion" NARROW []
+synonym: "NVJ remodeling" EXACT []
+is_a: GO:0016043 ! cellular component organization
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33096" xsd:anyURI
+created_by: ew
+creation_date: 2026-12-11T23:22:09Z
+
+[Term]
 id: GO:0180000
 name: histone methyltransferase inhibitor activity
 namespace: molecular_function
@@ -513659,7 +514199,6 @@
 synonym: "emericellamide degradation" EXACT [GOC:TermGenie]
 is_a: GO:0016042 ! lipid catabolic process
 is_a: GO:0050762 ! depsipeptide catabolic process
-is_a: GO:0072340 ! lactam catabolic process
 is_a: GO:0090487 ! secondary metabolite catabolic process
 is_a: GO:1901335 ! lactone catabolic process
 created_by: di
@@ -513677,7 +514216,6 @@
 is_a: GO:0008610 ! lipid biosynthetic process
 is_a: GO:0044550 ! secondary metabolite biosynthetic process
 is_a: GO:0050763 ! depsipeptide biosynthetic process
-is_a: GO:0072339 ! lactam biosynthetic process
 is_a: GO:1901336 ! lactone biosynthetic process
 created_by: di
 creation_date: 2012-05-15T01:33:31Z
@@ -515456,7 +515994,6 @@
 synonym: "regulation of emericellamide formation" EXACT [GOC:TermGenie]
 synonym: "regulation of emericellamide synthesis" EXACT [GOC:TermGenie]
 is_a: GO:0046890 ! regulation of lipid biosynthetic process
-is_a: GO:0062012 ! regulation of small molecule metabolic process
 is_a: GO:1900376 ! regulation of secondary metabolite biosynthetic process
 intersection_of: GO:0065007 ! biological regulation
 intersection_of: regulates GO:1900557 ! emericellamide biosynthetic process
@@ -515494,7 +516031,6 @@
 synonym: "negative regulation of emericellamide formation" EXACT [GOC:TermGenie]
 synonym: "negative regulation of emericellamide synthesis" EXACT [GOC:TermGenie]
 is_a: GO:0051055 ! negative regulation of lipid biosynthetic process
-is_a: GO:0062014 ! negative regulation of small molecule metabolic process
 is_a: GO:1900377 ! negative regulation of secondary metabolite biosynthetic process
 is_a: GO:1900658 ! regulation of emericellamide biosynthetic process
 intersection_of: GO:0065007 ! biological regulation
@@ -515533,7 +516069,6 @@
 synonym: "upregulation of emericellamide formation" EXACT [GOC:TermGenie]
 synonym: "upregulation of emericellamide synthesis" EXACT [GOC:TermGenie]
 is_a: GO:0046889 ! positive regulation of lipid biosynthetic process
-is_a: GO:0062013 ! positive regulation of small molecule metabolic process
 is_a: GO:1900378 ! positive regulation of secondary metabolite biosynthetic process
 is_a: GO:1900658 ! regulation of emericellamide biosynthetic process
 intersection_of: GO:0065007 ! biological regulation
@@ -518645,7 +519180,7 @@
 synonym: "Pseurotin catabolic process" RELATED [GOC:TermGenie]
 synonym: "Pseurotin catabolism" RELATED [GOC:TermGenie]
 synonym: "Pseurotin degradation" RELATED [GOC:TermGenie]
-is_a: GO:0072340 ! lactam catabolic process
+is_a: GO:0090487 ! secondary metabolite catabolic process
 created_by: di
 creation_date: 2012-06-04T09:37:41Z
 
@@ -518663,7 +519198,7 @@
 synonym: "Pseurotin biosynthetic process" RELATED [GOC:TermGenie]
 synonym: "Pseurotin formation" RELATED [GOC:TermGenie]
 synonym: "Pseurotin synthesis" RELATED [GOC:TermGenie]
-is_a: GO:0072339 ! lactam biosynthetic process
+is_a: GO:0044550 ! secondary metabolite biosynthetic process
 created_by: di
 creation_date: 2012-06-04T09:37:49Z
 
@@ -519631,8 +520166,7 @@
 synonym: "regulation of Pseurotin biosynthetic process" RELATED [GOC:TermGenie]
 synonym: "regulation of Pseurotin formation" RELATED [GOC:TermGenie]
 synonym: "regulation of Pseurotin synthesis" RELATED [GOC:TermGenie]
-is_a: GO:0009889 ! regulation of biosynthetic process
-is_a: GO:0062012 ! regulation of small molecule metabolic process
+is_a: GO:1900376 ! regulation of secondary metabolite biosynthetic process
 intersection_of: GO:0065007 ! biological regulation
 intersection_of: regulates GO:1900790 ! pseurotin A biosynthetic process
 relationship: regulates GO:1900790 ! pseurotin A biosynthetic process
@@ -519647,8 +520181,7 @@
 synonym: "down regulation of pseurotin A biosynthetic process" EXACT [GOC:TermGenie]
 synonym: "down-regulation of pseurotin A biosynthetic process" EXACT [GOC:TermGenie]
 synonym: "downregulation of pseurotin A biosynthetic process" EXACT [GOC:TermGenie]
-is_a: GO:0009890 ! negative regulation of biosynthetic process
-is_a: GO:0062014 ! negative regulation of small molecule metabolic process
+is_a: GO:1900377 ! negative regulation of secondary metabolite biosynthetic process
 is_a: GO:1900849 ! regulation of pseurotin A biosynthetic process
 intersection_of: GO:0065007 ! biological regulation
 intersection_of: negatively_regulates GO:1900790 ! pseurotin A biosynthetic process
@@ -519664,8 +520197,7 @@
 synonym: "up regulation of pseurotin A biosynthetic process" EXACT [GOC:TermGenie]
 synonym: "up-regulation of pseurotin A biosynthetic process" EXACT [GOC:TermGenie]
 synonym: "upregulation of pseurotin A biosynthetic process" EXACT [GOC:TermGenie]
-is_a: GO:0009891 ! positive regulation of biosynthetic process
-is_a: GO:0062013 ! positive regulation of small molecule metabolic process
+is_a: GO:1900378 ! positive regulation of secondary metabolite biosynthetic process
 is_a: GO:1900849 ! regulation of pseurotin A biosynthetic process
 intersection_of: GO:0065007 ! biological regulation
 intersection_of: positively_regulates GO:1900790 ! pseurotin A biosynthetic process
@@ -524150,25 +524682,26 @@
 
 [Term]
 id: GO:1901090
-name: regulation of protein tetramerization
+name: obsolete regulation of protein tetramerization
 namespace: biological_process
-def: "Any process that modulates the frequency, rate or extent of protein tetramerization." [GOC:pm, GOC:TermGenie]
+def: "OBSOLETE. Any process that modulates the frequency, rate or extent of protein tetramerization." [GOC:pm, GOC:TermGenie]
+comment: The reason for obsoletion is that capturing the stoichiometry of protein interactions is not within the scope of GO.
 synonym: "regulation of protein tetramer assembly" EXACT [GOC:TermGenie]
 synonym: "regulation of protein tetramer biosynthesis" EXACT [GOC:TermGenie]
 synonym: "regulation of protein tetramer biosynthetic process" EXACT [GOC:TermGenie]
 synonym: "regulation of protein tetramer formation" EXACT [GOC:TermGenie]
-is_a: GO:0032459 ! regulation of protein oligomerization
-intersection_of: GO:0065007 ! biological regulation
-intersection_of: regulates GO:0051262 ! protein tetramerization
-relationship: regulates GO:0051262 ! protein tetramerization
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33004" xsd:anyURI
+is_obsolete: true
+consider: GO:0043254
 created_by: pm
 creation_date: 2012-07-06T12:51:00Z
 
 [Term]
 id: GO:1901091
-name: negative regulation of protein tetramerization
+name: obsolete negative regulation of protein tetramerization
 namespace: biological_process
-def: "Any process that stops, prevents or reduces the frequency, rate or extent of protein tetramerization." [GOC:pm, GOC:TermGenie]
+def: "OBSOLETE. Any process that stops, prevents or reduces the frequency, rate or extent of protein tetramerization." [GOC:pm, GOC:TermGenie]
+comment: The reason for obsoletion is that capturing the stoichiometry of protein interactions is not within the scope of GO.
 synonym: "down regulation of protein tetramer assembly" EXACT [GOC:TermGenie]
 synonym: "down regulation of protein tetramer biosynthesis" EXACT [GOC:TermGenie]
 synonym: "down regulation of protein tetramer biosynthetic process" EXACT [GOC:TermGenie]
@@ -524193,19 +524726,18 @@
 synonym: "negative regulation of protein tetramer biosynthesis" EXACT [GOC:TermGenie]
 synonym: "negative regulation of protein tetramer biosynthetic process" EXACT [GOC:TermGenie]
 synonym: "negative regulation of protein tetramer formation" EXACT [GOC:TermGenie]
-is_a: GO:0032460 ! negative regulation of protein oligomerization
-is_a: GO:1901090 ! regulation of protein tetramerization
-intersection_of: GO:0065007 ! biological regulation
-intersection_of: negatively_regulates GO:0051262 ! protein tetramerization
-relationship: negatively_regulates GO:0051262 ! protein tetramerization
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33004" xsd:anyURI
+is_obsolete: true
+consider: GO:0031333
 created_by: pm
 creation_date: 2012-07-06T12:51:24Z
 
 [Term]
 id: GO:1901092
-name: positive regulation of protein tetramerization
+name: obsolete positive regulation of protein tetramerization
 namespace: biological_process
-def: "Any process that activates or increases the frequency, rate or extent of protein tetramerization." [GOC:pm, GOC:TermGenie]
+def: "OBSOLETE. Any process that activates or increases the frequency, rate or extent of protein tetramerization." [GOC:pm, GOC:TermGenie]
+comment: The reason for obsoletion is that capturing the stoichiometry of protein interactions is not within the scope of GO.
 synonym: "activation of protein tetramer assembly" NARROW [GOC:TermGenie]
 synonym: "activation of protein tetramer biosynthesis" NARROW [GOC:TermGenie]
 synonym: "activation of protein tetramer biosynthetic process" NARROW [GOC:TermGenie]
@@ -524230,36 +524762,34 @@
 synonym: "upregulation of protein tetramer biosynthetic process" EXACT [GOC:TermGenie]
 synonym: "upregulation of protein tetramer formation" EXACT [GOC:TermGenie]
 synonym: "upregulation of protein tetramerization" EXACT [GOC:TermGenie]
-is_a: GO:0032461 ! positive regulation of protein oligomerization
-is_a: GO:1901090 ! regulation of protein tetramerization
-intersection_of: GO:0065007 ! biological regulation
-intersection_of: positively_regulates GO:0051262 ! protein tetramerization
-relationship: positively_regulates GO:0051262 ! protein tetramerization
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33004" xsd:anyURI
+is_obsolete: true
+consider: GO:0031334
 created_by: pm
 creation_date: 2012-07-06T12:51:32Z
 
 [Term]
 id: GO:1901093
-name: regulation of protein homotetramerization
+name: obsolete regulation of protein homotetramerization
 namespace: biological_process
-def: "Any process that modulates the frequency, rate or extent of protein homotetramerization." [GOC:pm, GOC:TermGenie]
+def: "OBSOLETE. Any process that modulates the frequency, rate or extent of protein homotetramerization." [GOC:pm, GOC:TermGenie]
+comment: The reason for obsoletion is that capturing the stoichiometry of protein interactions is not within the scope of GO.
 synonym: "regulation of protein homotetramer assembly" EXACT [GOC:TermGenie]
 synonym: "regulation of protein homotetramer biosynthesis" EXACT [GOC:TermGenie]
 synonym: "regulation of protein homotetramer biosynthetic process" EXACT [GOC:TermGenie]
 synonym: "regulation of protein homotetramer formation" EXACT [GOC:TermGenie]
-is_a: GO:0032462 ! regulation of protein homooligomerization
-is_a: GO:1901090 ! regulation of protein tetramerization
-intersection_of: GO:0065007 ! biological regulation
-intersection_of: regulates GO:0051289 ! protein homotetramerization
-relationship: regulates GO:0051289 ! protein homotetramerization
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33004" xsd:anyURI
+is_obsolete: true
+consider: GO:0043254
 created_by: pm
 creation_date: 2012-07-06T12:57:33Z
 
 [Term]
 id: GO:1901094
-name: negative regulation of protein homotetramerization
+name: obsolete negative regulation of protein homotetramerization
 namespace: biological_process
-def: "Any process that stops, prevents or reduces the frequency, rate or extent of protein homotetramerization." [GOC:pm, GOC:TermGenie]
+def: "OBSOLETE. Any process that stops, prevents or reduces the frequency, rate or extent of protein homotetramerization." [GOC:pm, GOC:TermGenie]
+comment: The reason for obsoletion is that capturing the stoichiometry of protein interactions is not within the scope of GO.
 synonym: "down regulation of protein homotetramer assembly" EXACT [GOC:TermGenie]
 synonym: "down regulation of protein homotetramer biosynthesis" EXACT [GOC:TermGenie]
 synonym: "down regulation of protein homotetramer biosynthetic process" EXACT [GOC:TermGenie]
@@ -524284,20 +524814,18 @@
 synonym: "negative regulation of protein homotetramer biosynthesis" EXACT [GOC:TermGenie]
 synonym: "negative regulation of protein homotetramer biosynthetic process" EXACT [GOC:TermGenie]
 synonym: "negative regulation of protein homotetramer formation" EXACT [GOC:TermGenie]
-is_a: GO:0032463 ! negative regulation of protein homooligomerization
-is_a: GO:1901091 ! negative regulation of protein tetramerization
-is_a: GO:1901093 ! regulation of protein homotetramerization
-intersection_of: GO:0065007 ! biological regulation
-intersection_of: negatively_regulates GO:0051289 ! protein homotetramerization
-relationship: negatively_regulates GO:0051289 ! protein homotetramerization
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33004" xsd:anyURI
+is_obsolete: true
+consider: GO:0031333
 created_by: pm
 creation_date: 2012-07-06T12:57:58Z
 
 [Term]
 id: GO:1901095
-name: positive regulation of protein homotetramerization
+name: obsolete positive regulation of protein homotetramerization
 namespace: biological_process
-def: "Any process that activates or increases the frequency, rate or extent of protein homotetramerization." [GOC:pm, GOC:TermGenie]
+def: "OBSOLETE. Any process that activates or increases the frequency, rate or extent of protein homotetramerization." [GOC:pm, GOC:TermGenie]
+comment: The reason for obsoletion is that capturing the stoichiometry of protein interactions is not within the scope of GO.
 synonym: "activation of protein homotetramer assembly" NARROW [GOC:TermGenie]
 synonym: "activation of protein homotetramer biosynthesis" NARROW [GOC:TermGenie]
 synonym: "activation of protein homotetramer biosynthetic process" NARROW [GOC:TermGenie]
@@ -524322,12 +524850,9 @@
 synonym: "upregulation of protein homotetramer biosynthetic process" EXACT [GOC:TermGenie]
 synonym: "upregulation of protein homotetramer formation" EXACT [GOC:TermGenie]
 synonym: "upregulation of protein homotetramerization" EXACT [GOC:TermGenie]
-is_a: GO:0032464 ! positive regulation of protein homooligomerization
-is_a: GO:1901092 ! positive regulation of protein tetramerization
-is_a: GO:1901093 ! regulation of protein homotetramerization
-intersection_of: GO:0065007 ! biological regulation
-intersection_of: positively_regulates GO:0051289 ! protein homotetramerization
-relationship: positively_regulates GO:0051289 ! protein homotetramerization
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33004" xsd:anyURI
+is_obsolete: true
+consider: GO:0031334
 created_by: pm
 creation_date: 2012-07-06T12:58:06Z
 
@@ -526830,14 +527355,13 @@
 
 [Term]
 id: GO:1901232
-name: regulation of convergent extension involved in axis elongation
+name: obsolete regulation of convergent extension involved in axis elongation
 namespace: biological_process
-def: "Any process that modulates the frequency, rate or extent of convergent extension involved in axis elongation." [GOC:BHF, GOC:TermGenie]
-is_a: GO:0048638 ! regulation of developmental growth
-is_a: GO:1905330 ! regulation of morphogenesis of an epithelium
-intersection_of: GO:0065007 ! biological regulation
-intersection_of: regulates GO:0060028 ! convergent extension involved in axis elongation
-relationship: regulates GO:0060028 ! convergent extension involved in axis elongation
+def: "OBSOLETE. Any process that modulates the frequency, rate or extent of convergent extension involved in axis elongation." [GOC:BHF, GOC:TermGenie]
+comment: The reason for obsoletion is that these terms are pre-composed and should be captured using GO-CAM or annotation extensions.
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32986" xsd:anyURI
+is_obsolete: true
+consider: GO:0060026
 created_by: vk
 creation_date: 2012-08-07T14:21:46Z
 
@@ -539101,9 +539625,10 @@
 def: "The directed movement a dense core granule within a cell." [GOC:kmv, GOC:TermGenie, PMID:23358451]
 comment: goslim_synapse
 synonym: "dense core vesicle transport" EXACT [GOC:TermGenie]
-is_a: GO:0016482 ! cytosolic transport
 is_a: GO:0032253 ! dense core granule localization
+is_a: GO:0046907 ! intracellular transport
 is_a: GO:0051650 ! establishment of vesicle localization
+relationship: occurs_in GO:0005829 ! cytosol
 created_by: pr
 creation_date: 2013-02-19T13:00:52Z
 
@@ -542595,9 +543120,10 @@
 
 [Term]
 id: GO:1902145
-name: regulation of response to cell cycle checkpoint signaling
+name: obsolete regulation of response to cell cycle checkpoint signaling
 namespace: biological_process
-def: "Any process that modulates the frequency, rate or extent of response to cell cycle checkpoint signaling." [GOC:mtg_cell_cycle, GOC:TermGenie]
+def: "OBSOLETE. Any process that modulates the frequency, rate or extent of response to cell cycle checkpoint signaling." [GOC:mtg_cell_cycle, GOC:TermGenie]
+comment: The reason for obsoletion is that this term was added in error: regulation of the response to checkpoint signaling is not distinct from regulation of the checkpoint itself or of the downstream processes (e.g. DNA repair).
 synonym: "regulation of cell cycle checkpoint effector process" EXACT [GOC:TermGenie]
 synonym: "regulation of G1/S transition checkpoint effector process" RELATED [GOC:TermGenie]
 synonym: "regulation of G2/M transition checkpoint effector process" RELATED [GOC:TermGenie]
@@ -542606,19 +543132,17 @@
 synonym: "regulation of response to signal involved in cell cycle checkpoint" EXACT [GOC:TermGenie]
 synonym: "regulation of response to signal involved in G1/S transition checkpoint" RELATED [GOC:TermGenie]
 synonym: "regulation of response to signal involved in G2/M transition checkpoint" RELATED [GOC:TermGenie]
-is_a: GO:0002831 ! regulation of response to biotic stimulus
-is_a: GO:0050794 ! regulation of cellular process
-intersection_of: GO:0065007 ! biological regulation
-intersection_of: regulates GO:0072396 ! response to cell cycle checkpoint signaling
-relationship: regulates GO:0072396 ! response to cell cycle checkpoint signaling
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/31909" xsd:anyURI
+is_obsolete: true
 created_by: jl
 creation_date: 2013-05-21T15:43:40Z
 
 [Term]
 id: GO:1902146
-name: positive regulation of response to cell cycle checkpoint signaling
+name: obsolete positive regulation of response to cell cycle checkpoint signaling
 namespace: biological_process
-def: "Any process that activates or increases the frequency, rate or extent of response to cell cycle checkpoint signaling." [GOC:mtg_cell_cycle, GOC:TermGenie]
+def: "OBSOLETE. Any process that activates or increases the frequency, rate or extent of response to cell cycle checkpoint signaling." [GOC:mtg_cell_cycle, GOC:TermGenie]
+comment: The reason for obsoletion is that this term was added in error: regulation of the response to checkpoint signaling is not distinct from regulation of the checkpoint itself or of the downstream processes (e.g. DNA repair).
 synonym: "activation of cell cycle checkpoint effector process" EXACT [GOC:TermGenie]
 synonym: "activation of G1/S transition checkpoint effector process" RELATED [GOC:TermGenie]
 synonym: "activation of G2/M transition checkpoint effector process" RELATED [GOC:TermGenie]
@@ -542663,36 +543187,32 @@
 synonym: "upregulation of response to signal involved in cell cycle checkpoint" EXACT [GOC:TermGenie]
 synonym: "upregulation of response to signal involved in G1/S transition checkpoint" RELATED [GOC:TermGenie]
 synonym: "upregulation of response to signal involved in G2/M transition checkpoint" RELATED [GOC:TermGenie]
-is_a: GO:0002833 ! positive regulation of response to biotic stimulus
-is_a: GO:0048522 ! positive regulation of cellular process
-is_a: GO:1902145 ! regulation of response to cell cycle checkpoint signaling
-intersection_of: GO:0065007 ! biological regulation
-intersection_of: positively_regulates GO:0072396 ! response to cell cycle checkpoint signaling
-relationship: positively_regulates GO:0072396 ! response to cell cycle checkpoint signaling
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/31909" xsd:anyURI
+is_obsolete: true
 created_by: jl
 creation_date: 2013-05-21T15:43:45Z
 
 [Term]
 id: GO:1902147
-name: regulation of response to cytokinesis checkpoint signaling
+name: obsolete regulation of response to cytokinesis checkpoint signaling
 namespace: biological_process
 alt_id: GO:1902149
-def: "Any process that modulates the frequency, rate or extent of response to cytokinesis checkpoint signaling." [GOC:mtg_cell_cycle, GOC:TermGenie]
+def: "OBSOLETE. Any process that modulates the frequency, rate or extent of response to cytokinesis checkpoint signaling." [GOC:mtg_cell_cycle, GOC:TermGenie]
+comment: The reason for obsoletion is that this term was added in error: regulation of the response to checkpoint signaling is not distinct from regulation of the checkpoint itself or of the downstream processes (e.g. DNA repair).
 synonym: "regulation of cytokinesis checkpoint effector process" EXACT [GOC:TermGenie]
 synonym: "regulation of response to signal involved in cytokinesis checkpoint" EXACT [GOC:TermGenie]
-is_a: GO:1902145 ! regulation of response to cell cycle checkpoint signaling
-intersection_of: GO:0065007 ! biological regulation
-intersection_of: regulates GO:0072399 ! response to cytokinesis checkpoint signaling
-relationship: regulates GO:0072399 ! response to cytokinesis checkpoint signaling
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/31909" xsd:anyURI
+is_obsolete: true
 created_by: jl
 creation_date: 2013-05-21T15:43:53Z
 
 [Term]
 id: GO:1902148
-name: positive regulation of response to cytokinesis checkpoint signaling
+name: obsolete positive regulation of response to cytokinesis checkpoint signaling
 namespace: biological_process
 alt_id: GO:1902150
-def: "Any process that activates or increases the frequency, rate or extent of response to cytokinesis checkpoint signaling." [GOC:mtg_cell_cycle, GOC:TermGenie]
+def: "OBSOLETE. Any process that activates or increases the frequency, rate or extent of response to cytokinesis checkpoint signaling." [GOC:mtg_cell_cycle, GOC:TermGenie]
+comment: The reason for obsoletion is that this term was added in error: regulation of the response to checkpoint signaling is not distinct from regulation of the checkpoint itself or of the downstream processes (e.g. DNA repair).
 synonym: "activation of cytokinesis checkpoint effector process" EXACT [GOC:TermGenie]
 synonym: "activation of response to cytokinesis checkpoint signaling" NARROW [GOC:TermGenie]
 synonym: "activation of response to signal involved in cytokinesis checkpoint" EXACT [GOC:TermGenie]
@@ -542707,33 +543227,32 @@
 synonym: "upregulation of cytokinesis checkpoint effector process" EXACT [GOC:TermGenie]
 synonym: "upregulation of response to cytokinesis checkpoint signaling" EXACT [GOC:TermGenie]
 synonym: "upregulation of response to signal involved in cytokinesis checkpoint" EXACT [GOC:TermGenie]
-is_a: GO:1902146 ! positive regulation of response to cell cycle checkpoint signaling
-is_a: GO:1902147 ! regulation of response to cytokinesis checkpoint signaling
-intersection_of: GO:0065007 ! biological regulation
-intersection_of: positively_regulates GO:0072399 ! response to cytokinesis checkpoint signaling
-relationship: positively_regulates GO:0072399 ! response to cytokinesis checkpoint signaling
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/31909" xsd:anyURI
+is_obsolete: true
 created_by: jl
 creation_date: 2013-05-21T15:43:58Z
 
 [Term]
 id: GO:1902151
-name: regulation of response to DNA integrity checkpoint signaling
+name: obsolete regulation of response to DNA integrity checkpoint signaling
 namespace: biological_process
-def: "Any process that modulates the frequency, rate or extent of response to DNA integrity checkpoint signaling." [GOC:mtg_cell_cycle, GOC:TermGenie]
+def: "OBSOLETE. Any process that modulates the frequency, rate or extent of response to DNA integrity checkpoint signaling." [GOC:mtg_cell_cycle, GOC:TermGenie]
+comment: The reason for obsoletion is that this term was added in error: regulation of the response to checkpoint signaling is not distinct from regulation of the checkpoint itself or of the downstream processes (e.g. DNA repair).
 synonym: "regulation of DNA integrity checkpoint effector process" EXACT [GOC:TermGenie]
 synonym: "regulation of response to signal involved in DNA integrity checkpoint" EXACT [GOC:TermGenie]
-is_a: GO:1902145 ! regulation of response to cell cycle checkpoint signaling
-intersection_of: GO:0065007 ! biological regulation
-intersection_of: regulates GO:0072402 ! response to DNA integrity checkpoint signaling
-relationship: regulates GO:0072402 ! response to DNA integrity checkpoint signaling
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/31909" xsd:anyURI
+is_obsolete: true
+consider: GO:0006282
+consider: GO:2000001
 created_by: jl
 creation_date: 2013-05-21T15:44:26Z
 
 [Term]
 id: GO:1902152
-name: positive regulation of response to DNA integrity checkpoint signaling
+name: obsolete positive regulation of response to DNA integrity checkpoint signaling
 namespace: biological_process
-def: "Any process that activates or increases the frequency, rate or extent of response to DNA integrity checkpoint signaling." [GOC:mtg_cell_cycle, GOC:TermGenie]
+def: "OBSOLETE. Any process that activates or increases the frequency, rate or extent of response to DNA integrity checkpoint signaling." [GOC:mtg_cell_cycle, GOC:TermGenie]
+comment: The reason for obsoletion is that this term was added in error: regulation of the response to checkpoint signaling is not distinct from regulation of the checkpoint itself or of the downstream processes (e.g. DNA repair).
 synonym: "activation of DNA integrity checkpoint effector process" EXACT [GOC:TermGenie]
 synonym: "activation of response to DNA integrity checkpoint signaling" NARROW [GOC:TermGenie]
 synonym: "activation of response to signal involved in DNA integrity checkpoint" EXACT [GOC:TermGenie]
@@ -542748,33 +543267,34 @@
 synonym: "upregulation of DNA integrity checkpoint effector process" EXACT [GOC:TermGenie]
 synonym: "upregulation of response to DNA integrity checkpoint signaling" EXACT [GOC:TermGenie]
 synonym: "upregulation of response to signal involved in DNA integrity checkpoint" EXACT [GOC:TermGenie]
-is_a: GO:1902146 ! positive regulation of response to cell cycle checkpoint signaling
-is_a: GO:1902151 ! regulation of response to DNA integrity checkpoint signaling
-intersection_of: GO:0065007 ! biological regulation
-intersection_of: positively_regulates GO:0072402 ! response to DNA integrity checkpoint signaling
-relationship: positively_regulates GO:0072402 ! response to DNA integrity checkpoint signaling
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/31909" xsd:anyURI
+is_obsolete: true
+consider: GO:0045739
+consider: GO:2000003
 created_by: jl
 creation_date: 2013-05-21T15:44:31Z
 
 [Term]
 id: GO:1902153
-name: regulation of response to DNA damage checkpoint signaling
+name: obsolete regulation of response to DNA damage checkpoint signaling
 namespace: biological_process
-def: "Any process that modulates the frequency, rate or extent of response to DNA damage checkpoint signaling." [GOC:mtg_cell_cycle, GOC:TermGenie]
+def: "OBSOLETE. Any process that modulates the frequency, rate or extent of response to DNA damage checkpoint signaling." [GOC:mtg_cell_cycle, GOC:TermGenie]
+comment: The reason for obsoletion is that this term was added in error: regulation of the response to checkpoint signaling is not distinct from regulation of the checkpoint itself or of the downstream processes (e.g. DNA repair).
 synonym: "regulation of DNA damage checkpoint effector process" EXACT [GOC:TermGenie]
 synonym: "regulation of response to signal involved in DNA damage checkpoint" EXACT [GOC:TermGenie]
-is_a: GO:1902151 ! regulation of response to DNA integrity checkpoint signaling
-intersection_of: GO:0065007 ! biological regulation
-intersection_of: regulates GO:0072423 ! response to DNA damage checkpoint signaling
-relationship: regulates GO:0072423 ! response to DNA damage checkpoint signaling
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/31909" xsd:anyURI
+is_obsolete: true
+consider: GO:0006282
+consider: GO:2000001
 created_by: jl
 creation_date: 2013-05-21T15:44:39Z
 
 [Term]
 id: GO:1902154
-name: positive regulation of response to DNA damage checkpoint signaling
+name: obsolete positive regulation of response to DNA damage checkpoint signaling
 namespace: biological_process
-def: "Any process that activates or increases the frequency, rate or extent of response to DNA damage checkpoint signaling." [GOC:mtg_cell_cycle, GOC:TermGenie]
+def: "OBSOLETE. Any process that activates or increases the frequency, rate or extent of response to DNA damage checkpoint signaling." [GOC:mtg_cell_cycle, GOC:TermGenie]
+comment: The reason for obsoletion is that this term was added in error: regulation of the response to checkpoint signaling is not distinct from regulation of the checkpoint itself or of the downstream processes (e.g. DNA repair).
 synonym: "activation of DNA damage checkpoint effector process" EXACT [GOC:TermGenie]
 synonym: "activation of response to DNA damage checkpoint signaling" NARROW [GOC:TermGenie]
 synonym: "activation of response to signal involved in DNA damage checkpoint" EXACT [GOC:TermGenie]
@@ -542789,34 +543309,35 @@
 synonym: "upregulation of DNA damage checkpoint effector process" EXACT [GOC:TermGenie]
 synonym: "upregulation of response to DNA damage checkpoint signaling" EXACT [GOC:TermGenie]
 synonym: "upregulation of response to signal involved in DNA damage checkpoint" EXACT [GOC:TermGenie]
-is_a: GO:1902152 ! positive regulation of response to DNA integrity checkpoint signaling
-is_a: GO:1902153 ! regulation of response to DNA damage checkpoint signaling
-intersection_of: GO:0065007 ! biological regulation
-intersection_of: positively_regulates GO:0072423 ! response to DNA damage checkpoint signaling
-relationship: positively_regulates GO:0072423 ! response to DNA damage checkpoint signaling
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/31909" xsd:anyURI
+is_obsolete: true
+consider: GO:0045739
+consider: GO:2000003
 created_by: jl
 creation_date: 2013-05-21T15:44:44Z
 
 [Term]
 id: GO:1902155
-name: regulation of response to G1 DNA damage checkpoint signaling
+name: obsolete regulation of response to G1 DNA damage checkpoint signaling
 namespace: biological_process
-def: "Any process that modulates the frequency, rate or extent of response to G1 DNA damage checkpoint signaling." [GOC:mtg_cell_cycle, GOC:TermGenie]
+def: "OBSOLETE. Any process that modulates the frequency, rate or extent of response to G1 DNA damage checkpoint signaling." [GOC:mtg_cell_cycle, GOC:TermGenie]
+comment: The reason for obsoletion is that this term was added in error: regulation of the response to checkpoint signaling is not distinct from regulation of the checkpoint itself or of the downstream processes (e.g. DNA repair).
 synonym: "regulation of mitotic cell cycle G1/S transition DNA damage checkpoint effector process" EXACT [GOC:TermGenie]
 synonym: "regulation of response to mitotic cell cycle G1/S transition DNA damage checkpoint signaling" EXACT [GOC:TermGenie]
 synonym: "regulation of response to signal involved in mitotic cell cycle G1/S transition DNA damage checkpoint" EXACT [GOC:TermGenie]
-is_a: GO:1902153 ! regulation of response to DNA damage checkpoint signaling
-intersection_of: GO:0065007 ! biological regulation
-intersection_of: regulates GO:0072432 ! response to G1 DNA damage checkpoint signaling
-relationship: regulates GO:0072432 ! response to G1 DNA damage checkpoint signaling
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/31909" xsd:anyURI
+is_obsolete: true
+consider: GO:0006282
+consider: GO:2000001
 created_by: jl
 creation_date: 2013-05-21T15:44:53Z
 
 [Term]
 id: GO:1902156
-name: positive regulation of response to G1 DNA damage checkpoint signaling
+name: obsolete positive regulation of response to G1 DNA damage checkpoint signaling
 namespace: biological_process
-def: "Any process that activates or increases the frequency, rate or extent of response to G1 DNA damage checkpoint signaling." [GOC:mtg_cell_cycle, GOC:TermGenie]
+def: "OBSOLETE. Any process that activates or increases the frequency, rate or extent of response to G1 DNA damage checkpoint signaling." [GOC:mtg_cell_cycle, GOC:TermGenie]
+comment: The reason for obsoletion is that this term was added in error: regulation of the response to checkpoint signaling is not distinct from regulation of the checkpoint itself or of the downstream processes (e.g. DNA repair).
 synonym: "activation of mitotic cell cycle G1/S transition DNA damage checkpoint effector process" EXACT [GOC:TermGenie]
 synonym: "activation of response to G1 DNA damage checkpoint signaling" NARROW [GOC:TermGenie]
 synonym: "activation of response to mitotic cell cycle G1/S transition DNA damage checkpoint signaling" EXACT [GOC:TermGenie]
@@ -542836,33 +543357,34 @@
 synonym: "upregulation of response to G1 DNA damage checkpoint signaling" EXACT [GOC:TermGenie]
 synonym: "upregulation of response to mitotic cell cycle G1/S transition DNA damage checkpoint signaling" EXACT [GOC:TermGenie]
 synonym: "upregulation of response to signal involved in mitotic cell cycle G1/S transition DNA damage checkpoint" EXACT [GOC:TermGenie]
-is_a: GO:1902154 ! positive regulation of response to DNA damage checkpoint signaling
-is_a: GO:1902155 ! regulation of response to G1 DNA damage checkpoint signaling
-intersection_of: GO:0065007 ! biological regulation
-intersection_of: positively_regulates GO:0072432 ! response to G1 DNA damage checkpoint signaling
-relationship: positively_regulates GO:0072432 ! response to G1 DNA damage checkpoint signaling
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/31909" xsd:anyURI
+is_obsolete: true
+consider: GO:0045739
+consider: GO:2000003
 created_by: jl
 creation_date: 2013-05-21T15:44:58Z
 
 [Term]
 id: GO:1902157
-name: regulation of response to G2 DNA damage checkpoint signaling
+name: obsolete regulation of response to G2 DNA damage checkpoint signaling
 namespace: biological_process
-def: "Any process that modulates the frequency, rate or extent of response to G2 DNA damage checkpoint signaling." [GOC:mtg_cell_cycle, GOC:TermGenie]
+def: "OBSOLETE. Any process that modulates the frequency, rate or extent of response to G2 DNA damage checkpoint signaling." [GOC:mtg_cell_cycle, GOC:TermGenie]
+comment: The reason for obsoletion is that this term was added in error: regulation of the response to checkpoint signaling is not distinct from regulation of the checkpoint itself or of the downstream processes (e.g. DNA repair).
 synonym: "regulation of G2/M transition DNA damage checkpoint effector process" EXACT [GOC:TermGenie]
 synonym: "regulation of response to signal involved in G2/M transition DNA damage checkpoint" EXACT [GOC:TermGenie]
-is_a: GO:1902153 ! regulation of response to DNA damage checkpoint signaling
-intersection_of: GO:0065007 ! biological regulation
-intersection_of: regulates GO:0072426 ! response to G2 DNA damage checkpoint signaling
-relationship: regulates GO:0072426 ! response to G2 DNA damage checkpoint signaling
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/31909" xsd:anyURI
+is_obsolete: true
+consider: GO:0006282
+consider: GO:2000001
 created_by: jl
 creation_date: 2013-05-21T15:45:06Z
 
 [Term]
 id: GO:1902158
-name: positive regulation of response to G2 DNA damage checkpoint signaling
+name: obsolete positive regulation of response to G2 DNA damage checkpoint signaling
 namespace: biological_process
-def: "Any process that activates or increases the frequency, rate or extent of response to G2 DNA damage checkpoint signaling." [GOC:mtg_cell_cycle, GOC:TermGenie]
+def: "OBSOLETE. Any process that activates or increases the frequency, rate or extent of response to G2 DNA damage checkpoint signaling." [GOC:mtg_cell_cycle, GOC:TermGenie]
+comment: The reason for obsoletion is that this term was added in error: regulation of the response to checkpoint signaling is not distinct from regulation of the checkpoint itself or of the downstream processes (e.g. DNA repair).
 synonym: "activation of G2/M transition DNA damage checkpoint effector process" EXACT [GOC:TermGenie]
 synonym: "activation of response to G2 DNA damage checkpoint signaling" NARROW [GOC:TermGenie]
 synonym: "activation of response to signal involved in G2/M transition DNA damage checkpoint" EXACT [GOC:TermGenie]
@@ -542877,11 +543399,10 @@
 synonym: "upregulation of G2/M transition DNA damage checkpoint effector process" EXACT [GOC:TermGenie]
 synonym: "upregulation of response to G2 DNA damage checkpoint signaling" EXACT [GOC:TermGenie]
 synonym: "upregulation of response to signal involved in G2/M transition DNA damage checkpoint" EXACT [GOC:TermGenie]
-is_a: GO:1902154 ! positive regulation of response to DNA damage checkpoint signaling
-is_a: GO:1902157 ! regulation of response to G2 DNA damage checkpoint signaling
-intersection_of: GO:0065007 ! biological regulation
-intersection_of: positively_regulates GO:0072426 ! response to G2 DNA damage checkpoint signaling
-relationship: positively_regulates GO:0072426 ! response to G2 DNA damage checkpoint signaling
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/31909" xsd:anyURI
+is_obsolete: true
+consider: GO:0045739
+consider: GO:2000003
 created_by: jl
 creation_date: 2013-05-21T15:45:10Z
 
@@ -543871,7 +544392,7 @@
 id: GO:1902213
 name: positive regulation of prolactin signaling pathway
 namespace: biological_process
-def: "Any process that activates or increases the frequency, rate or extent of prolactin signaling pathway." [GOC:TermGenie, PMID:11773439]
+def: "Any process that activates or increases the frequency, rate or extent of prolactin signaling pathway." [GOC:TermGenie]
 synonym: "activation of PRL signaling pathway" NARROW [GOC:TermGenie]
 synonym: "activation of prolactin signaling pathway" NARROW [GOC:TermGenie]
 synonym: "activation of prolactin-mediated signaling pathway" NARROW [GOC:TermGenie]
@@ -543891,6 +544412,7 @@
 intersection_of: GO:0065007 ! biological regulation
 intersection_of: positively_regulates GO:0038161 ! prolactin signaling pathway
 relationship: positively_regulates GO:0038161 ! prolactin signaling pathway
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33136" xsd:anyURI
 created_by: lb
 creation_date: 2013-06-12T10:10:18Z
 
@@ -547198,13 +547720,14 @@
 id: GO:1902408
 name: mitotic cytokinesis, division site positioning
 namespace: biological_process
-def: "The process in which a contractile ring is positioned in a specific location during the mitotic cell cycle. This process is critical for both for both symmetric and asymmetric cell divisions." [PMID:26553932, PMID:28162898]
+def: "The process in which a contractile ring is positioned in a specific location during the mitotic cell cycle. This process is critical for both symmetric and asymmetric cell divisions." [PMID:28162898]
 synonym: "mitotic cytokinesis, site selection" EXACT []
 is_a: GO:0007105 ! cytokinesis, division site positioning
 is_a: GO:1902410 ! mitotic cytokinetic process
 intersection_of: GO:0007105 ! cytokinesis, division site positioning
 intersection_of: part_of GO:0000278 ! mitotic cell cycle
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/25071" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33136" xsd:anyURI
 created_by: jl
 creation_date: 2013-09-12T12:29:13Z
 
@@ -550227,12 +550750,14 @@
 
 [Term]
 id: GO:1902616
-name: O-acyl-L-carnitine transmembrane transport
+name: O-acyl-(R)-carnitine transmembrane transport
 namespace: biological_process
-def: "The process in which O-acyl-L-carnitine is transported across a membrane." [GO_REF:0000069, GOC:pr, GOC:TermGenie]
+def: "The process in which O-acyl-(R)-carnitine is transported across a membrane." [GO_REF:0000069, GOC:pr, GOC:TermGenie]
+synonym: "O-acyl-L-carnitine transmembrane transport" EXACT []
 synonym: "O-acylcarnitine transmembrane transport" EXACT []
 is_a: GO:0015697 ! quaternary ammonium group transport
 is_a: GO:0055085 ! transmembrane transport
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33059" xsd:anyURI
 created_by: pr
 creation_date: 2014-01-10T11:07:30Z
 
@@ -564564,47 +565089,43 @@
 
 [Term]
 id: GO:1903344
-name: regulation of protein polyglycylation
+name: obsolete regulation of protein polyglycylation
 namespace: biological_process
-def: "Any process that modulates the frequency, rate or extent of protein polyglycylation." [GO_REF:0000058, GOC:sart, GOC:TermGenie]
-is_a: GO:0031399 ! regulation of protein modification process
-intersection_of: GO:0065007 ! biological regulation
-intersection_of: regulates GO:0018094 ! protein polyglycylation
-relationship: regulates GO:0018094 ! protein polyglycylation
+def: "OBSOLETE. Any process that modulates the frequency, rate or extent of protein polyglycylation." [GO_REF:0000058, GOC:sart, GOC:TermGenie]
+comment: The reason for obsoletion is that this term represents a single-step reaction, which is a molecular function rather than a biological process.
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33078" xsd:anyURI
+is_obsolete: true
 created_by: sart
 creation_date: 2014-08-19T09:32:08Z
 
 [Term]
 id: GO:1903345
-name: negative regulation of protein polyglycylation
+name: obsolete negative regulation of protein polyglycylation
 namespace: biological_process
-def: "Any process that stops, prevents or reduces the frequency, rate or extent of protein polyglycylation." [GO_REF:0000058, GOC:sart, GOC:TermGenie]
+def: "OBSOLETE. Any process that stops, prevents or reduces the frequency, rate or extent of protein polyglycylation." [GO_REF:0000058, GOC:sart, GOC:TermGenie]
+comment: The reason for obsoletion is that this term represents a single-step reaction, which is a molecular function rather than a biological process.
 synonym: "down regulation of protein polyglycylation" EXACT [GOC:TermGenie]
 synonym: "down-regulation of protein polyglycylation" EXACT [GOC:TermGenie]
 synonym: "downregulation of protein polyglycylation" EXACT [GOC:TermGenie]
 synonym: "inhibition of protein polyglycylation" NARROW [GOC:TermGenie]
-is_a: GO:0031400 ! negative regulation of protein modification process
-is_a: GO:1903344 ! regulation of protein polyglycylation
-intersection_of: GO:0065007 ! biological regulation
-intersection_of: negatively_regulates GO:0018094 ! protein polyglycylation
-relationship: negatively_regulates GO:0018094 ! protein polyglycylation
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33078" xsd:anyURI
+is_obsolete: true
 created_by: sart
 creation_date: 2014-08-19T09:32:16Z
 
 [Term]
 id: GO:1903346
-name: positive regulation of protein polyglycylation
+name: obsolete positive regulation of protein polyglycylation
 namespace: biological_process
-def: "Any process that activates or increases the frequency, rate or extent of protein polyglycylation." [GO_REF:0000058, GOC:sart, GOC:TermGenie, PMID:21298005]
+def: "OBSOLETE. Any process that activates or increases the frequency, rate or extent of protein polyglycylation." [GO_REF:0000058, GOC:sart, GOC:TermGenie, PMID:21298005]
+comment: The reason for obsoletion is that this term represents a single-step reaction, which is a molecular function rather than a biological process.
 synonym: "activation of protein polyglycylation" NARROW [GOC:TermGenie]
 synonym: "up regulation of protein polyglycylation" EXACT [GOC:TermGenie]
 synonym: "up-regulation of protein polyglycylation" EXACT [GOC:TermGenie]
 synonym: "upregulation of protein polyglycylation" EXACT [GOC:TermGenie]
-is_a: GO:0031401 ! positive regulation of protein modification process
-is_a: GO:1903344 ! regulation of protein polyglycylation
-intersection_of: GO:0065007 ! biological regulation
-intersection_of: positively_regulates GO:0018094 ! protein polyglycylation
-relationship: positively_regulates GO:0018094 ! protein polyglycylation
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33078" xsd:anyURI
+is_obsolete: true
+consider: GO:0070735
 created_by: sart
 creation_date: 2014-08-19T09:32:24Z
 
@@ -575578,10 +576099,10 @@
 
 [Term]
 id: GO:1903912
-name: negative regulation of endoplasmic reticulum stress-induced eIF2 alpha phosphorylation
+name: obsolete negative regulation of endoplasmic reticulum stress-induced eIF2 alpha phosphorylation
 namespace: biological_process
-def: "Any process that stops, prevents or reduces the frequency, rate or extent of endoplasmic reticulum stress-induced eiF2alpha phosphorylation." [GO_REF:0000058, GOC:bf, GOC:PARL, GOC:TermGenie, PMID:16835242]
-subset: gocheck_obsoletion_candidate
+def: "OBSOLETE. Any process that stops, prevents or reduces the frequency, rate or extent of endoplasmic reticulum stress-induced eiF2alpha phosphorylation." [GO_REF:0000058, GOC:bf, GOC:PARL, GOC:TermGenie, PMID:16835242]
+comment: The reason for obsoletion is that this term represents a molecular function.
 synonym: "down regulation of eiF2alpha phosphorylation in response to endoplasmic reticulum stress" EXACT [GOC:TermGenie]
 synonym: "down regulation of eiF2alpha phosphorylation in response to ER stress" EXACT [GOC:TermGenie]
 synonym: "down regulation of regulation of translation initiation by eiF2alpha phosphorylation in response to endoplasmic reticulum stress" EXACT [GOC:TermGenie]
@@ -575598,12 +576119,10 @@
 synonym: "negative regulation of eiF2alpha phosphorylation in response to ER stress" EXACT [GOC:TermGenie]
 synonym: "negative regulation of ER stress-induced eIF2 alpha phosphorylation" EXACT [GOC:bf]
 synonym: "negative regulation of regulation of translation initiation by eiF2alpha phosphorylation in response to endoplasmic reticulum stress" EXACT [GOC:TermGenie]
-is_a: GO:0001933 ! negative regulation of protein phosphorylation
-is_a: GO:0006446 ! regulation of translational initiation
-intersection_of: GO:0065007 ! biological regulation
-intersection_of: negatively_regulates GO:0036492 ! eiF2alpha phosphorylation in response to endoplasmic reticulum stress
-relationship: negatively_regulates GO:0036492 ! eiF2alpha phosphorylation in response to endoplasmic reticulum stress
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/28278" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32615" xsd:anyURI
+is_obsolete: true
+replaced_by: GO:1903898
 created_by: bf
 creation_date: 2015-02-09T10:58:55Z
 
@@ -578225,7 +578744,7 @@
 comment: This term was obsoleted because it is a pre-composed term that should be captured as a GO-CAM model.
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/31254" xsd:anyURI
 is_obsolete: true
-consider: GO:0071211
+consider: GO:0006914
 created_by: pad
 creation_date: 2015-03-17T13:54:16Z
 
@@ -578241,7 +578760,7 @@
 synonym: "inhibition of protein targeting to vacuole involved in autophagy" NARROW [GOC:TermGenie]
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/31254" xsd:anyURI
 is_obsolete: true
-consider: GO:0071211
+consider: GO:0006914
 created_by: pad
 creation_date: 2015-03-17T13:54:22Z
 
@@ -578257,7 +578776,7 @@
 synonym: "upregulation of protein targeting to vacuole involved in autophagy" EXACT [GOC:TermGenie]
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/31254" xsd:anyURI
 is_obsolete: true
-consider: GO:0071211
+consider: GO:0006914
 created_by: pad
 creation_date: 2015-03-17T13:54:27Z
 
@@ -579308,13 +579827,13 @@
 
 [Term]
 id: GO:1904103
-name: regulation of convergent extension involved in gastrulation
+name: obsolete regulation of convergent extension involved in gastrulation
 namespace: biological_process
-def: "Any process that modulates the frequency, rate or extent of convergent extension involved in gastrulation." [GO_REF:0000058, GOC:dph, GOC:TermGenie, PMID:24892953]
-is_a: GO:1905330 ! regulation of morphogenesis of an epithelium
-intersection_of: GO:0065007 ! biological regulation
-intersection_of: regulates GO:0060027 ! convergent extension involved in gastrulation
-relationship: regulates GO:0060027 ! convergent extension involved in gastrulation
+def: "OBSOLETE. Any process that modulates the frequency, rate or extent of convergent extension involved in gastrulation." [GO_REF:0000058, GOC:dph, GOC:TermGenie, PMID:24892953]
+comment: The reason for obsoletion is that these terms are pre-composed and should be captured using GO-CAM or annotation extensions.
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32986" xsd:anyURI
+is_obsolete: true
+consider: GO:0060026
 created_by: dph
 creation_date: 2015-04-01T11:17:05Z
 
@@ -579335,18 +579854,17 @@
 
 [Term]
 id: GO:1904105
-name: positive regulation of convergent extension involved in gastrulation
+name: obsolete positive regulation of convergent extension involved in gastrulation
 namespace: biological_process
-def: "Any process that activates or increases the frequency, rate or extent of convergent extension involved in gastrulation." [GO_REF:0000058, GOC:dph, GOC:TermGenie, PMID:24892953]
+def: "OBSOLETE. Any process that activates or increases the frequency, rate or extent of convergent extension involved in gastrulation." [GO_REF:0000058, GOC:dph, GOC:TermGenie, PMID:24892953]
+comment: The reason for obsoletion is that these terms are pre-composed and should be captured using GO-CAM or annotation extensions.
 synonym: "activation of convergent extension involved in gastrulation" NARROW [GOC:TermGenie]
 synonym: "up regulation of convergent extension involved in gastrulation" EXACT [GOC:TermGenie]
 synonym: "up-regulation of convergent extension involved in gastrulation" EXACT [GOC:TermGenie]
 synonym: "upregulation of convergent extension involved in gastrulation" EXACT [GOC:TermGenie]
-is_a: GO:1904103 ! regulation of convergent extension involved in gastrulation
-is_a: GO:1905332 ! positive regulation of morphogenesis of an epithelium
-intersection_of: GO:0065007 ! biological regulation
-intersection_of: positively_regulates GO:0060027 ! convergent extension involved in gastrulation
-relationship: positively_regulates GO:0060027 ! convergent extension involved in gastrulation
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32986" xsd:anyURI
+is_obsolete: true
+consider: GO:0060026
 created_by: dph
 creation_date: 2015-04-01T11:17:18Z
 
@@ -579662,14 +580180,14 @@
 
 [Term]
 id: GO:1904126
-name: convergent extension involved in notochord morphogenesis
+name: obsolete convergent extension involved in notochord morphogenesis
 namespace: biological_process
-def: "Any convergent extension that is involved in notochord morphogenesis." [GO_REF:0000060, GOC:dph, GOC:TermGenie, PMID:24892953]
-is_a: GO:0060027 ! convergent extension involved in gastrulation
-is_a: GO:0060029 ! convergent extension involved in organogenesis
-intersection_of: GO:0060026 ! convergent extension
-intersection_of: part_of GO:0048570 ! notochord morphogenesis
-relationship: part_of GO:0048570 ! notochord morphogenesis
+def: "OBSOLETE. Any convergent extension that is involved in notochord morphogenesis." [GO_REF:0000060, GOC:dph, GOC:TermGenie, PMID:24892953]
+comment: The reason for obsoletion is that these terms are pre-composed and should be captured using GO-CAM or annotation extensions.
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32986" xsd:anyURI
+is_obsolete: true
+consider: GO:0048570
+consider: GO:0060026
 created_by: dph
 creation_date: 2015-04-10T21:12:57Z
 
@@ -579681,7 +580199,7 @@
 comment: This term was obsoleted because it is a pre-composed term that should be captured as a GO-CAM model.
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/31254" xsd:anyURI
 is_obsolete: true
-consider: GO:0090246
+consider: GO:0060026
 created_by: dph
 creation_date: 2015-04-10T21:13:04Z
 
@@ -579697,7 +580215,7 @@
 synonym: "inhibition of convergent extension involved in somitogenesis" NARROW [GOC:TermGenie]
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/31254" xsd:anyURI
 is_obsolete: true
-consider: GO:0090246
+consider: GO:0060026
 created_by: dph
 creation_date: 2015-04-10T21:13:10Z
 
@@ -579713,7 +580231,7 @@
 synonym: "upregulation of convergent extension involved in somitogenesis" EXACT [GOC:TermGenie]
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/31254" xsd:anyURI
 is_obsolete: true
-consider: GO:0090246
+consider: GO:0060026
 created_by: dph
 creation_date: 2015-04-10T21:13:15Z
 
@@ -579725,7 +580243,7 @@
 comment: This term was obsoleted because it is a pre-composed term that should be captured as a GO-CAM model.
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/31254" xsd:anyURI
 is_obsolete: true
-consider: GO:0022007
+consider: GO:0060026
 created_by: dph
 creation_date: 2015-04-10T21:13:21Z
 
@@ -579741,7 +580259,7 @@
 synonym: "inhibition of convergent extension involved in neural plate elongation" NARROW [GOC:TermGenie]
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/31254" xsd:anyURI
 is_obsolete: true
-consider: GO:0022007
+consider: GO:0060026
 created_by: dph
 creation_date: 2015-04-10T21:13:27Z
 
@@ -579757,7 +580275,7 @@
 synonym: "upregulation of convergent extension involved in neural plate elongation" EXACT [GOC:TermGenie]
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/31254" xsd:anyURI
 is_obsolete: true
-consider: GO:0022007
+consider: GO:0060026
 created_by: dph
 creation_date: 2015-04-10T21:13:33Z
 
@@ -579813,7 +580331,7 @@
 comment: This term was obsoleted because it is a pre-composed term that should be captured as a GO-CAM model.
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/31254" xsd:anyURI
 is_obsolete: true
-consider: GO:1904126
+consider: GO:0060026
 created_by: dph
 creation_date: 2015-04-10T21:21:30Z
 
@@ -579829,7 +580347,7 @@
 synonym: "inhibition of convergent extension involved in notochord morphogenesis" NARROW [GOC:TermGenie]
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/31254" xsd:anyURI
 is_obsolete: true
-consider: GO:1904126
+consider: GO:0060026
 created_by: dph
 creation_date: 2015-04-10T21:21:36Z
 
@@ -579845,7 +580363,7 @@
 synonym: "upregulation of convergent extension involved in notochord morphogenesis" EXACT [GOC:TermGenie]
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/31254" xsd:anyURI
 is_obsolete: true
-consider: GO:1904126
+consider: GO:0060026
 created_by: dph
 creation_date: 2015-04-10T21:21:41Z
 
@@ -585052,9 +585570,10 @@
 
 [Term]
 id: GO:1904380
-name: endoplasmic reticulum mannose trimming
+name: obsolete endoplasmic reticulum mannose trimming
 namespace: biological_process
-def: "Any protein alpha-1,2-demannosylation that takes place in the endoplasmic reticulum quality control compartment (ERQC)." [GO_REF:0000062, GOC:bf, GOC:PARL, GOC:TermGenie, PMID:24519966]
+def: "OBSOLETE. Any protein alpha-1,2-demannosylation that takes place in the endoplasmic reticulum quality control compartment (ERQC)." [GO_REF:0000062, GOC:bf, GOC:PARL, GOC:TermGenie, PMID:24519966]
+comment: The reason for obsoletion is that the data can be accurately described using GO:0097466 ubiquitin-dependent glycoprotein ERAD pathway or GO:0006491 N-glycan processing, together with GO:0004571 mannosyl-oligosaccharide 1,2-alpha-mannosidase activity.
 synonym: "ER mannose trimming" EXACT [GOC:bf]
 synonym: "ER protein alpha-1,2-demannosylation" EXACT [GOC:bf]
 synonym: "glycoprotein mannose trimming in endoplasmic reticulum quality control compartment" RELATED [GOC:TermGenie]
@@ -585068,10 +585587,11 @@
 synonym: "protein alpha-1,2-demannosylation in ER-derived quality control compartment" RELATED [GOC:TermGenie]
 synonym: "protein alpha-1,2-demannosylation in ERQC" EXACT [GOC:TermGenie]
 xref: Reactome:R-HSA-901032 "ER Quality Control Compartment (ERQC)"
-is_a: GO:0036508 ! protein alpha-1,2-demannosylation
-intersection_of: GO:0036508 ! protein alpha-1,2-demannosylation
-intersection_of: occurs_in GO:0044322 ! endoplasmic reticulum quality control compartment
-relationship: occurs_in GO:0044322 ! endoplasmic reticulum quality control compartment
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32472" xsd:anyURI
+is_obsolete: true
+consider: GO:0004571
+consider: GO:0006491
+consider: GO:0097466
 created_by: bf
 creation_date: 2015-06-23T09:35:41Z
 
@@ -585098,10 +585618,10 @@
 
 [Term]
 id: GO:1904382
-name: mannose trimming involved in glycoprotein ERAD pathway
+name: obsolete mannose trimming involved in glycoprotein ERAD pathway
 namespace: biological_process
-def: "The removal of one or more alpha 1,2-linked mannose residues from a mannosylated protein that occurs as part of glycoprotein ER-associated glycoprotein degradation (gpERAD)." [GO_REF:0000060, GOC:bf, GOC:PARL, GOC:TermGenie, PMID:24519966]
-subset: gocheck_obsoletion_candidate
+def: "OBSOLETE. The removal of one or more alpha 1,2-linked mannose residues from a mannosylated protein that occurs as part of glycoprotein ER-associated glycoprotein degradation (gpERAD)." [GO_REF:0000060, GOC:bf, GOC:PARL, GOC:TermGenie, PMID:24519966]
+comment: The reason for obsoletion is that the data can be accurately described using GO:0097466 ubiquitin-dependent glycoprotein ERAD pathway or GO:0006491 N-glycan processing, together with GO:0004571 mannosyl-oligosaccharide 1,2-alpha-mannosidase activity. This term is pre-composed and should be represented as a GO-CAM model.
 synonym: "glycoprotein mannose trimming involved in ER-associated glycoprotein degradation" RELATED [GOC:TermGenie]
 synonym: "glycoprotein mannose trimming involved in glycoprotein ERAD" RELATED [GOC:TermGenie]
 synonym: "glycoprotein mannose trimming involved in glycoprotein ERAD pathway" RELATED [GOC:TermGenie]
@@ -585111,11 +585631,11 @@
 synonym: "protein alpha-1,2-demannosylation involved in glycoprotein ERAD" EXACT [GOC:TermGenie]
 synonym: "protein alpha-1,2-demannosylation involved in glycoprotein ERAD pathway" EXACT [GOC:bf]
 synonym: "protein alpha-1,2-demannosylation involved in gpERAD" EXACT [GOC:TermGenie]
-is_a: GO:0035977 ! protein deglycosylation involved in glycoprotein catabolic process
-is_a: GO:0036508 ! protein alpha-1,2-demannosylation
-intersection_of: GO:0036508 ! protein alpha-1,2-demannosylation
-intersection_of: part_of GO:0097466 ! ubiquitin-dependent glycoprotein ERAD pathway
-relationship: part_of GO:0097466 ! ubiquitin-dependent glycoprotein ERAD pathway
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32472" xsd:anyURI
+is_obsolete: true
+consider: GO:0004571
+consider: GO:0006491
+consider: GO:0097466
 created_by: bf
 creation_date: 2015-06-23T09:46:55Z
 
@@ -596842,7 +597362,7 @@
 synonym: "plastid to vacuolar carboxypeptidase Y vesicle-mediated transport" RELATED [GOC:TermGenie]
 is_a: GO:0007034 ! vacuolar transport
 is_a: GO:0016192 ! vesicle-mediated transport
-is_a: GO:0016482 ! cytosolic transport
+relationship: occurs_in GO:0005829 ! cytosol
 created_by: tb
 creation_date: 2016-02-10T00:14:48Z
 
@@ -610641,13 +611161,15 @@
 
 [Term]
 id: GO:1905635
-name: FACT complex assembly
+name: obsolete FACT complex assembly
 namespace: biological_process
-def: "The aggregation, arrangement and bonding together of a set of components to form a FACT complex." [GO_REF:0000079, GOC:TermGenie, PMID:20889714]
+def: "OBSOLETE. The aggregation, arrangement and bonding together of a set of components to form a FACT complex." [GO_REF:0000079, GOC:TermGenie, PMID:20889714]
+comment: The reason for obsoletion is that there is no evidence that this process exists.
 synonym: "Facilitates chromatin transcription complex assembly" EXACT [GOC:TermGenie]
 synonym: "Facilitates chromatin transcription complex formation" EXACT [GOC:TermGenie]
 synonym: "FACT complex formation" EXACT [GOC:TermGenie]
-is_a: GO:0065003 ! protein-containing complex assembly
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/31630" xsd:anyURI
+is_obsolete: true
 created_by: pga
 creation_date: 2016-11-02T15:06:03Z
 
@@ -610770,24 +611292,24 @@
 
 [Term]
 id: GO:1905644
-name: regulation of FACT complex assembly
+name: obsolete regulation of FACT complex assembly
 namespace: biological_process
-def: "Any process that modulates the frequency, rate or extent of FACT complex assembly." [GO_REF:0000058, GOC:TermGenie, PMID:20889714]
+def: "OBSOLETE. Any process that modulates the frequency, rate or extent of FACT complex assembly." [GO_REF:0000058, GOC:TermGenie, PMID:20889714]
+comment: The reason for obsoletion is that there is no evidence that this process exists.
 synonym: "regulation of Facilitates chromatin transcription complex assembly" EXACT [GOC:TermGenie]
 synonym: "regulation of Facilitates chromatin transcription complex formation" EXACT [GOC:TermGenie]
 synonym: "regulation of FACT complex formation" EXACT [GOC:TermGenie]
-is_a: GO:0043254 ! regulation of protein-containing complex assembly
-intersection_of: GO:0065007 ! biological regulation
-intersection_of: regulates GO:1905635 ! FACT complex assembly
-relationship: regulates GO:1905635 ! FACT complex assembly
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/31630" xsd:anyURI
+is_obsolete: true
 created_by: pga
 creation_date: 2016-11-07T09:14:06Z
 
 [Term]
 id: GO:1905645
-name: negative regulation of FACT complex assembly
+name: obsolete negative regulation of FACT complex assembly
 namespace: biological_process
-def: "Any process that stops, prevents or reduces the frequency, rate or extent of FACT complex assembly." [GO_REF:0000058, GOC:TermGenie, PMID:20889714]
+def: "OBSOLETE. Any process that stops, prevents or reduces the frequency, rate or extent of FACT complex assembly." [GO_REF:0000058, GOC:TermGenie, PMID:20889714]
+comment: The reason for obsoletion is that there is no evidence that this process exists.
 synonym: "down regulation of Facilitates chromatin transcription complex assembly" EXACT [GOC:TermGenie]
 synonym: "down regulation of Facilitates chromatin transcription complex formation" EXACT [GOC:TermGenie]
 synonym: "down regulation of FACT complex assembly" EXACT [GOC:TermGenie]
@@ -610807,19 +611329,17 @@
 synonym: "negative regulation of Facilitates chromatin transcription complex assembly" EXACT [GOC:TermGenie]
 synonym: "negative regulation of Facilitates chromatin transcription complex formation" EXACT [GOC:TermGenie]
 synonym: "negative regulation of FACT complex formation" EXACT [GOC:TermGenie]
-is_a: GO:0031333 ! negative regulation of protein-containing complex assembly
-is_a: GO:1905644 ! regulation of FACT complex assembly
-intersection_of: GO:0065007 ! biological regulation
-intersection_of: negatively_regulates GO:1905635 ! FACT complex assembly
-relationship: negatively_regulates GO:1905635 ! FACT complex assembly
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/31630" xsd:anyURI
+is_obsolete: true
 created_by: pga
 creation_date: 2016-11-07T09:14:13Z
 
 [Term]
 id: GO:1905646
-name: positive regulation of FACT complex assembly
+name: obsolete positive regulation of FACT complex assembly
 namespace: biological_process
-def: "Any process that activates or increases the frequency, rate or extent of FACT complex assembly." [GO_REF:0000058, GOC:TermGenie, PMID:20889714]
+def: "OBSOLETE. Any process that activates or increases the frequency, rate or extent of FACT complex assembly." [GO_REF:0000058, GOC:TermGenie, PMID:20889714]
+comment: The reason for obsoletion is that there is no evidence that this process exists.
 synonym: "activation of Facilitates chromatin transcription complex assembly" NARROW [GOC:TermGenie]
 synonym: "activation of Facilitates chromatin transcription complex formation" NARROW [GOC:TermGenie]
 synonym: "activation of FACT complex assembly" NARROW [GOC:TermGenie]
@@ -610839,11 +611359,8 @@
 synonym: "upregulation of Facilitates chromatin transcription complex formation" EXACT [GOC:TermGenie]
 synonym: "upregulation of FACT complex assembly" EXACT [GOC:TermGenie]
 synonym: "upregulation of FACT complex formation" EXACT [GOC:TermGenie]
-is_a: GO:0031334 ! positive regulation of protein-containing complex assembly
-is_a: GO:1905644 ! regulation of FACT complex assembly
-intersection_of: GO:0065007 ! biological regulation
-intersection_of: positively_regulates GO:1905635 ! FACT complex assembly
-relationship: positively_regulates GO:1905635 ! FACT complex assembly
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/31630" xsd:anyURI
+is_obsolete: true
 created_by: pga
 creation_date: 2016-11-07T09:14:21Z
 
@@ -619127,13 +619644,14 @@
 id: GO:1990230
 name: iron-sulfur cluster transfer complex
 namespace: cellular_component
-def: "A protein complex capable of catalyzing the transfer of an iron-sulfur (Fe-S) cluster from one compound (donor) to another (acceptor), which may be a target protein or another Fe-S assembly complex. In humans, it consists of HSPA9, HSCB, GLRX5, ABCB7 and GFER." [GOC:bhm, PMID:19810706, PMID:34660592]
+def: "A protein complex capable of binding an iron-sulfur (Fe-S) cluster and delivering it to an acceptor, which may be a target protein or another Fe-S assembly complex. In humans, it consists of HSPA9, HSCB, GLRX5, ABCB7 and GFER." [GOC:bhm, PMID:19810706, PMID:34660592]
 synonym: "Fe-S cluster transfer complex" EXACT [GOC:bhm]
 synonym: "IscA complex" NARROW [GOC:bhm]
 synonym: "SufA complex" NARROW [GOC:bhm]
 synonym: "SufA dimer" NARROW [GOC:bhm]
-is_a: GO:1990234 ! transferase complex
+is_a: GO:1902695 ! metallochaperone complex
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/27652" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33138" xsd:anyURI
 created_by: bhm
 creation_date: 2013-11-12T09:17:40Z
 
@@ -619421,7 +619939,9 @@
 def: "OBSOLETE. The modification of a histone by addition of a methyl group to an glutamine residue." [PMID:24352239]
 comment: This term was obsoleted because it represents a molecular function.
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/24294" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32672" xsd:anyURI
 is_obsolete: true
+consider: GO:1990259
 created_by: sp
 creation_date: 2014-01-02T15:08:02Z
 
@@ -622153,7 +622673,9 @@
 def: "OBSOLETE. Binds to and increases the activity of m7G(5')pppN diphosphatase." [PMID:22323607]
 comment: This term was obsoleted because the obsoleted EC was obsoleted.
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/23290" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/24720" xsd:anyURI
 is_obsolete: true
+consider: GO:0170008
 created_by: vw
 creation_date: 2014-10-23T11:20:56Z
 
@@ -623189,7 +623711,10 @@
 def: "OBSOLETE. The modification of histone H3 by the removal of an acetyl group from lysine at position 9 of the histone." [PMID:25002536]
 comment: This term was obsoleted because it represents a molecular function.
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/24294" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32672" xsd:anyURI
 is_obsolete: true
+consider: GO:0032129
+consider: GO:0046969
 created_by: al
 creation_date: 2015-01-23T17:27:16Z
 
@@ -623866,7 +624391,10 @@
 def: "OBSOLETE. The modification of histone H4 by the removal of an acetyl group from lysine at position 16 of the histone." [PMID:17446861]
 comment: This term was obsoleted because it represents a molecular function.
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/24294" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32672" xsd:anyURI
 is_obsolete: true
+consider: GO:0034739
+consider: GO:0046970
 created_by: al
 creation_date: 2015-03-02T15:25:56Z
 
@@ -623877,7 +624405,9 @@
 def: "OBSOLETE. The modification of histone H4 by the removal of an acetyl group from lysine at position 12 of the histone." [PMID:17446861]
 comment: This term was obsoleted because it represents a molecular function.
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/24294" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32672" xsd:anyURI
 is_obsolete: true
+consider: GO:0140937
 created_by: al
 creation_date: 2015-03-02T15:40:44Z
 
@@ -626249,7 +626779,9 @@
 def: "OBSOLETE. The process by which SPO11/Rec12-oligonucleotide complexes are removed from 5' DNA double-strand breaks induced during meiosis. Proteins involved in this process include the MRX/MRN complex and Sae2/Ctp1/RBBP8(CtIP)." [PMID:26130711]
 comment: This term was obsoleted because it represents a molecular function.
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/24639" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32672" xsd:anyURI
 is_obsolete: true
+consider: GO:0000706
 created_by: al
 creation_date: 2015-11-10T17:12:27Z
 
@@ -626260,7 +626792,9 @@
 def: "OBSOLETE. The process following clipping in double-strand break processing of SPO11 induced breaks, where long-tract single-stranded 3'-end DNA is generated from naked (SPO11 has been removed) 5' ends." [PMID:26130711]
 comment: This term was obsoleted because it represents a molecular function.
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/24639" xsd:anyURI
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32672" xsd:anyURI
 is_obsolete: true
+consider: GO:0000706
 created_by: al
 creation_date: 2015-11-10T17:23:07Z
 
@@ -646948,10 +647482,10 @@
 is_a: GO:0006101 ! citrate metabolic process
 intersection_of: GO:0008152 ! metabolic process
 intersection_of: has_part GO:0003878 ! ATP citrate synthase activity
-intersection_of: has_part GO:0030060 ! L-malate dehydrogenase (NAD+) activity
+intersection_of: has_part GO:0030060 ! (S)-malate dehydrogenase (NAD+) activity
 relationship: has_part GO:0003878 ! ATP citrate synthase activity
 relationship: has_part GO:0006843 ! mitochondrial citrate transmembrane transport
-relationship: has_part GO:0030060 ! L-malate dehydrogenase (NAD+) activity
+relationship: has_part GO:0030060 ! (S)-malate dehydrogenase (NAD+) activity
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32353" xsd:anyURI
 created_by: ai4c-agent
 creation_date: 2026-08-12T10:08:31Z
@@ -647890,9 +648424,9 @@
 comment: Examples include snake venom disintegrins, which compete with endogenous ligands for integrin binding, and endostatin, a collagen XVIII-derived fragment that competes with fibronectin for binding to integrin alpha5-beta1. This term should only be used in cases when the regulator directly interacts with its target and does not itself catalyze a covalent modification of it, such as phosphorylation or proteolytic cleavage.
 synonym: "disintegrin activity" RELATED []
 synonym: "integrin inhibitory activity" RELATED []
-synonym: "integrin ligand activity" BROAD []
 is_a: GO:0048019 ! receptor antagonist activity
 relationship: has_part GO:0005178 ! integrin binding
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/14275" xsd:anyURI
 property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32913" xsd:anyURI
 created_by: ai4c-agent
 creation_date: 2026-11-12T09:35:33Z
@@ -647990,6 +648524,394 @@
 created_by: pg
 creation_date: 2026-11-30T20:18:03Z
 
+[Term]
+id: GO:7770172
+name: 2,4-dienoyl-CoA reductase [(3E)-enoyl-CoA-producing] activity
+namespace: molecular_function
+def: "Catalysis of the reactions: a (2E,4E)-dienoyl-CoA + H+ + NADPH = a 4,5-saturated-(3E)-enoyl-CoA + NADP+, and a (2E,4Z)-dienoyl-CoA + H+ + NADPH = a 4,5-saturated-(3E)-enoyl-CoA + NADP+." [EC:1.3.1.124]
+synonym: "(3E)-3-enoyl-CoA:NADP+ 4-oxidoreductase activity" RELATED [EC:1.3.1.124]
+synonym: "Delta(2),Delta(4)-dienoyl-CoA reductase activity" RELATED [EC:1.3.1.124]
+xref: EC:1.3.1.124
+xref: MetaCyc:RXN-7835
+xref: MetaCyc:RXN-7911
+xref: RHEA:44912
+xref: RHEA:44916
+xref: RHEA:44920
+xref: RHEA:45912
+xref: RHEA:47472
+xref: RHEA:61892
+xref: RHEA:83171
+xref: RHEA:83227
+xref: RHEA:84567
+xref: RHEA:84571
+xref: RHEA:84575
+xref: RHEA:84579
+xref: RHEA:84583
+xref: RHEA:84587
+xref: RHEA:84755
+xref: RHEA:84759
+xref: RHEA:84763
+xref: RHEA:84863
+is_a: GO:0016628 ! oxidoreductase activity, acting on the CH-CH group of donors, NAD or NADP as acceptor
+property_value: skos:exactMatch EC:1.3.1.124
+property_value: skos:narrowMatch MetaCyc:RXN-7835
+property_value: skos:narrowMatch MetaCyc:RXN-7911
+property_value: skos:narrowMatch RHEA:44912
+property_value: skos:narrowMatch RHEA:44916
+property_value: skos:narrowMatch RHEA:44920
+property_value: skos:narrowMatch RHEA:45912
+property_value: skos:narrowMatch RHEA:47472
+property_value: skos:narrowMatch RHEA:61892
+property_value: skos:narrowMatch RHEA:83171
+property_value: skos:narrowMatch RHEA:83227
+property_value: skos:narrowMatch RHEA:84567
+property_value: skos:narrowMatch RHEA:84571
+property_value: skos:narrowMatch RHEA:84575
+property_value: skos:narrowMatch RHEA:84579
+property_value: skos:narrowMatch RHEA:84583
+property_value: skos:narrowMatch RHEA:84587
+property_value: skos:narrowMatch RHEA:84755
+property_value: skos:narrowMatch RHEA:84759
+property_value: skos:narrowMatch RHEA:84763
+property_value: skos:narrowMatch RHEA:84863
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33035" xsd:anyURI
+created_by: pg
+creation_date: 2026-12-03T13:22:01Z
+
+[Term]
+id: GO:7770173
+name: single-stranded DNA-protein adaptor activity
+namespace: molecular_function
+def: "An adaptor activity that brings together a protein and a region of single-stranded DNA, such as a resected DNA end or the single-stranded DNA exposed at a stalled replication fork, to establish or maintain the localization of the protein, or the complex to which it belongs, at that single-stranded DNA region." [PMID:12791985, PMID:25403473, PMID:41729970]
+synonym: "protein-single-stranded DNA adaptor activity" EXACT []
+synonym: "single-stranded DNA-protein adaptor" EXACT []
+synonym: "ssDNA-protein adaptor" EXACT []
+is_a: GO:0030674 ! protein-macromolecule adaptor activity
+relationship: has_part GO:0003697 ! single-stranded DNA binding
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33054" xsd:anyURI
+created_by: pg
+creation_date: 2026-12-07T15:44:53Z
+
+[Term]
+id: GO:7770174
+name: Nvj1-Vac8 complex
+namespace: cellular_component
+def: "A membrane protein complex that tethers the outer nuclear membrane to the vacuole membrane at the nucleus-vacuole junction. In S. cerevisiae, it consists of the outer nuclear membrane protein Nvj1p bound to the vacuolar membrane-anchored armadillo repeat protein Vac8p." [PMID:10888680, PMID:28533415]
+synonym: "nucleus-vacuole junction complex" EXACT []
+synonym: "Nvj1p-Vac8p complex" EXACT []
+synonym: "Vac8-Nvj1 complex" EXACT []
+is_a: GO:0098796 ! membrane protein complex
+relationship: part_of GO:0071561 ! nucleus-vacuole junction
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/15280" xsd:anyURI
+created_by: pg
+creation_date: 2026-12-08T16:21:37Z
+
+[Term]
+id: GO:7770175
+name: venom-mediated suppression of cell-cell adhesion
+namespace: biological_process
+def: "A process in which an organism inhibits or disrupts cell-cell adhesion in another organism via the action of a venom. A common mechanism is the binding of venom proteins, such as disintegrins, to integrins from another organism, which prevents integrin binding to their ligands." [PMID:10212222, PMID:10926928, PMID:11530017, PMID:28425175, PMID:9838213]
+synonym: "envenomation resulting in negative regulation of cell-cell adhesion" EXACT []
+is_a: GO:7770155 ! venom-mediated suppression of cell adhesion
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32985" xsd:anyURI
+created_by: pg
+creation_date: 2026-12-08T15:58:25Z
+
+[Term]
+id: GO:7770176
+name: protein-containing complex assembly chaperone activity
+namespace: molecular_function
+def: "Binding to a subunit or subcomplex of a protein-containing complex and associating with it until it is handed over to an assembly intermediate or to partner subunits for incorporation into the complex. Assembly factors dissociate during complex assembly and are not a component of the final complex." [PMID:24385928, PMID:24841564]
+comment: Note that a complex assembly chaperone binds a subunit or subcomplex and hands it on to an assembly intermediate or to partner subunits; it is not part of the finished complex. Do not confuse with protein folding chaperone (GO:0044183), which actively folds its client; with unfolded protein holdase activity (GO:0140309), which keeps its client unfolded until it is delivered; with protein complex scaffold activity (GO:0140378), which is a stable component of the complex; or with protein-macromolecule adaptor activity (GO:0030674), which brings macromolecules together so they can function in a coordinated way. For histones deposited as nucleosomes, use histone chaperone activity (GO:0140713).
+synonym: "assembly chaperone activity" EXACT []
+synonym: "protein-containing complex assembly factor activity" RELATED []
+is_a: GO:7770177 ! protein-containing complex chaperone activity
+relationship: part_of GO:0051131 ! chaperone-mediated protein complex assembly
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33071" xsd:anyURI
+created_by: pg
+creation_date: 2026-12-09T07:45:13Z
+
+[Term]
+id: GO:7770177
+name: protein-containing complex chaperone activity
+namespace: molecular_function
+def: "A molecular function that involves binding to a protein-containing complex, or to one of its subunits or subcomplexes, to promote its assembly, maintain its stability, or promote its disassembly." [GOC:curators]
+comment: Note that this term is in the subset of terms that should not be used for direct gene product annotation. Instead, select a child term or, if no appropriate child term exists, please request a new term. Direct annotations to this term may be amended during annotation QC.
+subset: gocheck_do_not_annotate
+is_a: GO:0003674 ! molecular_function
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33071" xsd:anyURI
+created_by: pg
+creation_date: 2026-12-09T14:09:11Z
+
+[Term]
+id: GO:7770178
+name: mating projection cell-cell fusion site
+namespace: cellular_component
+def: "The region of the mating projection tip where two mating partner cells make contact, and where the cell wall is locally removed and the plasma membranes fuse to form and expand a fusion pore during cytogamy." [PMID:42838050]
+comment: The adjacent cortical actin structure is represented by GO:1990819 (mating projection actin fusion focus).
+synonym: "fusion site" BROAD [PMID:42838050]
+is_a: GO:0110165 ! cellular anatomical structure
+relationship: part_of GO:0043332 ! mating projection tip
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33046" xsd:anyURI
+created_by: ai4c-agent
+creation_date: 2026-12-09T18:04:14Z
+
+[Term]
+id: GO:7770179
+name: farnesyl phosphate phosphatase activity
+namespace: molecular_function
+def: "Catalysis of the reaction: (2E,6E)-farnesyl phosphate + H2O = (2E,6E)-farnesol + phosphate." [PMID:19168029, PMID:20110354, RHEA:48132]
+synonym: "farnesyl monophosphate phosphatase activity" EXACT []
+synonym: "FMP phosphatase activity" EXACT []
+xref: MetaCyc:RXN-11777
+xref: RHEA:48132
+is_a: GO:0016791 ! phosphatase activity
+property_value: skos:exactMatch RHEA:48132
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33038" xsd:anyURI
+created_by: ai4c-agent
+creation_date: 2026-12-09T18:26:36Z
+
+[Term]
+id: GO:7770180
+name: protein deglutamylase activity
+namespace: molecular_function
+def: "Catalysis of the hydrolytic removal of a glutamate residue from a protein, either from a polyglutamate side chain attached to a glutamate residue or from the C-terminus of the polypeptide chain." [PMID:21074048, PMID:25103237]
+subset: gocheck_do_not_annotate
+synonym: "deglutamylase activity" EXACT []
+synonym: "tubulin deglutamylase activity" NARROW [PMID:20519502]
+is_a: GO:0004181 ! metallocarboxypeptidase activity
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33078" xsd:anyURI
+created_by: ai4c-agent
+creation_date: 2026-12-10T22:05:35Z
+
+[Term]
+id: GO:7770181
+name: protein side chain deglutamylase activity
+namespace: molecular_function
+def: "Catalysis of the hydrolytic removal of a glutamate residue from a polyglutamate side chain attached to the gamma-carboxyl group of a glutamate residue in a protein, either shortening the side chain or removing the branch point glutamate." [PMID:21074048, PMID:24022482]
+xref: RHEA:60004
+xref: RHEA:60152
+is_a: GO:7770180 ! protein deglutamylase activity
+property_value: skos:narrowMatch RHEA:60004
+property_value: skos:narrowMatch RHEA:60152
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33078" xsd:anyURI
+created_by: ai4c-agent
+creation_date: 2026-12-10T22:05:35Z
+
+[Term]
+id: GO:7770182
+name: C-terminal protein deglutamylase activity
+namespace: molecular_function
+def: "Catalysis of the hydrolytic removal of a gene-encoded glutamate residue from the C-terminus of a protein." [PMID:21074048, PMID:22170066]
+synonym: "tubulin-glutamate carboxypeptidase activity" NARROW [EC:3.4.17.24]
+xref: EC:3.4.17.24
+xref: RHEA:63792
+xref: RHEA:63796
+is_a: GO:7770180 ! protein deglutamylase activity
+property_value: skos:narrowMatch EC:3.4.17.24
+property_value: skos:narrowMatch RHEA:63792
+property_value: skos:narrowMatch RHEA:63796
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33078" xsd:anyURI
+created_by: ai4c-agent
+creation_date: 2026-12-10T22:05:35Z
+
+[Term]
+id: GO:7770183
+name: tubulin polyglutamylase complex
+namespace: cellular_component
+def: "A protein complex that catalyzes the posttranslational addition of glutamate residues to the gamma-carboxyl group of glutamate residues in tubulin. In mammals, it contains the catalytic subunit TTLL1 and the non-catalytic subunits TPGS1, TPGS2, LRRC49 and NICN1." [PMID:12972506, PMID:15890843]
+synonym: "TPGC" EXACT []
+is_a: GO:1902494 ! catalytic complex
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33078" xsd:anyURI
+created_by: ai4c-agent
+creation_date: 2026-12-10T23:15:29Z
+
+[Term]
+id: GO:7770186
+name: xylan beta-1,2-xylosyltransferase activity
+namespace: molecular_function
+def: "Catalysis of the transfer of a xylosyl residue from UDP-alpha-D-xylose to a backbone residue of beta-1,4-xylan polysaccharide, forming a beta-1,2 glycosidic bond." [PMID:41176780]
+synonym: "xylan beta-(1->2)-xylosyltransferase activity" EXACT []
+is_a: GO:0035252 ! UDP-xylosyltransferase activity
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/31896" xsd:anyURI
+created_by: ai4c-agent
+creation_date: 2026-12-17T17:44:14Z
+
+[Term]
+id: GO:7770187
+name: [2Fe-2S] cluster chaperone activity
+namespace: molecular_function
+def: "Binding to a [2Fe-2S] cluster and delivering it to an acceptor molecule." [PMID:18354500, PMID:26302480]
+comment: Annotate based on the cluster species shown experimentally to be delivered to the acceptor, not on protein family. Some carriers can deliver either cluster type (e.g. E. coli SufA, PMID:19366265; A. vinelandii (Nif)IscA, PMID:23003323; A. thaliana chloroplast NFU2, PMID:24032747). Conversion of two [2Fe-2S] clusters into a [4Fe-4S] cluster on a carrier (e.g. ISCA1-ISCA2, NFU1) is part of GO:0044572 [4Fe-4S] cluster assembly.
+synonym: "2 iron, 2 sulfur cluster chaperone activity" EXACT []
+synonym: "[2Fe-2S] cluster carrier activity" EXACT []
+is_a: GO:0140132 ! iron-sulfur cluster chaperone activity
+relationship: has_part GO:0051537 ! 2 iron, 2 sulfur cluster binding
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33138" xsd:anyURI
+created_by: ai4c-agent
+creation_date: 2026-12-21T16:52:20Z
+
+[Term]
+id: GO:7770188
+name: [4Fe-4S] cluster chaperone activity
+namespace: molecular_function
+def: "Binding to a [4Fe-4S] cluster and delivering it to an acceptor molecule." [PMID:29842905, PMID:36281303]
+comment: Annotate based on the cluster species shown experimentally to be delivered to the acceptor, not on protein family. Some carriers can deliver either cluster type (e.g. E. coli SufA, PMID:19366265; A. vinelandii (Nif)IscA, PMID:23003323; A. thaliana chloroplast NFU2, PMID:24032747). Conversion of two [2Fe-2S] clusters into a [4Fe-4S] cluster on a carrier (e.g. ISCA1-ISCA2, NFU1) is part of GO:0044572 [4Fe-4S] cluster assembly.
+synonym: "4 iron, 4 sulfur cluster chaperone activity" EXACT []
+synonym: "[4Fe-4S] cluster carrier activity" EXACT []
+is_a: GO:0140132 ! iron-sulfur cluster chaperone activity
+relationship: has_part GO:0051539 ! 4 iron, 4 sulfur cluster binding
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33138" xsd:anyURI
+created_by: ai4c-agent
+creation_date: 2026-12-21T16:52:20Z
+
+[Term]
+id: GO:7770189
+name: iron-sulfur-molybdenum cofactor chaperone activity
+namespace: molecular_function
+def: "Binding to an iron-sulfur-molybdenum cofactor (FeMoco) and delivering it to an acceptor protein, typically apo-dinitrogenase." [PMID:11823455, PMID:14996831]
+synonym: "FeMo-co carrier activity" EXACT []
+synonym: "FeMo-co insertase activity" RELATED []
+synonym: "FeMoco chaperone activity" EXACT []
+is_a: GO:0140132 ! iron-sulfur cluster chaperone activity
+relationship: has_part GO:0044590 ! iron-sulfur-molybdenum cofactor binding
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33138" xsd:anyURI
+created_by: ai4c-agent
+creation_date: 2026-12-21T16:52:20Z
+
+[Term]
+id: GO:7770190
+name: mRNA cytidine deaminase activity
+namespace: molecular_function
+def: "Catalysis of the reaction: a cytidine in mRNA + H2O + H+ = a uridine in mRNA + NH4+." [PMID:31996373, PMID:8407891, RHEA:74355]
+synonym: "mRNA C-to-U deaminase activity" EXACT []
+synonym: "mRNA cytidine to uridine editing activity" RELATED []
+xref: EC:3.5.4.36
+xref: RHEA:21772
+xref: RHEA:74355
+is_a: GO:0016814 ! hydrolase activity, acting on carbon-nitrogen (but not peptide) bonds, in cyclic amidines
+is_a: GO:0019239 ! deaminase activity
+is_a: GO:0140098 ! catalytic activity, acting on RNA
+property_value: skos:exactMatch RHEA:74355
+property_value: skos:narrowMatch EC:3.5.4.36
+property_value: skos:narrowMatch RHEA:21772
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/32199" xsd:anyURI
+created_by: ai4c-agent
+creation_date: 2026-12-21T21:59:43Z
+
+[Term]
+id: GO:7770191
+name: phycobiliprotein cysteine phycobilin lyase activity
+namespace: molecular_function
+def: "Catalysis of the reaction: apo-L-cysteinyl-[phycobiliprotein] + a phycobilin = a phycobilin-L-cysteinyl-[phycobiliprotein]. Covalently attaches a phycobilin chromophore via one or two thioether bonds to specific cysteine residues of an apo-phycobiliprotein." [PMID:18284595]
+comment: This term is intended for annotation when the chromophore attached is not known; otherwise, consider one of its child terms.
+synonym: "bilin lyase activity" BROAD []
+synonym: "phycobilin lyase activity" EXACT []
+synonym: "phycobiliprotein cysteine-84 phycobilin lyase activity" NARROW [EC:4.4.1.29]
+synonym: "phycobiliprotein lyase activity" EXACT []
+xref: EC:4.4.1.29
+is_a: GO:0016846 ! carbon-sulfur lyase activity
+is_a: GO:0140096 ! catalytic activity, acting on a protein
+property_value: skos:narrowMatch EC:4.4.1.29
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33146" xsd:anyURI
+created_by: ai4c-agent
+creation_date: 2026-12-23T11:56:05Z
+
+[Term]
+id: GO:7770192
+name: phycobiliprotein cysteine phycocyanobilin lyase activity
+namespace: molecular_function
+def: "Catalysis of the reaction: apo-L-cysteinyl-[phycobiliprotein] + (2R,3E)-phycocyanobilin = phycocyanobilin-L-cysteinyl-[phycobiliprotein]. Covalently attaches the chromophore (2R,3E)-phycocyanobilin (PCB) via a thioether bond to a specific cysteine residue of an apo-phycobiliprotein." [PMID:1495995, PMID:17726096, PMID:17895251]
+comment: Substrates include the alpha and beta subunits of C-phycocyanin (CpcA, CpcB), the beta subunit of phycoerythrocyanin (PecB), and the alpha and beta subunits of allophycocyanin and their variants (ApcA, ApcD, ApcB, ApcF). As the target cysteine residue is not specified, different enzymes with this activity can act on the same protein to chromophorylate different cysteine residues; for example, in Nostoc sp. PCC 7120, CpcS1 attaches PCB to Cys-83 of CpcB and CpcT1 attaches PCB to Cys-154. The C-phycocyanin alpha subunit lyase CpcE/CpcF also catalyzes the reverse reaction. For attachment of PCB coupled to its isomerization to phycoviolobilin, consider GO:7770194 phycobiliprotein cysteine phycocyanobilin lyase/isomerase activity. Gene names are from cyanobacteria.
+synonym: "C-phycocyanin alpha-cysteine-84 phycocyanobilin lyase activity" NARROW [EC:4.4.1.32]
+synonym: "PCB lyase activity" EXACT []
+synonym: "phycobiliprotein beta-cysteine-155 phycobilin lyase activity" NARROW [EC:4.4.1.30]
+synonym: "phycocyanobilin lyase activity" EXACT []
+xref: EC:4.4.1.30
+xref: EC:4.4.1.32
+xref: RHEA:45488
+xref: RHEA:45492
+xref: RHEA:45496
+xref: RHEA:45500
+xref: RHEA:45512
+xref: RHEA:45516
+xref: RHEA:45524
+is_a: GO:7770191 ! phycobiliprotein cysteine phycobilin lyase activity
+property_value: skos:narrowMatch EC:4.4.1.30
+property_value: skos:narrowMatch EC:4.4.1.32
+property_value: skos:narrowMatch RHEA:45488
+property_value: skos:narrowMatch RHEA:45492
+property_value: skos:narrowMatch RHEA:45496
+property_value: skos:narrowMatch RHEA:45500
+property_value: skos:narrowMatch RHEA:45512
+property_value: skos:narrowMatch RHEA:45516
+property_value: skos:narrowMatch RHEA:45524
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33146" xsd:anyURI
+created_by: ai4c-agent
+creation_date: 2026-12-23T11:56:05Z
+
+[Term]
+id: GO:7770193
+name: phycobiliprotein cysteine phycoerythrobilin lyase activity
+namespace: molecular_function
+def: "Catalysis of the reaction: apo-L-cysteinyl-[phycobiliprotein] + (2R,3E)-phycoerythrobilin = phycoerythrobilin-L-cysteinyl-[phycobiliprotein]. Covalently attaches the chromophore (2R,3E)-phycoerythrobilin (PEB) via one or two thioether bonds to specific cysteine residues of an apo-phycobiliprotein." [PMID:21865169, PMID:30670589, PMID:31173730, PMID:32777305]
+comment: Substrates include the alpha and beta subunits of C-phycoerythrin (CpeA, CpeB). Some of these enzymes attach a single PEB to two cysteine residues. As the target cysteine residue is not specified, different enzymes with this activity can act on the same protein to chromophorylate different cysteine residues; for example, in Microchaete diplosiphon UTEX 481, CpeF attaches a doubly linked PEB to Cys-48/Cys-59 of CpeB, CpeS attaches PEB to Cys-80 and CpeT attaches PEB to Cys-165. For attachment of PEB coupled to its isomerization to phycourobilin, consider GO:7770195 phycobiliprotein cysteine phycoerythrobilin lyase/isomerase activity. Gene names are from cyanobacteria.
+synonym: "C-phycoerythrin alpha-cysteine-82 phycoerythrobilin lyase activity" NARROW [EC:4.4.1.39]
+synonym: "C-phycoerythrin beta-cysteine-48/59 phycoerythrobilin lyase activity" NARROW [EC:4.4.1.40]
+synonym: "PEB lyase activity" EXACT []
+synonym: "phycoerythrobilin lyase activity" EXACT []
+xref: EC:4.4.1.39
+xref: EC:4.4.1.40
+xref: RHEA:45504
+xref: RHEA:45508
+xref: RHEA:68624
+xref: RHEA:68628
+is_a: GO:7770191 ! phycobiliprotein cysteine phycobilin lyase activity
+property_value: skos:narrowMatch EC:4.4.1.39
+property_value: skos:narrowMatch EC:4.4.1.40
+property_value: skos:narrowMatch RHEA:45504
+property_value: skos:narrowMatch RHEA:45508
+property_value: skos:narrowMatch RHEA:68624
+property_value: skos:narrowMatch RHEA:68628
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33146" xsd:anyURI
+created_by: ai4c-agent
+creation_date: 2026-12-23T11:56:05Z
+
+[Term]
+id: GO:7770194
+name: phycobiliprotein cysteine phycocyanobilin lyase/isomerase activity
+namespace: molecular_function
+def: "Catalysis of the reaction: apo-L-cysteinyl-[phycobiliprotein] + (2R,3E)-phycocyanobilin = phycoviolobilin-L-cysteinyl-[phycobiliprotein]. Covalently attaches the chromophore (2R,3E)-phycocyanobilin (PCB) via a thioether bond to a specific cysteine residue of an apo-phycobiliprotein and isomerizes it to phycoviolobilin." [PMID:10708746, PMID:11591166, PMID:12230566, PMID:15924432, PMID:29180420]
+comment: An example substrate is the alpha subunit of phycoerythrocyanin (PecA), chromophorylated by the PecE/PecF heterodimer. Gene names are from cyanobacteria.
+synonym: "phycoerythrocyanin alpha-cysteine-84 phycoviolobilin lyase/isomerase activity" NARROW [EC:4.4.1.31]
+synonym: "phycoviolobilin lyase/isomerase activity" EXACT []
+synonym: "phycoviolobilin phycoerythrocyanin-alpha84-cystein-lyase (isomerizing) activity" NARROW [EC:4.4.1.31]
+xref: EC:4.4.1.31
+xref: RHEA:45520
+is_a: GO:7770191 ! phycobiliprotein cysteine phycobilin lyase activity
+property_value: skos:narrowMatch EC:4.4.1.31
+property_value: skos:narrowMatch RHEA:45520
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33146" xsd:anyURI
+created_by: ai4c-agent
+creation_date: 2026-12-23T11:56:05Z
+
+[Term]
+id: GO:7770195
+name: phycobiliprotein cysteine phycoerythrobilin lyase/isomerase activity
+namespace: molecular_function
+def: "Catalysis of the reaction: apo-L-cysteinyl-[phycobiliprotein] + (2R,3E)-phycoerythrobilin = phycourobilin-L-cysteinyl-[phycobiliprotein]. Covalently attaches the chromophore (2R,3E)-phycoerythrobilin (PEB) via a thioether bond to a specific cysteine residue of an apo-phycobiliprotein and isomerizes it to phycourobilin." [PMID:19182270]
+comment: An example substrate is the alpha subunit of R-phycocyanin (RpcA), chromophorylated by RpcG. Gene names are from cyanobacteria.
+synonym: "phycourobilin lyase/isomerase activity" EXACT []
+synonym: "R-phycocyanin alpha-cysteine-84 phycourobilin lyase/isomerase activity" NARROW [EC:4.4.1.33]
+xref: EC:4.4.1.33
+xref: RHEA:45548
+is_a: GO:7770191 ! phycobiliprotein cysteine phycobilin lyase activity
+property_value: skos:narrowMatch EC:4.4.1.33
+property_value: skos:narrowMatch RHEA:45548
+property_value: term_tracker_item "https://github.com/geneontology/go-ontology/issues/33146" xsd:anyURI
+created_by: ai4c-agent
+creation_date: 2026-12-23T11:56:05Z
+
 [Typedef]
 id: ends_during
 name: ends during
```
