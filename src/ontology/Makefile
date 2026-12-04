all: stage_release

SHELL=./stamp.sh

# ----------------------------------------
# CORE VARIABLES
# ----------------------------------------

# base URI for all OBO library ontologies
OBO=http://purl.obolibrary.org/obo

# OBO name of this ontology (always lowercase)
ONT=go

# Base URL for ontology
BASE=$(OBO)/$(ONT)

# Source file edited by editors
SRC=$(ONT)-edit.obo

# Staging release directory
RELEASEDIR=../../target
RELEASEDIR_IMPORTS=$(RELEASEDIR)/imports

# ROBOT is the main release release tool
ROBOT_ENV = ROBOT_JAVA_ARGS=-Xmx12G
ROBOT = $(ROBOT_ENV) robot --catalog catalog-v001.xml

# OWLTools is a swiss-army knife;
# It does some things robot can't do, but eventually functionality should
# move to robot
OWLTOOLS_ENV = OWLTOOLS_MEMORY=6G
OWLTOOLS = $(OWLTOOLS_ENV) owltools

#DOSDP is used for turning tsv files into pieces of ontologies for imports
DOSDP_ENV = JAVA_OPTS=-Xmx6G
DOSDP_TOOLS = $(DOSDP_ENV) dosdp-tools

SCALA_CLI = scala-cli run --server=false --java-opt=-Xmx6g

# OWL catalogs map ontology IRIs to local paths
USECAT= --use-catalog

# obo-centric checks and and filters
PERLCHECK= ../util/check-obo-for-standard-release.pl
PERLFILTER= ../util/filter-obo-for-standard-release.pl

# Release IRIs are of the form
#  obo/go/releases/YYYY-MM-DD/$FILE
#
# To make snapshot releases:
#
#   $ RELEASE_SUFFIX=SNAPSHOT make prepare_release
#
RELEASEDATE ?= `date +%Y-%m-%d`
RELEASE_SUFFIX=
RELEASE_URIBASE = $(BASE)/releases/$(RELEASEDATE)$(RELEASE_SUFFIX)

# basic relations are part_of & 3 regulations relations
GO_BASIC_RELATIONS = BFO:0000050 RO:0002211 RO:0002212 RO:0002213

# extend with has_part, occurs_in and during relations
# - this is the set used in the main go file
GO_MAIN_RELATIONS = $(GO_BASIC_RELATIONS) BFO:0000051 BFO:0000066 RO:0002091 RO:0002092 RO:0002093

GO_PLUS = extensions/go-plus
GO_GAF = extensions/go-gaf
GO_AMIGO = extensions/go-amigo
GO_LEGO = extensions/go-lego
GO_LEGO_REACTO = extensions/go-lego-reacto

SPARQLDIR = ../sparql
REPORTDIR = $(RELEASEDIR)/reports

# ----------------------------------------
# TOP LEVEL TARGETS
# ----------------------------------------

stage_release: imports/reactome_xrefs_import.owl test $(ONT).owl $(ONT).obo $(ONT).json.gz $(GO_PLUS).owl $(GO_PLUS).json.gz go-base.owl $(GO_GAF).owl $(GO_AMIGO).owl $(GO_LEGO).owl $(GO_LEGO_REACTO).owl go-basic.owl go-basic.obo go-basic.json.gz extensions/rhea-reactions.ttl imports/go-computed-taxon-constraints.obo subset-owls subset-reports generate-mappings

test: check_taxon_constraint_idspaces qc-selftest datalog-check $(SRC)-check basic-cycles.tsv sparql_test check_all_taxon_constraints_columns change-report.txt reasoned.ofn unsatisfiable present_in_taxon_check.ofn chebi_pH_7_3_check

travis_test: check_taxon_constraint_idspaces check_all_taxon_constraints_columns $(SRC)-check qc-selftest datalog-check chebi_pH_7_3_check travis_build change-report.txt

# The pull-request gate: everything that must hold for a change to go-edit.obo,
# and nothing whose only purpose is to shape a release artifact.
#
# This deliberately does NOT mirror the enhanced.ofn -> reasoned.ofn pipeline,
# and must not be "resynced" with it. The release-shaping it used to carry --
# the reactome xref merge, the three skos xref updates, editor-annotation
# removal, the source-annotation drop, version annotation, prefix handling, and
# two full serializations of GO -- cannot fail a build. That work belongs to
# `test` / `stage_release`, which exercise it on the way to an actual release.
#
# What is load-bearing here, and why:
#
#   go-edit-filtered-xrefs.ofn  ../util/filter-rhea-xrefs.sc exits non-zero when
#       an xref or definition xref cites an obsolete Rhea reaction, or when
#       filtering an unknown one would strip a definition's last xref.
#
#   verify $(VARGS)             the pre-reasoning SPARQL checks that have not yet
#       moved to Soufflé. Runs before the merges, so it sees only the edit file
#       (Rhea-filtered, two imports trimmed).
#
#   the two merged modules      both are GO modules, not external content --
#       see GO MODULES vs EXTERNAL IMPORTS below. They are merged for two
#       different reasons:
#
#       go-taxon-constraint-classes.ofn carries the EquivalentClasses
#       definitions of the neverin:/onlyin: classes that go-edit.obo asserts as
#       bare is_a parents, and go-edit-trimmed-imports.obo strips its import, so
#       this merge is what makes a taxon-constraint violation unsatisfiable at
#       all. Drop it and the gate does not weaken, it dies: the classes lose
#       their axioms, ELK derives nothing, and the build passes silently.
#
#       present_in_taxon.ofn is never imported. It supplies probe classes of the
#       form (GO term and in_taxon some Taxon), which expose a violation for a
#       term that carries no offending assertion of its own.
#
#       go-catalytic-activities-participants.owl, which enhanced.ofn merges, is
#       left out. Its has_participant axioms give no GO term a new parent, and
#       the one way they can fail reasoning -- a Rhea xref on a continuant
#       term, outside has_participant's occurrent domain -- fails the release
#       build instead, without generating the module on every pull request.
#
#   reason -e asserted-only     unsatisfiability, inconsistency, and any
#       equivalence ELK infers that an editor did not assert. Dropping the flag
#       would silently accept the third.
#
#   relax                       multiple-class-links matches restrictions, which
#       relax derives from logical definitions. Without it the check still
#       passes -- against almost nothing.
#
#   reduce                      reachability-preserving, so it cannot hide a
#       violation, but it collapses one bad cross-namespace parent from a row
#       per descendant to a single row.
#
# Starting the chain on `verify --input` rather than `convert -i ... -o` keeps
# merge off the front of the chain (https://github.com/ontodev/robot/issues/1250)
# without serializing the whole ontology to a file that is then discarded.
travis_build: go-edit-filtered-xrefs.ofn
	$(ROBOT) verify --input go-edit-filtered-xrefs.ofn --queries $(VARGS) -O reports/ \
	  merge --collapse-import-closure false \
	    -i imports/go-taxon-constraint-classes.ofn \
	    -i ../taxon_constraints/present_in_taxon.ofn \
	  reason -r ELK -e asserted-only --exclude-duplicate-axioms true --exclude-tautologies structural \
	  relax \
	  reduce \
	  verify --queries $(RARGS) -O reports/

unsatisfiable: $(GO_GAF).owl
	$(ROBOT) reason --reasoner ELK --input extensions/go-gaf.owl -D $(RELEASEDIR)/core_dump.owl || true

full_test: test $(ONT).obo

# note that most derived files are kept separate from source files, in $(RELEASEDIR)
clean: clean_target clean_imports
clean_target:
	rm -rf $(RELEASEDIR)/*

# copies from staged area to target
prepare_release:
	echo "Base Version IRI: $(RELEASE_URIBASE)"
	mkdir -p $(RELEASEDIR)/extensions &&\
	mkdir -p $(RELEASEDIR)/subsets &&\
	mkdir -p $(RELEASEDIR)/reports &&\
	mkdir -p $(RELEASEDIR)/external2go &&\
	mkdir -p $(RELEASEDIR_IMPORTS) &&\
	cp $(ONT).owl $(ONT).obo $(ONT).json $(RELEASEDIR) &&\
	cp imports/*.owl $(RELEASEDIR_IMPORTS) &&\
	cp imports/*.obo $(RELEASEDIR_IMPORTS) &&\
	cp extensions/* $(RELEASEDIR)/extensions &&\
	cp external2go/* $(RELEASEDIR)/external2go &&\
	cp go-basic.* $(RELEASEDIR) &&\
	cp go-base.owl $(RELEASEDIR) &&\
	find subsets/ -maxdepth 1 -type f ! -name '*.tmp' -exec cp {} $(RELEASEDIR)/subsets/ \; &&\
	cp reports/* $(RELEASEDIR)/reports &&\
	echo "Release files are now in $(RELEASEDIR)"

# deploy to S3
# URLs will be of the form https://s3.amazonaws.com/go-data-product-current/ontology/subsets/go-basic.json.gz
S3CFG = ~/.s3cfg.go-pipeline-push-agent
# https://build.berkeleybop.org/job/release-go-ontology-daily-snapshot/
deploy-snapshot:
	cd $(RELEASEDIR) &&\
	s3cmd -c $(S3CFG) --acl-public --mime-type=application/rdf+xml sync ./  s3://go-data-product-snapshot/ontology/

deploy-release:
	cd $(RELEASEDIR) &&\
	s3cmd -c $(S3CFG) --acl-public --mime-type=application/rdf+xml sync ./  s3://go-data-product-current/ontology/
	s3cmd -c $(S3CFG) --acl-public --mime-type=application/rdf+xml sync ./  s3://go-data-product-release/$(RELEASEDATE)/ontology/


# ----------------------------------------
# GENERIC TRANSFORMS
# ----------------------------------------

%.gz: %
	gzip -c $< > $@.tmp && mv $@.tmp $@

%.json: %.ofn
	$(ROBOT) convert --input $< -f json -o $@
.PRECIOUS: %.json

# ----------------------------------------
# CHECKS AND BALANCES
# ----------------------------------------

# TODO: use json form of this file
# See also: https://github.com/geneontology/go-ontology/issues/13837
# See also: https://github.com/geneontology/go-ontology/issues/18870
GO.xrf_abbs: $(SRC)
	wget http://snapshot.geneontology.org/metadata/db-xrefs.legacy -O $@.tmp && mv $@.tmp $@ && touch $@

$(SRC)-check: $(SRC) GO.xrf_abbs
	$(PERLCHECK) --disable-isa-incomplete --disable-whitespace-check --xref-abbs GO.xrf_abbs $< > $@.tmp && mv $@.tmp $@

# consider using snapshot release
PREVIOUS=go-lastrelease.owl
PREVIOUS_OBO=go-lastrelease.obo
PREVIOUS_PLUS=go-plus-lastrelease.owl
$(PREVIOUS): $(SRC)
	wget $(OBO)/go.owl -O $@ && touch $@

$(PREVIOUS_OBO): $(SRC)
	wget $(OBO)/go.obo -O $@ && touch $@

$(PREVIOUS_PLUS): $(SRC)
	wget $(OBO)/go/extensions/go-plus.owl -O $@ && touch $@

# ensure no IDs are lost
change-report.txt: $(SRC) $(PREVIOUS)
	$(OWLTOOLS) $(USECAT) $< --verify-changes -p $(PREVIOUS) -o $@ --id-prefix-filter GO: --check-missing-labels && touch $@

go-owl-diff.md: $(PREVIOUS) go.ofn
	$(ROBOT) diff --left $(PREVIOUS) --right go.ofn --format markdown -o $@

go-plus-owl-diff.md: $(PREVIOUS_PLUS) $(GO_PLUS).ofn
	$(ROBOT) diff --left $(PREVIOUS_PLUS) --right $(GO_PLUS).ofn --format markdown -o $@

go-obo-txt-diff.md: $(PREVIOUS_OBO) go.obo
	{ echo "# Textual diff for go.obo\\n"; echo "\`\`\`diff"; diff -u $(PREVIOUS_OBO) go.obo; echo "\`\`\`"; } >$@

go-obo-status.md: $(PREVIOUS_OBO) go.obo ../gh_pages_templates/go-obo-status.md
	{ echo "---"; runoak -i simpleobo:go.obo statistics --group-by-obo-namespace --compare-with simpleobo:$(PREVIOUS_OBO); echo "---"; cat ../gh_pages_templates/go-obo-status.md; } >$@

# ----------------------------------------
# OWL
# ----------------------------------------

# Reactome xrefs are generated from Reactome's pathway-to-GO file only, which
# maps Reactome pathways to biological_process terms. Reactome's reaction-to-GO
# file (Reactions2GoTerms_human.txt), which maps individual reactions to
# molecular_function terms, is not used: such a reaction names the gene product
# carrying out the activity, so it corresponds to an annotation rather than to
# the GO term itself (https://github.com/geneontology/go-ontology/issues/32609).
#
# The downloaded file is tracked in git, so the recipe writes its cleaned copy
# to reactome-tmp/ instead of editing it in place: the header row is renamed for
# dosdp-tools (GO_Term -> defined_class) and non-ASCII characters are stripped.
#
# --no-use-server-timestamps gives the download the current time. By default
# wget stamps it with the server's Last-Modified date, which is older than a
# freshly checked-out import, so make would skip regenerating the import.

../resources/Pathways2GoTerms_human.txt:
	wget -O $@ --no-check-certificate --no-use-server-timestamps https://reactome.org/download/current/Pathways2GoTerms_human.txt

imports/reactome_xrefs_import.owl: ../resources/Pathways2GoTerms_human.txt
	mkdir -p reactome-tmp
	sed '1s/.*/Identifier\tName\tdefined_class/' $< | perl -pe 's/[^[:ascii:]]//g' >reactome-tmp/pathways.tsv
	$(DOSDP_TOOLS) generate --template=xref_dosdp_yaml/reactome_xref.yaml --infile=reactome-tmp/pathways.tsv --outfile=reactome-tmp/reactome_xrefs.ofn --obo-prefixes=true
	$(ROBOT) convert --input reactome-tmp/reactome_xrefs.ofn --output imports/reactome_xrefs_import.owl annotate --ontology-iri $(BASE)/imports/reactome_xrefs_import.owl -V $(RELEASE_URIBASE)/$@ -o $@

# ----------------------------------------
# GO MODULES vs EXTERNAL IMPORTS
# ----------------------------------------
#
# go-edit.obo's `import:` list holds two kinds of thing, and telling them apart
# explains the strip-then-merge below.
#
#   External imports -- the *_import.owl extractions (chebi, cl, ncbitaxon,
#       uberon, ...). Another ontology's content. The go.owl line of products
#       does not ship their axioms: $(ONT)-pre.ofn drops them with
#       `remove --select imports`, and go-base.owl drops what remains by base
#       IRI with `remove --axioms external`. go-plus.owl is the deliberate
#       exception -- it does `merge --collapse-import-closure true` and ships
#       the external closure, which is much of its point.
#
#   GO modules -- go-taxon-constraint-classes.ofn, go-taxon-groupings.owl,
#       go-pattern-conformance.ttl, x-disjoint.ofn, extensions/go-*.owl.
#       GO's own content, in separate files because it is generated rather than
#       hand-edited. A GO module sits on the import list only so go-edit.obo is
#       self-contained for an editor -- without go-taxon-constraint-classes.ofn
#       there, `is_a: neverin:4896` dangles in Protege. That is an editing
#       convenience, not a claim that the content is foreign.
#
# Being a generated GO module does not imply being imported. reactome_xrefs_import.owl,
# go-catalytic-activities-participants.owl and ../taxon_constraints/present_in_taxon.ofn
# are never declared as imports; targets that want them merge them directly.
# The participants module is derived from go-edit.obo itself, so importing it
# would only show editors a stale copy of axioms the build regenerates anyway.
#
# The strip below is for the imported case only. ROBOT cannot promote a file out
# of the import closure -- merging a file that is still imported leaves its
# axioms reachable from both places -- so deleting the `import:` line is the only
# way to give them single residency in the main graph.
# go-taxon-constraint-classes.ofn needs that: $(GO_PLUS).ofn unmerges it before
# collapsing the closure, and `unmerge` only bites on main-graph axioms, so with
# the declaration still present the unmerge would be a no-op and the following
# merge would pull the scaffolding straight back in.
# The reactome grep is vestigial -- go-edit.obo carries no such import today --
# and harmless: it keeps the merge correct if one is ever re-added.
go-edit-trimmed-imports.obo: $(SRC)
	grep -v '^import: http://purl.obolibrary.org/obo/go/imports/reactome_xrefs_import.owl' $< |\
	grep -v '^import: http://purl.obolibrary.org/obo/go/imports/go-taxon-constraint-classes.ofn' >$@

go-edit-filtered-xrefs.ofn: go-edit-trimmed-imports.obo ../util/filter-rhea-xrefs.sc ../resources/rhea.rdf
	$(SCALA_CLI) ../util/filter-rhea-xrefs.sc -- $< catalog-v001.xml ../resources/rhea.rdf $@

# merge in some imported GO modules
# remove editor-only annotations
# convert some xrefs to skos properties - only for prefixes defined in the SPARQL update file
# NOTE - the beginning 'annotate' command is used only to work around this ROBOT bug when merge is the first command: 
# https://github.com/ontodev/robot/issues/1250
# NOTE - 'convert --add-prefixes prefixes.jsonld' is necessary until ROBOT issue https://github.com/ontodev/robot/issues/1266 is fixed
enhanced.ofn: go-edit-filtered-xrefs.ofn imports/go-taxon-constraint-classes.ofn imports/go-catalytic-activities-participants.owl ../sparql/add-skos-xrefs.ru ../sparql/remove-broad-xrefs.ru ../sparql/remove-related-xrefs.ru
	$(ROBOT) annotate -i go-edit-filtered-xrefs.ofn --annotation owl:versionInfo $(RELEASEDATE) merge --collapse-import-closure false -i imports/go-taxon-constraint-classes.ofn -i imports/reactome_xrefs_import.owl -i imports/go-catalytic-activities-participants.owl remove --term 'IAO:0000116' --axioms annotation --signature true query --update ../sparql/add-skos-xrefs.ru --update ../sparql/remove-broad-xrefs.ru --update ../sparql/remove-related-xrefs.ru remove --select 'complement' --drop-axiom-annotations 'oboInOwl:source' annotate --annotation owl:versionInfo $(RELEASEDATE) convert --add-prefixes prefixes.jsonld -o $@

# reasoned.ofn is equivalent to editors source, after materialize-reason-relax-reduce pipeline
# note: we keep this as a distinct intermediate target as the ontology IRI needs to be 'go' for Oort to work...
reasoned.ofn: enhanced.ofn $(SRC)-check
	$(ROBOT) materialize -i $< -r ELK --term BFO:0000050 reason -r ELK -e asserted-only --exclude-duplicate-axioms true --exclude-tautologies structural relax reduce annotate -V $(RELEASE_URIBASE)/$(ONT).owl -o $@

present_in_taxon_check.ofn: enhanced.ofn ../taxon_constraints/present_in_taxon.ofn
	$(ROBOT) merge --collapse-import-closure false -i $< -i ../taxon_constraints/present_in_taxon.ofn reason -r ELK -e asserted-only --exclude-duplicate-axioms true --exclude-tautologies structural -o $@

# equivalent to reasoned, but we rename
# TODO cleanup redundancies with merge here and with go-base
# note: do not run 'reason' after go-computed-taxon-constraints.owl is merged; some desired logical redundancy may be lost
# NOTE - the beginning 'annotate' command is used only to work around this ROBOT bug when merge is the first command:
# https://github.com/ontodev/robot/issues/1250
# The ontology and version IRIs name the published go-plus.owl, not this
# intermediate .ofn file; go-plus.owl and go-plus.json are converted from it.
$(GO_PLUS).ofn: reasoned.ofn imports/go-computed-taxon-constraints.owl ../sparql/remove-taxon-constraint-class-scaffolding.ru
	$(ROBOT) annotate -i $< -O $(BASE)/$(GO_PLUS).owl unmerge -i imports/go-taxon-constraint-classes.ofn query --update ../sparql/remove-taxon-constraint-class-scaffolding.ru merge --collapse-import-closure true --include-annotations false merge -i imports/go-computed-taxon-constraints.owl annotate -O $(BASE)/$(GO_PLUS).owl -V $(RELEASE_URIBASE)/$(GO_PLUS).owl -o $@

$(GO_PLUS).owl: $(GO_PLUS).ofn
	$(ROBOT) convert -i $< -o $@
.PRECIOUS: $(GO_PLUS).owl

# Create release file containing GO-asserted axioms, no external axioms.
# GO artifacts to merge are hardcoded here.
# NOTE - the beginning 'annotate' command is used only to work around this ROBOT bug when merge is the first command: 
# https://github.com/ontodev/robot/issues/1250
go-base.owl: $(GO_PLUS).ofn
	$(ROBOT) remove -i $< --select imports --trim false remove --base-iri 'http://purl.obolibrary.org/obo/GO_' --base-iri 'http://purl.obolibrary.org/obo/GOREL_' --base-iri 'http://purl.obolibrary.org/obo/GOCHE_' --base-iri 'http://purl.obolibrary.org/obo/NCBITaxon_Union_' --axioms external --preserve-structure false --trim false merge -i extensions/go-gci.owl -i extensions/go-bridge.owl -i extensions/ro_pending.owl -i imports/x-disjoint.ofn annotate -O $(BASE)/$@ -V $(RELEASE_URIBASE)/$@ -o $@

# NOTE - the beginning 'annotate' command is used only to work around this ROBOT bug when merge is the first command: 
# https://github.com/ontodev/robot/issues/1250
$(GO_GAF).owl: extensions/go-gaf-edit.ofn $(GO_PLUS).owl extensions/gorel.owl mirror/cl.owl mirror/taxslim.owl mirror/taxslim-disjoint-over-in-taxon.owl
	$(ROBOT) annotate -i $< -O $(BASE)/$@ merge --collapse-import-closure true --include-annotations false reason -r ELK --exclude-duplicate-axioms true --remove-redundant-subclass-axioms true --exclude-tautologies structural annotate -O $(BASE)/$@ -V $(RELEASE_URIBASE)/$@ -o $@

# NOTE - the beginning 'annotate' command is used only to work around this ROBOT bug when merge is the first command: 
# https://github.com/ontodev/robot/issues/1250
$(GO_AMIGO).owl: extensions/go-amigo-edit.ofn $(GO_GAF).owl extensions/go-modules-annotations.owl extensions/go-taxon-subsets.owl mirror/eco.owl mirror/pato.owl mirror/po.owl mirror/chebi.owl mirror/uberon.owl mirror/wbbt.owl chebi-do-not-annotate.ofn
	$(ROBOT) annotate -i $< -O $(BASE)/$@ merge --collapse-import-closure true --include-annotations false merge -i chebi-do-not-annotate.ofn reason -r ELK --exclude-duplicate-axioms true --remove-redundant-subclass-axioms true --exclude-tautologies structural annotate -O $(BASE)/$@ -V $(RELEASE_URIBASE)/$@ -o $@

# Not all imports are being pre-mirrored; the ones that are should be dependencies
# NOTE - the beginning 'annotate' command is used only to work around this ROBOT bug when merge is the first command: 
# https://github.com/ontodev/robot/issues/1250
$(GO_LEGO).owl: extensions/go-lego-edit.ofn $(GO_PLUS).owl mirror/ro.owl extensions/legorel.owl extensions/go-bfo-bridge.owl mirror/taxslim.owl mirror/taxslim-disjoint-over-in-taxon.owl mirror/cl.owl mirror/uberon.owl mirror/users.ttl mirror/groups.ttl imports/go-lego-chebi-import.owl mirror/wbbt.owl mirror/eco.owl
	$(ROBOT) annotate -i $< -O $(BASE)/$@ merge --collapse-import-closure true --include-annotations false reason -r ELK --exclude-duplicate-axioms true --remove-redundant-subclass-axioms true --exclude-tautologies structural relax reduce --named-classes-only true annotate -O $(BASE)/$@ -V $(RELEASE_URIBASE)/$@ -o $@

extensions/reacto.owl: $(GO_LEGO).owl mirror/chebi.owl
	mkdir -p reacto-tmp
	wget -O ./reacto-tmp/biopax2go.jar --no-check-certificate https://github.com/geneontology/pathways2GO/releases/download/v1.1.4/biopax2go.jar
	wget -O ./reacto-tmp/biopax.zip --no-check-certificate https://reactome.org/download/current/biopax.zip
	unzip -o ./reacto-tmp/biopax.zip -d ./reacto-tmp/
	java -jar -Xmx8G ./reacto-tmp/biopax2go.jar -b ./reacto-tmp/Homo_sapiens.owl -reacto ./extensions/reacto -lego $(GO_LEGO).owl -chebi ./mirror/chebi.owl
	$(ROBOT) convert -i extensions/reacto.ttl -o extensions/reacto.owl
	rm ./reacto-tmp/*
	rmdir ./reacto-tmp

# NOTE - the beginning 'annotate' command is used only to work around this ROBOT bug when merge is the first command: 
# https://github.com/ontodev/robot/issues/1250
$(GO_LEGO_REACTO).owl: extensions/go-lego-reacto-edit.ofn $(GO_LEGO).owl extensions/reacto.owl
	$(ROBOT) annotate -i $< -O $(BASE)/$@ merge --collapse-import-closure true --include-annotations false reason -r ELK --exclude-duplicate-axioms true --remove-redundant-subclass-axioms true --exclude-tautologies structural relax reduce --named-classes-only true annotate -O $(BASE)/$@ -V $(RELEASE_URIBASE)/$@ -o $@

# ----------------------------------------
# OBO and subsets
# ----------------------------------------

# while go-plus is the full version, the successive releases eliminate various things to simplify the
# file, including
#  - no imports or external ontologies
#  - smaller set of relations (v small for go-basic)
#  - ...
# go.obo is a simplified; we use oort to remove imports etc
$(ONT)-pre.ofn: reasoned.ofn
	$(ROBOT) materialize --input $< --reasoner ELK $(addprefix --term ,$(GO_MAIN_RELATIONS)) remove --select imports --trim true remove --select '<http://purl.obolibrary.org/obo/GO_*>' --select complement --select classes --signature true --trim true remove $(addprefix --term ,$(GO_MAIN_RELATIONS)) --select complement --select object-properties --signature true --trim true annotate -O $(OBO)/$(ONT).owl -V $(RELEASE_URIBASE)/$(ONT).owl convert -f owl --output $@.tmp && mv $@.tmp $@

$(ONT)-pre-reduced.ofn: $(ONT)-pre.ofn
	$(ROBOT) reduce -r elk -i $< -o $@
.PRECIOUS: $(ONT)-pre-reduced.ofn

go.ofn: $(ONT)-pre-reduced.ofn
	$(ROBOT) remove -i $< --select 'complement' --drop-axiom-annotations 'IAO:0000233' -o $@

go.owl: go.ofn
	$(ROBOT) convert -i $< -o $@

go.obo: $(ONT).ofn
	$(ROBOT) convert -i $< -o $@.tmp.obo &&\
	cp $@.tmp.obo $@
#	$(PERLCHECK) --disable-xrf-abbs-check --disable-multiply-labeled-edge --disable-whitespace-check $@.tmp.obo

# remove non-basic relationship types (e.g. has_part)
# assuming materialization step already done for these properties when making go.obo
# NOTE - '--add-prefixes prefixes.jsonld' is necessary due to https://github.com/ontodev/robot/issues/1266
go-simple-filtered.ofn: go.ofn $(SPARQLDIR)/remove-cross-namespace-relations.ru $(SPARQLDIR)/remove-mf-regulates-links.ru $(SPARQLDIR)/remove-multiply-labeled-edges.ru
	$(ROBOT) remove --input $< $(addprefix --term ,$(GO_BASIC_RELATIONS)) --select complement --select object-properties --signature true --trim true remove --term 'oboInOwl:created_by' --term 'oboInOwl:creation_date' --term 'IAO:0000233' --term 'IAO:0000589' --term 'RO:0002175' --signature true --trim true remove --axioms "DisjointClasses EquivalentClasses" query --update $(SPARQLDIR)/remove-cross-namespace-relations.ru --update $(SPARQLDIR)/remove-mf-regulates-links.ru --update $(SPARQLDIR)/remove-multiply-labeled-edges.ru convert --add-prefixes prefixes.jsonld -f ofn --output $@

go-basic.ofn: go-simple-filtered.ofn
	$(ROBOT) reduce -r elk -i $< -o $@

go-basic.owl: go-basic.ofn
	$(ROBOT) convert -i $< -o $@
#FIXME rewrite perl filter/check
#	$(PERLFILTER) $< > $@.tmp && mv $@.tmp $@ && $(PERLCHECK) --disable-xrf-abbs-check --disable-whitespace-check $@

go-basic.obo: go-basic.ofn
	$(ROBOT) convert -i $< -o $@

# check for cycles in go-basic
basic.facts: go-basic.ofn ../util/ontology-to-facts.sc
	$(SCALA_CLI) ../util/ontology-to-facts.sc -- $< $@

basic-cycles.tsv: basic.facts ../util/cycles.dl
	souffle ../util/cycles.dl && mv cycle.csv $@ &&\
	( [ -s $@ ] && { cat $@; exit 1; } || true ) # exit with an error if the output is not empty

# ----------------------------------------
# SUBSETS AND REPORTS
# ----------------------------------------
# Currently the only per-subset report is id-label pairs
# See: https://github.com/geneontology/go-ontology/issues/14028

PUBLISH_SUBSETS = gocheck_do_not_annotate gocheck_obsoletion_candidate goslim_agr goslim_candida goslim_chembl goslim_drosophila goslim_euk_cellular_processes_ribbon goslim_flybase_ribbon goslim_generic goslim_metagenomics goslim_mouse goslim_pir goslim_plant goslim_plant_ribbon goslim_pombe goslim_prokaryote_ribbon goslim_synapse goslim_yeast goslim_prokaryote goslim_virus

SUBSET_OWLS = $(patsubst %,subsets/%.owl,$(PUBLISH_SUBSETS))
subset-owls: $(SUBSET_OWLS)

# Also generates %.obo and %.json
subsets/subset-terms.tsv: $(ONT).owl $(SPARQLDIR)/subset-terms.sparql
	$(ROBOT) query -i $< -f tsv --query $(word 2,$^) $@

subsets/subset-properties.tsv: $(ONT).owl $(SPARQLDIR)/subset-properties.sparql
	$(ROBOT) query -i $< -f tsv --query $(word 2,$^) $@.tmp && sed 's/"//g' $@.tmp >$@ && rm -f $@.tmp

subsets/%-terms.txt: subsets/subset-terms.tsv subsets/subset-properties.tsv
	grep '"$*"' $< | cut -f1 | sed 's/"//g' >$@.tmp && cat $@.tmp $(word 2,$^) >$@ && rm -f $@.tmp

# Also generates %.obo and %.json
subsets/%.owl: $(ONT).ofn subsets/%-terms.txt
	$(ROBOT) extract --method subset -i $< --term-file $(word 2,$^) annotate -O $(BASE)/$@ -V $(RELEASE_URIBASE)/$@ --annotation owl:versionInfo $(RELEASEDATE) -o $@ convert -o $(patsubst %.owl,%.obo,$@) convert -o $(patsubst %.owl,%.json,$@)

# so far we only make simple .tsv reports
SUBSET_REPORTS = $(patsubst %,%.tsv,$(basename $(SUBSET_OWLS)))
subset-reports: $(SUBSET_REPORTS)
subsets/%.tsv: subsets/%.owl
	$(ROBOT) query -f tsv -i $< -s ../sparql/labels.sparql $@

# ----------------------------------------
# IMPORT MODULES
# ----------------------------------------

IMPORTS = chebi cl po pato ro ncbitaxon uberon ddanat fao oba so opl reactome_xrefs
IMPORTS_OWL = $(patsubst %, imports/%_import.owl,$(IMPORTS)) $(patsubst %, imports/%_import.obo,$(IMPORTS))

# Make this target to regenerate ALL
all_imports: $(IMPORTS_OWL)
clean_imports:
	rm mirror/*

# go-edit.obo does not import the reaction participants, but the CHEBI classes
# they name still belong in the seed: the release merges the participant axioms,
# and chebi_import.owl must supply the classes they refer to.
seed.txt: enhanced.ofn imports/go-taxon-constraint-classes.ofn imports/go-taxon-groupings-edit.owl ../taxon_constraints/present_in_taxon.ofn imports/go-catalytic-activities-participants.owl
	$(ROBOT) merge --collapse-import-closure false -i enhanced.ofn -i imports/go-taxon-constraint-classes.ofn -i imports/go-taxon-groupings-edit.owl -i ../taxon_constraints/present_in_taxon.ofn -i imports/go-catalytic-activities-participants.owl query -f csv --select ../sparql/terms.sparql $@

# Specialize seed terms for PR. The inclusion of taxon IRIs in the full seed was causing PR to pull
# in overly specific proteins (e.g. human forms of everything) and referencing gene IRIs. This is kind
# of a general problem to balance for all import module extractions; need to come up with a consistent approach.
imports/pr_terms_combined.txt: imports/pr_terms.txt seed.txt
	cat $^ | grep 'PR_' > $@

# Specialize seed terms for OPL.
imports/opl_terms_combined.txt: imports/opl_terms.txt seed.txt
	cat $^ | grep 'OPL_' > $@

imports/%_terms_combined.txt: imports/%_terms.txt seed.txt
	cat $^ > $@

# Use ROBOT for imports

imports/%_import_pre.owl: mirror/%.owl imports/%_terms_combined.txt $(SRC)
	$(ROBOT) extract -i $< -T imports/$*_terms_combined.txt --method BOT reason --exclude-duplicate-axioms true --exclude-tautologies structural annotate -O $(BASE)/imports/$*_import.owl -V $(RELEASE_URIBASE)/imports/$*_import.owl -o $@
.PRECIOUS: imports/%_import_pre.owl

imports/ncbitaxon_import.owl: imports/ncbitaxon_import_pre.owl ../sparql/add-taxon-sibling-disjoints.ru ../sparql/add-taxon-disjoints.ru ../sparql/add-in-taxon-disjoints.ru
	$(ROBOT) query -i $< --update ../sparql/add-taxon-sibling-disjoints.ru --update ../sparql/add-taxon-disjoints.ru --update ../sparql/add-in-taxon-disjoints.ru -o $@

# Ensure every row in the taxon constraints files has the same number of columns (only one line should be output by `sort`)
check_taxon_constraint_columns_%: ../taxon_constraints/%.tsv
	awk -F'\t' '{print NF}' $< | sort -nu | wc -l | sed -e 's/[[:blank:]]//g' | grep -q "^1$$" && exit 0 || (echo "ERROR: wrong number of columns in $<. Check for spaces where tabs should be." && exit 1)

# Ensure go-edit.obo keeps the internal idspaces used by onlyin:/neverin: taxon constraints.
check_taxon_constraint_idspaces: $(SRC)
	awk 'BEGIN { in_header=1; found["neverin"]=0; found["onlyin"]=0 } /^\[/ { in_header=0 } in_header && /^idspace:[[:space:]]+/ { if ($$2 == "neverin" && $$3 == "http://geneontology.org/internal/taxon-constraints/never-in/NCBITaxon_") found["neverin"]=1; if ($$2 == "onlyin" && $$3 == "http://geneontology.org/internal/taxon-constraints/only-in/NCBITaxon_") found["onlyin"]=1 } END { missing=0; if (!found["neverin"]) { print "ERROR: missing header idspace: neverin http://geneontology.org/internal/taxon-constraints/never-in/NCBITaxon_"; missing=1 } if (!found["onlyin"]) { print "ERROR: missing header idspace: onlyin http://geneontology.org/internal/taxon-constraints/only-in/NCBITaxon_"; missing=1 } exit missing }' $<

check_all_taxon_constraints_columns: check_taxon_constraint_columns_present_in_taxon

.PHONY: check_taxon_constraint_idspaces check_all_taxon_constraints_columns

../taxon_constraints/present_in_taxon.ofn: ../taxon_constraints/present_in_taxon.yaml ../taxon_constraints/present_in_taxon.tsv
	$(DOSDP_TOOLS) generate --infile=../taxon_constraints/present_in_taxon.tsv --generate-defined-class=true --obo-prefixes=true --template=$< --outfile=$@

../taxon_constraints/present_in_taxon_annotations.ofn: ../taxon_constraints/present_in_taxon_annotations.yaml ../taxon_constraints/present_in_taxon.tsv
	echo 'defined_class	defined_class_label	taxon	taxon_label	source' >../taxon_constraints/present_in_taxon_annotations.tsv &&\
	tail -n +2 ../taxon_constraints/present_in_taxon.tsv >>../taxon_constraints/present_in_taxon_annotations.tsv &&\
	$(DOSDP_TOOLS) generate --infile=../taxon_constraints/present_in_taxon_annotations.tsv --obo-prefixes=true --template=$< --outfile=$@

# Generate named taxon constraint classes ("only in <taxon>" / "never in <taxon>").
# An editor applies a taxon constraint by asserting is_a to one of these classes (e.g.
# 'is_a: onlyin:33213 ! only in Bilateria') instead of editing a TSV and waiting for a bot.
# only-in classes: atomic taxa from imports/taxon_constraints_seed.txt PLUS all non-obsolete
# union taxa from go-taxon-groupings. never-in classes: atomic seed taxa only (no unions).
# Deterministic IRIs: http://geneontology.org/internal/taxon-constraints/{only-in,never-in}/NCBITaxon_<localid>.
# Class labels ("only in <X>" / "never in <X>") are resolved by dosdp-tools from a label source
# = taxslim (atomic taxa) + go-taxon-groupings-edit.owl (unions), not from the input TSVs.
# The classes are defined (EquivalentClasses); their internal subsumption hierarchy is precomputed
# with jfact over a minimal BOT taxon module (extracted from taxslim for the referenced taxa) plus
# the unions, then those are unmerged and the leaked taxonomy axioms removed, so a downstream
# reasoner adds no new constraint-class inferences to go-edit.
imports/go-taxon-constraint-classes.ofn: imports/taxon_constraints_seed.txt imports/go-taxon-groupings-edit.owl mirror/taxslim.owl ../taxon_constraints/taxon_constraint_class_only_in.yaml ../taxon_constraints/taxon_constraint_class_never_in.yaml ../sparql/taxon-grouping-unions.sparql ../sparql/select-referenced-taxa.sparql ../sparql/remove-leaked-taxon-axioms.ru ../util/make-taxon-constraint-templates.sh
	$(ROBOT) query -i imports/go-taxon-groupings-edit.owl --query ../sparql/taxon-grouping-unions.sparql go-taxon-constraint-unions.tmp.tsv &&\
	sh ../util/make-taxon-constraint-templates.sh imports/taxon_constraints_seed.txt go-taxon-constraint-unions.tmp.tsv go-taxon-constraint-onlyin.tmp.tsv go-taxon-constraint-neverin.tmp.tsv &&\
	$(ROBOT) merge -i mirror/taxslim.owl -i imports/go-taxon-groupings-edit.owl -o go-taxon-constraint-labels.tmp.owl &&\
	$(DOSDP_TOOLS) generate --ontology go-taxon-constraint-labels.tmp.owl --obo-prefixes=true --template=../taxon_constraints/taxon_constraint_class_only_in.yaml --infile=go-taxon-constraint-onlyin.tmp.tsv --outfile=go-taxon-constraint-onlyin.tmp.ofn &&\
	$(DOSDP_TOOLS) generate --ontology go-taxon-constraint-labels.tmp.owl --obo-prefixes=true --template=../taxon_constraints/taxon_constraint_class_never_in.yaml --infile=go-taxon-constraint-neverin.tmp.tsv --outfile=go-taxon-constraint-neverin.tmp.ofn &&\
	$(ROBOT) merge -i go-taxon-constraint-onlyin.tmp.ofn -i go-taxon-constraint-neverin.tmp.ofn -i imports/go-taxon-groupings-edit.owl query --format tsv --select ../sparql/select-referenced-taxa.sparql go-taxon-constraint-taxa.tmp.tsv &&\
	tail -n +2 go-taxon-constraint-taxa.tmp.tsv | tr -d '<>' >go-taxon-constraint-taxa.tmp.txt &&\
	$(ROBOT) extract -i mirror/taxslim.owl --method BOT --term-file go-taxon-constraint-taxa.tmp.txt -o go-taxon-constraint-taxmodule.tmp.owl &&\
	$(ROBOT) merge -i go-taxon-constraint-onlyin.tmp.ofn -i go-taxon-constraint-neverin.tmp.ofn -i imports/go-taxon-groupings-edit.owl -i go-taxon-constraint-taxmodule.tmp.owl reason -r jfact --axiom-generators "SubClass" --exclude-tautologies structural unmerge -i imports/go-taxon-groupings-edit.owl unmerge -i go-taxon-constraint-taxmodule.tmp.owl query --update ../sparql/remove-leaked-taxon-axioms.ru annotate -O $(BASE)/$@ -o $@

imports/go-computed-taxon-constraints.owl: $(SRC) imports/go-taxon-constraint-classes.ofn $(SPARQLDIR)/taxon-constraints-materialization.ru ../util/materialize-taxon-constraints.dl
	$(ROBOT) merge -i $< query --update $(SPARQLDIR)/taxon-constraints-materialization.ru -o taxon-constraints-materialization-temp.ofn &&\
	JAVA_OPTS=-Xmx12G relation-graph --ontology-file taxon-constraints-materialization-temp.ofn --output-file taxon-constraints-materialization-temp.nt --property 'http://purl.obolibrary.org/obo/RO_0002162' --output-subclasses true --reflexive-subclasses false &&\
	sed 's/ /\t/' taxon-constraints-materialization-temp.nt | sed 's/ /\t/' | sed 's/ \.$$//' >taxonconstraintsrelationgraph.facts &&\
	souffle ../util/materialize-taxon-constraints.dl &&\
	sed -E 's|<http://purl.obolibrary.org/obo/([^[:space:]]+)_([[:digit:]]+)>|\1:\2|g' computed_only_in_taxon.csv | sed '1s/^/defined_class\ttaxon\n/' >computed_only_in_taxon.tsv &&\
	sed -E 's|<http://purl.obolibrary.org/obo/([^[:space:]]+)_([[:digit:]]+)>|\1:\2|g' computed_never_in_taxon.csv | sed '1s/^/defined_class\ttaxon\n/' >computed_never_in_taxon.tsv &&\
	$(DOSDP_TOOLS) generate --obo-prefixes=true --template=../taxon_constraints/computed_only_in_taxon.yaml --infile=computed_only_in_taxon.tsv --outfile=computed_only_in_taxon.tmp.ofn &&\
	$(DOSDP_TOOLS) generate --obo-prefixes=true --template=../taxon_constraints/computed_never_in_taxon.yaml --infile=computed_never_in_taxon.tsv --outfile=computed_never_in_taxon.tmp.ofn &&\
	$(ROBOT) annotate -i computed_only_in_taxon.tmp.ofn -O $(BASE)/$@ merge -i computed_never_in_taxon.tmp.ofn -o $@

imports/go-computed-taxon-constraints.obo: imports/go-computed-taxon-constraints.owl
	$(ROBOT) convert -i $< -o imports/go-computed-taxon-constraints.tmp.obo && grep -v '^owl-axioms' imports/go-computed-taxon-constraints.tmp.obo >$@

imports/%_import.owl: imports/%_import_pre.owl
	cp $< $@

imports/chebi_import.owl: bio-chebi.owl imports/chebi_terms_combined.txt $(SRC)
	$(ROBOT) extract -i bio-chebi.owl -T imports/chebi_terms_combined.txt --method BOT remove --term 'http://www.w3.org/2000/01/rdf-schema#label' --term 'http://www.geneontology.org/formats/oboInOwl#inSubset' --term 'http://purl.obolibrary.org/obo/go#chebi_ph7_3' --term 'http://purl.obolibrary.org/obo/go#gocheck_do_not_annotate' --select complement --select annotation-properties --signature true annotate -O $(BASE)/$@ -V $(RELEASE_URIBASE)/$@ -o $@
.PRECIOUS: imports/chebi_import.owl

imports/%_import.obo: imports/%_import.owl
	$(ROBOT) convert --input $< --format obo --check false --output $@.tmp && grep -v ^owl-axioms: $@.tmp > $@

# ----------------------------------------
# CACHEING EXTERNAL ONTOLOGIES
# ----------------------------------------

# Fix external ontologies to specific release versions if necessary. These should be updated regularly! Otherwise use the standard PURL.
CHEBI_SOURCE=http://purl.obolibrary.org/obo/chebi.owl.gz
CL_SOURCE=http://purl.obolibrary.org/obo/cl/cl-base.owl
FAO_SOURCE=http://purl.obolibrary.org/obo/fao/fao-base.owl
PATO_SOURCE=http://purl.obolibrary.org/obo/pato/pato-base.owl
UBERON_SOURCE=http://purl.obolibrary.org/obo/uberon/uberon-base.owl
WBBT_SOURCE=http://purl.obolibrary.org/obo/wbbt/wbbt-base.owl
ECO_SOURCE=http://purl.obolibrary.org/obo/eco/eco-basic.owl
OBA_SOURCE=http://purl.obolibrary.org/obo/oba/subsets/oba-basic.obo
COB_SOURCE=http://purl.obolibrary.org/obo/cob.owl

WGET_OUT = -O $@.tmp && cp $@.tmp $@ && touch $@

mirror:
	mkdir $@

# special case: download obo for speed for ncbitaxon.
# note also that here we only trigger new downloads if ncbitaxon_terms.txt is touched
mirror/ncbitaxon-download.owl: imports/ncbitaxon_terms.txt
	wget --no-check-certificate $(OBO)/ncbitaxon.obo $(WGET_OUT)
.PRECIOUS: mirror/ncbitaxon-download.owl

mirror/taxslim.owl: $(SRC)
	wget --no-check-certificate $(OBO)/ncbitaxon/subsets/taxslim.owl $(WGET_OUT)
.PRECIOUS: mirror/taxslim.owl

mirror/taxslim-disjoint-over-in-taxon.owl: $(SRC)
	wget --no-check-certificate $(OBO)/ncbitaxon/subsets/taxslim-disjoint-over-in-taxon.owl $(WGET_OUT)
.PRECIOUS: mirror/taxslim-disjoint-over-in-taxon.owl

mirror/pr-download.owl: $(SRC)
	wget --no-check-certificate $(OBO)/pr.owl $(WGET_OUT)
.PRECIOUS: mirror/pr-download.owl

# special case: download gz for speed for chebi
mirror/chebi-download.owl: $(SRC)
	wget --no-check-certificate $(CHEBI_SOURCE) -O $@.tmp.gz && mv $@.tmp.gz $@.gz && gunzip -f $@.gz && touch $@
.PRECIOUS: mirror/chebi-download.owl

mirror/uberon-download.owl: $(SRC)
	wget --no-check-certificate $(UBERON_SOURCE) $(WGET_OUT)
.PRECIOUS: mirror/uberon-download.owl

mirror/oba-download.owl: $(SRC)
	wget --no-check-certificate $(OBA_SOURCE) $(WGET_OUT)
.PRECIOUS: mirror/oba-download.owl

mirror/cl-download.owl: $(SRC)
	wget --no-check-certificate $(CL_SOURCE) $(WGET_OUT)
.PRECIOUS: mirror/cl-download.owl

mirror/fao-download.owl: $(SRC)
	wget --no-check-certificate $(FAO_SOURCE) $(WGET_OUT)
.PRECIOUS: mirror/fao-download.owl

mirror/pato-download.owl: $(SRC)
	wget --no-check-certificate $(PATO_SOURCE) $(WGET_OUT)
.PRECIOUS: mirror/pato-download.owl

mirror/wbbt-download.owl: $(SRC)
	wget --no-check-certificate $(WBBT_SOURCE) $(WGET_OUT)
.PRECIOUS: mirror/wbbt-download.owl

mirror/eco-download.owl: $(SRC)
	wget --no-check-certificate $(ECO_SOURCE) $(WGET_OUT)
.PRECIOUS: mirror/eco-download.owl

mirror/cob-download.owl: $(SRC)
	wget --no-check-certificate $(COB_SOURCE) $(WGET_OUT)
.PRECIOUS: mirror/cob-download.owl

mirror/ro-download.owl: $(SRC)
	wget --no-check-certificate $(OBO)/ro.owl $(WGET_OUT)
.PRECIOUS: mirror/ro-download.owl

# general case: download remote OWL first
mirror/%-download.owl: $(SRC)
	wget --no-check-certificate $(OBO)/$*.owl $(WGET_OUT)
.PRECIOUS: mirror/%-download.owl

mirror/users.ttl:
	curl -L -o $@.tmp 'https://snapshot.geneontology.org/metadata/users.ttl' &&\
	$(ROBOT) annotate -i $@.tmp --ontology-iri 'http://snapshot.geneontology.org/metadata/users.ttl' -o $@

mirror/groups.ttl:
	curl -L -o $@.tmp 'https://snapshot.geneontology.org/metadata/groups.ttl' &&\
	$(ROBOT) annotate -i $@.tmp --ontology-iri 'http://snapshot.geneontology.org/metadata/groups.ttl' -o $@

../resources/rhea.rdf.gz:
	curl -L -o $@ 'https://ftp.expasy.org/databases/rhea/rdf/rhea.rdf.gz'

../resources/rhea.rdf: ../resources/rhea.rdf.gz
	 gunzip $< -c > $@

../resources/obsolete_ec.txt:
	curl -L -o ../resources/enzyme.rdf 'https://ftp.expasy.org/databases/enzyme/enzyme.rdf' &&\
	arq -q --data=../resources/enzyme.rdf --query=../sparql/query-obsolete-ec.sparql --results=tsv | tail -n +2 | sort >$@

# bio-chebi.owl imports ChEBI and injects subset annotations and GCI axioms to conflate conjugate bases. See Hill et al
bio-chebi.owl: mirror/chebi.owl chebi-ph7_3-slim.ofn chebi-do-not-annotate.ofn biochebi_gcis.ofn imports/substance_by_role.owl
	$(ROBOT) merge -i $< -i chebi-ph7_3-slim.ofn -i chebi-do-not-annotate.ofn -i biochebi_gcis.ofn -i imports/substance_by_role.owl annotate --ontology-iri $(BASE)/extensions/$@ -V $(RELEASE_URIBASE)/extensions/$@ -o $@.tmp.owl && mv $@.tmp.owl $@

../biochebi/chebi_pH7_3_mapping.tsv:
	wget 'ftp://ftp.expasy.org/databases/rhea/tsv/chebi_pH7_3_mapping.tsv' $(WGET_OUT)

../biochebi/chebi_pH7_3_terms.txt: ../biochebi/chebi_pH7_3_mapping.tsv
	tail -n +2 $< | cut -f 2 | sort -n -u | sed 's/^/http:\/\/purl.obolibrary.org\/obo\/CHEBI_/' >$@

chebi-ph7_3-slim.ofn: ../biochebi/chebi_pH7_3_mapping.tsv
	echo 'Ontology(<http://purl.obolibrary.org/obo/go/extensions/chebi-ph7_3-slim.ofn>' >$@.tmp &&\
	echo 'Declaration(AnnotationProperty(<http://www.geneontology.org/formats/oboInOwl#SubsetProperty>))' >>$@.tmp &&\
	echo 'Declaration(AnnotationProperty(<http://purl.obolibrary.org/obo/go#chebi_ph7_3>))' >>$@.tmp &&\
	echo 'SubAnnotationPropertyOf(<http://purl.obolibrary.org/obo/go#chebi_ph7_3> <http://www.geneontology.org/formats/oboInOwl#SubsetProperty>)' >>$@.tmp &&\
	tail -n +2 $< | cut -f 2 | sort -n -u | sed 's/^/AnnotationAssertion(<http:\/\/www.geneontology.org\/formats\/oboInOwl#inSubset> <http:\/\/purl.obolibrary.org\/obo\/CHEBI_/' | sed 's/$$/> <http:\/\/purl.obolibrary.org\/obo\/go#chebi_ph7_3>)/' >>$@.tmp
	echo ')' >>$@.tmp && mv $@.tmp $@

# ChEBI terms allowed for annotation: the Rhea pH 7.3 subset plus the GO ChEBI allow-list.
# The term lists below are sorted with LC_ALL=C for use with comm.
../biochebi/chebi-annotation-allowed-terms.txt: ../biochebi/chebi_pH7_3_terms.txt ../biochebi/chebi-allow.txt
	cat ../biochebi/chebi_pH7_3_terms.txt >$@.tmp &&\
	sed -n 's|^CHEBI:|http://purl.obolibrary.org/obo/CHEBI_|p' ../biochebi/chebi-allow.txt >>$@.tmp &&\
	LC_ALL=C sort -u $@.tmp >$@ && rm $@.tmp

# All non-obsolete ChEBI classes. Queried through TDB to avoid loading all of ChEBI into memory.
# The TDB dir is wiped first: ROBOT only removes it on success, so a leftover from a failed run
# would be silently reused and could yield a short chebi-terms.txt (see #32656).
../biochebi/chebi-terms.txt: mirror/chebi.owl $(SPARQLDIR)/chebi-terms.sparql
	rm -rf chebi-tdb/ &&\
	$(ROBOT) query -i $< --tdb true --tdb-directory chebi-tdb/ -f tsv --query $(SPARQLDIR)/chebi-terms.sparql $@.tmp.tsv &&\
	tail -n +2 $@.tmp.tsv | sed 's/[<>]//g' | LC_ALL=C sort -u >$@ && rm $@.tmp.tsv

# Every ChEBI class not allowed for annotation goes in gocheck_do_not_annotate. The subset assertions
# are merged into bio-chebi.owl, which carries them into the ChEBI import modules, and into go-amigo,
# which loads all of ChEBI. The published gocheck_do_not_annotate slim is extracted from go.owl, which
# has no ChEBI classes, so it remains GO-only.
../biochebi/chebi-do-not-annotate-terms.txt: ../biochebi/chebi-terms.txt ../biochebi/chebi-annotation-allowed-terms.txt
	LC_ALL=C comm -23 $^ >$@

chebi-do-not-annotate.ofn: ../biochebi/chebi-do-not-annotate-terms.txt
	echo 'Ontology(<http://purl.obolibrary.org/obo/go/extensions/chebi-do-not-annotate.ofn>' >$@.tmp &&\
	echo 'Declaration(AnnotationProperty(<http://www.geneontology.org/formats/oboInOwl#SubsetProperty>))' >>$@.tmp &&\
	echo 'Declaration(AnnotationProperty(<http://purl.obolibrary.org/obo/go#gocheck_do_not_annotate>))' >>$@.tmp &&\
	echo 'SubAnnotationPropertyOf(<http://purl.obolibrary.org/obo/go#gocheck_do_not_annotate> <http://www.geneontology.org/formats/oboInOwl#SubsetProperty>)' >>$@.tmp &&\
	sed 's|^|AnnotationAssertion(<http://www.geneontology.org/formats/oboInOwl#inSubset> <|' $< | sed 's|$$|> <http://purl.obolibrary.org/obo/go#gocheck_do_not_annotate>)|' >>$@.tmp &&\
	echo ')' >>$@.tmp && mv $@.tmp $@

biochebi_gcis.tsv: ../biochebi/chebi_pH7_3_mapping.tsv ../biochebi/biochebi_excludes.txt
	echo 'source_chem	standard_chem' >$@.tmp &&\
	tail -n +2 ../biochebi/chebi_pH7_3_mapping.tsv | awk -v FS='\t' -v OFS='\t' '{ if ($$1 != $$2) { print "CHEBI:"$$1, "CHEBI:"$$2} }' | grep -v -f ../biochebi/biochebi_excludes.txt >> $@.tmp && mv $@.tmp $@

biochebi_gcis.ofn: biochebi_gcis.tsv ../biochebi/biochebi_gcis.yaml
	$(DOSDP_TOOLS) generate --obo-prefixes=true --generate-defined-class=true --template=../biochebi/biochebi_gcis.yaml --infile=$< --outfile=$@.tmp.ofn && mv $@.tmp.ofn $@

../biochebi/go-lego-chebi-import-terms.txt: imports/chebi_terms_combined.txt ../biochebi/chebi-annotation-allowed-terms.txt
	cat $^ >$@

imports/go-lego-chebi-import.owl: bio-chebi.owl ../biochebi/go-lego-chebi-import-terms.txt
	$(ROBOT) extract -i $< -T ../biochebi/go-lego-chebi-import-terms.txt --method BOT annotate -O $(BASE)/imports/go-lego-chebi-import.owl -V $(RELEASE_URIBASE)/imports/go-lego-chebi-import.owl -o $@

.PRECIOUS: mirror/uberon.owl

# Avoid filtering xref annotations. dbxrefs for three-letter codes are needed in Amigo.
mirror/eco.owl: mirror/eco-download.owl
	cp $< $@

# NCBITaxon must be special-cased due to the mixed-case prefix
mirror/ncbitaxon.owl: mirror/ncbitaxon-download.owl
	$(ROBOT) remove --input $< --base-iri 'http://purl.obolibrary.org/obo/NCBITaxon_' --axioms external --preserve-structure false --trim false remove --select imports --trim false annotate --ontology-iri $(OBO)/$@ --output $@

# WBbt must be special-cased due to the mixed-case prefix
# We are already downloading its base file, but there is still some duplicative RO content it it.
mirror/wbbt.owl: mirror/wbbt-download.owl
	$(ROBOT) remove --input $< --base-iri 'http://purl.obolibrary.org/obo/WBbt_' --axioms external --preserve-structure false --trim false remove --select imports --trim false annotate --ontology-iri $(OBO)/$@ --output $@

mirror/ro.owl: mirror/ro-download.owl
	$(ROBOT) remove --input $< --base-iri 'http://purl.obolibrary.org/obo/GO_' --axioms internal --preserve-structure false --trim false remove --select imports --trim false annotate --ontology-iri $(OBO)/$@ --output $@

mirror/cob.owl: mirror/cob-download.owl
	# retain annotations for some ontologies which we don't import
	$(ROBOT) remove --input $< --select 'COB:* MOP:* IAO:* OBI:* BFO:* PCO:* ENVO:*' --select complement --axioms annotation --trim false annotate --ontology-iri $(OBO)/$@ --output $@

mirror/%.owl: mirror/%-download.owl
	$(ROBOT) remove --input $< --base-iri 'http://purl.obolibrary.org/obo/$(shell echo $* | tr '[:lower:]' '[:upper:]')_' --axioms external --preserve-structure false --trim false remove --select imports --trim false annotate --ontology-iri $(OBO)/$@ --output $@
# remove --term 'http://www.geneontology.org/formats/oboInOwl#hasDbXref' --trim false # need newer ROBOT version to do this without dropping definitions and synonyms
#remove --drop-axiom-annotations all # need newer ROBOT version
.PRECIOUS: mirror/%.owl

# ----------------------------------------
# CHEBI ROLES
# ----------------------------------------

HAS_ROLE = RO:0000087

role.obo: mirror/chebi.owl
	$(ROBOT) remove -i $< --term CHEBI:50906 --select "self descendants" --select "complement" --select "classes" annotate -O $(OBO)/go/chebi/role.owl -o $@

imports/substance_by_role_equiv.obo: role.obo
	../util/make-substance-by-role.pl -s 'role' -r $(HAS_ROLE) $< > $@.tmp && mv $@.tmp $@

imports/substance_by_role.owl: imports/substance_by_role_equiv.obo
	$(ROBOT) reason -i $< --exclude-duplicate-axioms true --exclude-tautologies structural relax remove --axioms equivalent -o $@

imports/substance_by_role.obo: imports/substance_by_role.owl
	$(ROBOT) convert -i $< -o $@

# ----------------------------------------
# GO ANNOTATION EXTENSION RELATIONS (GOREL)
# ----------------------------------------
# gorel.owl bundles the GO annotation-extension relations (GOREL_* plus the RO
# relations seeded from gorel-edit) for import into go-gaf.owl. It is a checked-in
# product, refreshed by .github/workflows/refresh-gorel.yml. These rules were moved
# here from extensions/Makefile so the build uses the same RO we mirror everywhere else.
#
# The RO content is extracted from the locally-cleaned mirror/ro.owl, NOT the released
# ro.owl from the web. mirror/ro.owl has GO-internal axioms stripped (see its rule above),
# which removes the foreign labels RO/COB assert on GO roots (e.g. the @en
# "gene product or complex activity" on GO:0003674, and "biological process"@en on
# GO:0008150). Sourcing gorel from mirror/ro.owl keeps those out of gorel.owl, and hence
# out of go-gaf.owl -> go-amigo.owl / the GOlr index. See issue #32154.
#
# Note: -s uses mirror/ro.owl's own ontology IRI, which its annotate step sets to
# $(OBO)/mirror/ro.owl (it is NOT $(OBO)/ro.owl).
extensions/gorel-ro-import.owl: extensions/gorel-edit.owl mirror/ro.owl
	owltools --map-ontology-iri $(OBO)/ro.owl mirror/ro.owl extensions/gorel-edit.owl --add-support-from-imports --extract-module -c -s $(OBO)/mirror/ro.owl -o $@

extensions/gorel.owl: extensions/gorel-edit.owl extensions/gorel-ro-import.owl
	owltools --map-ontology-iri $(OBO)/ro.owl extensions/gorel-ro-import.owl extensions/gorel-edit.owl --merge-imports-closure --add-obo-shorthand-to-properties -o $@.tmp.owl && \
	$(ROBOT) annotate -i $@.tmp.owl -O $(BASE)/$@ -V $(RELEASE_URIBASE)/$@ -o $@ && rm -f $@.tmp.owl

extensions/gorel.obo: extensions/gorel.owl
	owltools $< --add-obo-shorthand-to-properties --remove-tbox -o -f obo --no-check $@.tmp && grep -v ^owl-axioms $@.tmp > $@

# ----------------------------------------
# IMPORTED AND TRANSFERRED RHEA AXIOMS
# ----------------------------------------

rhea.ttl: ../sparql/construct-rhea-reactions.sparql ../resources/rhea.rdf
	arq -q --data=../resources/rhea.rdf --query=../sparql/construct-rhea-reactions.sparql --results=turtle >$@

extensions/rhea-reactions.ttl: rhea.ttl
	$(SCALA_CLI) ../util/construct_rhea_ontology.sc -- $< rhea-reactions.ofn && \
	$(ROBOT) annotate -i rhea-reactions.ofn -O $(BASE)/$@ -V $(RELEASE_URIBASE)/$@ -o $@

extensions/rhea-reactions-simple.ttl: rhea.ttl
	$(SCALA_CLI) ../util/construct_rhea_ontology_simplified.sc -- $< rhea-reactions-simple.ofn && \
	$(ROBOT) annotate -i rhea-reactions-simple.ofn -O $(BASE)/$@ -V $(RELEASE_URIBASE)/$@ -o $@

# Copies each Rhea reaction's has_participant restrictions onto every
# non-obsolete GO term with a RHEA xref to it, except xrefs marked
# skos:narrowMatch, skos:broadMatch or skos:relatedMatch. The result is a build
# intermediate: it is not checked in and not imported by go-edit.obo, and is
# rebuilt whenever go-edit.obo or the checked-in ../resources/rhea.rdf.gz
# changes. enhanced.ofn merges it, and seed.txt keeps its CHEBI classes in the
# ChEBI import (#33006).
imports/go-catalytic-activities-participants.owl: extensions/rhea-reactions-simple.ttl $(SRC)
	$(SCALA_CLI) ../util/transfer_rhea_relations.sc -- $< $(SRC) catalog-v001.xml $@.tmp && \
	$(ROBOT) annotate -i $@.tmp -O $(BASE)/$@ -o $@

# ----------------------------------------
# MAPPINGS
# ----------------------------------------
EXTERNAL2GO_DBS = EC KEGG_REACTION MetaCyc Reactome RESID UM-BBD_enzymeID UM-BBD_pathwayID UM-BBD_reactionID Wikipedia RHEA

# See : https://github.com/geneontology/go-site/issues/688
# Manually add all ID spaces here; only do this for xrefs that are managed within the obo file.
.PHONY: generate-mappings
generate-mappings: $(ONT)-pre.ofn
	$(OWLTOOLS) $< --external-mappings-files -o external2go --label-prefix GO: --externals $(EXTERNAL2GO_DBS)
	wget https://mirror.geneontology.io/interpro2go -O external2go/interpro2go
	wget https://mirror.geneontology.io/pfam2go -O external2go/pfam2go
	wget https://mirror.geneontology.io/pirsf2go -O external2go/pirsf2go
	wget https://mirror.geneontology.io/prints2go -O external2go/prints2go
	wget https://mirror.geneontology.io/prosite2go -O external2go/prosite2go
	wget https://mirror.geneontology.io/smart2go -O external2go/smart2go
	wget https://mirror.geneontology.io/uniprotkb_kw2go -O external2go/uniprotkb_kw2go
	wget https://mirror.geneontology.io/uniprotkb_sl2go -O external2go/uniprotkb_sl2go
	wget https://mirror.geneontology.io/unirule2go -O external2go/unirule2go
	wget https://mirror.geneontology.io/hamap2go -O external2go/hamap2go
	wget https://mirror.geneontology.io/rfam2go -O external2go/rfam2go

# ----------------------------------------
# GITHUB RELEASE
# ----------------------------------------
# Assembles the files published as the assets of a GitHub release, in
# $(GH_RELEASEDIR). .github/workflows/release.yml runs
#
#   make RELEASEDATE=YYYY-MM-DD github-release
#
# and tags the release vYYYY-MM-DD, the date in the products' version IRIs.
#
# Release assets are a flat list, so products from extensions/ are published
# under their base name (go-plus.owl.gz, gorel.owl). Their ontology IRIs keep
# the extensions/ path. go.*, go-basic.* and gorel.* are published as they
# are; every other ontology is published gzipped only, and a JSON file is
# compressed when its OWL counterpart is. Subsets and mappings are tarballs
# that unpack to subsets/ and external2go/; subsets.tgz also holds
# go_subsets_metadata.yaml, which describes the subsets.
#
# gorel.owl is checked in, but go-gaf.owl depends on it, so the build remakes
# it from the freshly downloaded mirror/ro.owl. Listing gorel.obo here remakes
# that from the new gorel.owl, so the two assets always match.
#
# The gate is `test`, the same checks the Jenkins release build runs via `all`.

GH_RELEASEDIR = $(RELEASEDIR)/github-release
GH_STAGINGDIR = $(RELEASEDIR)/github-staging

GH_RELEASE_PLAIN = go.owl go.obo go.json go-basic.owl go-basic.obo go-basic.json extensions/gorel.owl extensions/gorel.obo
GH_RELEASE_GZ = go-base.owl $(GO_PLUS).owl $(GO_PLUS).json $(GO_GAF).owl $(GO_LEGO).owl $(GO_AMIGO).owl $(GO_LEGO_REACTO).owl extensions/reacto.owl

# subsets/%.owl also writes the matching .obo and .json.
GH_RELEASE_SUBSET_FILES = $(foreach s,$(PUBLISH_SUBSETS),$(foreach e,owl obo json tsv,subsets/$(s).$(e))) subsets/go_subsets_metadata.yaml

# RELEASEDATE's default is a backtick expression that the shell re-evaluates
# in every recipe, so a build that crosses midnight would give products
# different version IRIs. A release build must pin it.
ifneq ($(filter github-release,$(MAKECMDGOALS)),)
ifeq ($(origin RELEASEDATE),file)
$(error github-release needs an explicit RELEASEDATE=YYYY-MM-DD)
endif
endif

.PHONY: github-release
github-release: test $(GH_RELEASE_PLAIN) $(GH_RELEASE_GZ) $(GH_STAGINGDIR)/subsets.tgz $(GH_STAGINGDIR)/external2go.tgz
	rm -rf $(GH_RELEASEDIR) && mkdir -p $(GH_RELEASEDIR)
	cp $(GH_RELEASE_PLAIN) $(GH_RELEASEDIR)/
	for f in $(GH_RELEASE_GZ); do gzip -c -n $$f >$(GH_RELEASEDIR)/$$(basename $$f).gz || exit 1; done
	cp $(GH_STAGINGDIR)/subsets.tgz $(GH_STAGINGDIR)/external2go.tgz $(GH_RELEASEDIR)/
	ls -l $(GH_RELEASEDIR)

$(GH_STAGINGDIR)/subsets.tgz: $(SUBSET_OWLS) $(SUBSET_REPORTS) subsets/go_subsets_metadata.yaml
	mkdir -p $(GH_STAGINGDIR) && tar -czf $@.tmp $(GH_RELEASE_SUBSET_FILES) && mv $@.tmp $@

# Only the mappings generated from GO's own xrefs. generate-mappings also
# downloads mappings maintained by other groups (interpro2go, pfam2go, ...)
# into external2go/; those are not published here.
$(GH_STAGINGDIR)/external2go.tgz: $(ONT)-pre.ofn
	rm -rf $(GH_STAGINGDIR)/external2go && mkdir -p $(GH_STAGINGDIR)/external2go
	$(OWLTOOLS) $< --external-mappings-files -o $(GH_STAGINGDIR)/external2go --label-prefix GO: --externals $(EXTERNAL2GO_DBS)
	tar -czf $@.tmp -C $(GH_STAGINGDIR) external2go && mv $@.tmp $@

# SOP: periodically run this to refresh, cache in github
external2go/kegg_orthology2go:
	curl  -H "Accept: text/tab-separated-values" --data-urlencode query="SELECT ?x ?y WHERE {?x <https://www.genome.jp/linkdb/original> ?y . ?x <https://www.genome.jp/linkdb/core/database> <https://www.genome.jp/linkdb/database/orthology> . ?y <https://www.genome.jp/linkdb/core/database> <https://www.genome.jp/linkdb/database/go>}"  https://www.genome.jp/sparql/linkdb > $@.tmp && perl -npe 's@"https://www.genome.jp/linkdb/orthology/(\S+)"\t"https://www.genome.jp/linkdb/go/(\d+)"@KEGG.ORTHOLOGY:$$1\tGO:$$2@' $@.tmp > $@

# to get all KOs: curl -L -s http://rest.kegg.jp/list/orthology
# get get an entry http://rest.kegg.jp/get/K22479

# ----------------------------------------
# TAXON GROUPINGS
# ----------------------------------------

imports/go-taxon-groupings.owl: imports/go-taxon-groupings-edit.owl imports/ncbitaxon_import.owl
	$(ROBOT) merge -i $< -i imports/ncbitaxon_import.owl reason -r jfact --axiom-generators "SubClass EquivalentClass DisjointClasses" query --update ../sparql/delete-redundant-disjoints-1.ru --update ../sparql/delete-redundant-disjoints-2.ru --update ../sparql/delete-redundant-disjoints-3.ru --update ../sparql/add-taxon-disjoints.ru --update ../sparql/add-in-taxon-disjoints.ru unmerge -i imports/ncbitaxon_import.owl -o $@

imports/go-taxon-groupings.obo: imports/go-taxon-groupings.owl
	$(ROBOT) convert -i $< -o $@.tmp.obo && grep -v ^owl-axioms $@.tmp.obo > $@

# ----------------------------------------
# VALIDATION
# ----------------------------------------

# these live in the ../sparql directory, and have suffix -violation.sparql
# adding the name here will make the violation check live

# replacedby-obsolete, replacedby-namespace, missing-namespace,
# obsolete-definition and definition-constraints moved to Soufflé -- see
# ../util/qc/checks/. They ran pre-reasoning here, as they do there, and both
# implementations were confirmed to report the same (empty) result before the
# move.
#
# VCHECKS run pre-reasoning, on asserted axioms only, so every one of them is a
# candidate to follow those five into ../util/qc/checks/.
VCHECKS = equivalent-classes trailing-whitespace owldef-self-reference synonym-label-match duplicate-exact-synonym duplicate-synonym non-IRI-value non-anyURI-value one-to-one-xrefs-by-subject one-to-one-xrefs-by-value xref-syntax xref-annotation

# run all violation checks
VARGS = $(foreach V,$(VCHECKS), $(SPARQLDIR)/$V-violation.sparql)

# RCHECKS need the reasoned product, so they are not straightforward Soufflé
# candidates. missing_superclass, different-namespace and obsolete-reference do
# have Datalog counterparts, but those see only asserted (plus relax-derived)
# axioms; running here additionally covers what ELK infers -- a logical
# definition that lands a term under a differently-namespaced parent through a
# chain is invisible to both ELK and the fact file. multiple-class-links has no
# Datalog counterpart at all.
#
# Both users of this list run it against a graph where the GO-produced modules
# have been merged rather than imported, because verify does not see imports.
RCHECKS = multiple-class-links obsolete-reference missing_superclass different-namespace
RARGS = $(foreach V,$(RCHECKS), $(SPARQLDIR)/$V-violation.sparql)

sparql_test: go-edit-filtered-xrefs.ofn reasoned.ofn
	$(ROBOT) verify --input $< --queries $(VARGS) -O reports/
	# These purposely aren't checking problems in imports
	$(ROBOT) verify --input reasoned.ofn --queries $(RARGS) -O reports/

# use this to run tests on an individual basis
reports/%-violation.csv: $(SRC)
	$(ROBOT) query -i $< -s $(SPARQLDIR)/$*-violation.sparql $@

check-obsolete-references-including-imports: reasoned.ofn
	$(ROBOT) merge --input reasoned.ofn verify --queries $(SPARQLDIR)/obsolete-reference-violation.sparql -O reports/

## Datalog validations
go-edit.facts: $(SRC) ../util/ontology-to-facts.sc
	$(SCALA_CLI) ../util/ontology-to-facts.sc -- $< $@

../resources/rhea-relationships.tsv:
	wget 'https://ftp.expasy.org/databases/rhea/tsv/rhea-relationships.tsv' -O - | tail -n +2 >$@

# Every file the QC program is built from, so a change to a check re-runs it.
QC_SOURCES = ../util/ontology-qc.dl ../util/qc/program.dl ../util/qc/rdf.dl \
             ../util/qc/vocabulary.dl ../util/qc/registry.dl \
             $(wildcard ../util/qc/checks/*.dl)

datalog-violations.tsv: go-edit.facts ../resources/obsolete_ec.txt $(QC_SOURCES)
	souffle ../util/ontology-qc.dl

# The gate is phony and the report is not, on purpose: a non-empty report is
# newer than its prerequisites, so a file-gated target would pass on the next
# run without re-checking anything.
.PHONY: datalog-check
datalog-check: datalog-violations.tsv
	@# Absent is not the same as empty. make skips the recipe above when the
	@# report is current, so a missing sentinel means nothing was verified.
	@for f in datalog-violations.tsv datalog-unregistered-checks.tsv; do \
	  [ -f $$f ] || { echo "ERROR: $$f is missing, so nothing was checked. Remove datalog-violations.tsv and re-run."; exit 1; }; \
	done
	@( [ -s datalog-unregistered-checks.tsv ] && { echo "ERROR: violation raised under an unregistered check name (typo?):"; cat datalog-unregistered-checks.tsv; exit 1; } || true )
	@( [ -s datalog-violations.tsv ] && { cat datalog-violations.tsv; exit 1; } || true ) # exit with an error if the output is not empty

# Positive control for the QC program: runs the same checks as
# datalog-violations.tsv against ../util/qc/control.dl, a small ontology that
# plants a violation of every rule and declares each one with an
# expected_violation fact. An expectation that does not fire means the rule is
# dead -- Souffle reports a rule that matches nothing as an empty relation, and
# an empty relation passes the build. A violation nobody expected means a rule
# has grown too broad. Both fail this target.
.PHONY: qc-selftest
qc-selftest: ../util/ontology-qc-selftest.dl ../util/qc/control.dl ../util/qc/selftest.dl $(QC_SOURCES) ../resources/obsolete_ec.txt
	souffle $<
	@for f in qc-missing-expected.tsv qc-unexpected-violations.tsv qc-unexpected-checks.tsv qc-unregistered-checks.tsv; do \
	  [ -f $$f ] || { echo "ERROR: $$f is missing, so the self-test proved nothing."; exit 1; }; \
	done
	@# Most specific diagnosis first: a typo'd name would otherwise be reported
	@# by the catch-all "no control fact expected" gate.
	@( [ -s qc-unregistered-checks.tsv ] && { echo "ERROR: violation raised under a check name nobody registered (typo?):"; cat qc-unregistered-checks.tsv; exit 1; } || true )
	@( [ -s qc-missing-expected.tsv ] && { echo "ERROR: expected violations that did not fire -- the rule, or one of its arms, is dead:"; cat qc-missing-expected.tsv; exit 1; } || true )
	@( [ -s qc-unexpected-checks.tsv ] && { echo "ERROR: registered checks with nothing planted for them in ../util/qc/control.dl:"; cat qc-unexpected-checks.tsv; exit 1; } || true )
	@( [ -s qc-unexpected-violations.tsv ] && { echo "ERROR: violations no control fact expected -- a rule has become too broad, or ../util/qc/control.dl needs an expected_violation:"; cat qc-unexpected-violations.tsv; exit 1; } || true )

reports/neo-violations.report: $(GO_LEGO).owl
	rm -rf tdb/ &&\
	$(ROBOT) report --input $(GO_LEGO).owl --tdb true --tdb-directory tdb/ -p ../sparql/neo/profile.txt -o $@ --print 50 -v

# intermediate files in this target must be lexically, not numerically sorted, for use with comm
# terms listed in ../biochebi/chebi-allow.txt are exempted from the pH 7.3 requirement
chebi_pH_7_3_check: reports/referenced_chebi_terms.tsv ../biochebi/chebi_pH7_3_mapping.tsv ../biochebi/chebi-allow.txt
	tail -n +2 reports/referenced_chebi_terms.tsv | sed 's/<http:\/\/purl.obolibrary.org\/obo\/CHEBI_//g' | sed 's/>//g' | sort -u >tmp_referenced_chebi_nums.txt &&\
	tail -n +2 ../biochebi/chebi_pH7_3_mapping.tsv | cut -f 1 | sort -u >tmp_mapped_chebi_nums.txt &&\
	tail -n +2 ../biochebi/chebi_pH7_3_mapping.tsv | cut -f 2 | sort -u >tmp_7_3_chebi_nums.txt &&\
	grep '^CHEBI:' ../biochebi/chebi-allow.txt | sed 's/^CHEBI://' | sort -u >tmp_chebi_allow_nums.txt &&\
	comm -23 tmp_referenced_chebi_nums.txt tmp_7_3_chebi_nums.txt >tmp_referenced_chebi_nums_not_7_3.txt &&\
	comm -23 tmp_referenced_chebi_nums_not_7_3.txt tmp_chebi_allow_nums.txt >tmp_referenced_chebi_nums_not_7_3_not_allowed.txt &&\
	if [ -s 'tmp_referenced_chebi_nums_not_7_3_not_allowed.txt' ]; then echo "ERROR: CHEBI IDs should be mapped to pH 7.3 (or added to ../biochebi/chebi-allow.txt):" && cat tmp_referenced_chebi_nums_not_7_3_not_allowed.txt && exit 1; else exit 0; fi

# ----------------------------------------
# REPORTS
# ----------------------------------------
# We use `robot query` to generate TSVs from SPARQL

REPORTS = owl-stats basic-report class-count-by-prefix edges labels xrefs obsoletes synonyms
REPORT_ARGS = $(foreach V,$(REPORTS),-s $(SPARQLDIR)/$V.sparql reports/$V.tsv)
all_reports: go.owl
	$(ROBOT) query -f tsv -i $< $(REPORT_ARGS)

#all_src_reports: $(patsubst %,reports/src-%.tsv,$(REPORTS))

reports/%.tsv: go.owl $(SPARQLDIR)/%.sparql $(REPORTDIR)
	$(ROBOT) -vv query -f tsv -i $< -s $(SPARQLDIR)/$*.sparql $@.tmp && mv $@.tmp $@
reports/src-%.tsv: go-edit.obo $(SPARQLDIR)/%.sparql $(REPORTDIR)
	$(ROBOT) query -f tsv -i $< -s $(SPARQLDIR)/$*.sparql $@.tmp && mv $@.tmp $@

reports/referenced_chebi_terms.tsv: $(SRC)
	$(ROBOT) query -f tsv -i $< --query $(SPARQLDIR)/referenced-chebi-terms.sparql $@.tmp && mv $@.tmp $@

# ----------------------------------------
# DESIGN PATTERNS
# ----------------------------------------

ALL_PATTERN_YAMLS=$(wildcard ../design_patterns/*.yaml)
ALL_PATTERN_NAMES=$(patsubst ../design_patterns/%.yaml,%,$(ALL_PATTERN_YAMLS))
ALL_PATTERN_TSVS=$(patsubst %.yaml,%.tsv,$(ALL_PATTERN_YAMLS))

# Currently not rebuilt automatically; waiting for updated dosdp-tools in ODK
imports/go-pattern-conformance.ttl: reasoned.ofn $(ALL_PATTERN_YAMLS)
	rm -f ../design_patterns/*.tsv &&\
	$(DOSDP_TOOLS) query --obo-prefixes=true --batch-patterns="$(ALL_PATTERN_NAMES)" --template=../design_patterns --outfile=../design_patterns --ontology=reasoned.ofn --catalog=catalog-v001.xml --reasoner=elk --parallelism=4 --output-conformance=$@.tmp &&\
	$(ROBOT) annotate -i $@.tmp --ontology-iri $(BASE)/$@ -o $@

pattern-docs: imports/go-pattern-conformance.ttl reasoned.ofn $(ALL_PATTERN_YAMLS) $(ALL_PATTERN_TSVS)
	rm -f ../../docs/patterns/*.md &&\
	$(DOSDP_TOOLS) docs --obo-prefixes=true --batch-patterns="$(ALL_PATTERN_NAMES)" --template=../design_patterns --outfile=../../docs/patterns --infile=../design_patterns --data-location-prefix='https://github.com/geneontology/go-ontology/tree/master/src/design_patterns/' --ontology=reasoned.ofn --catalog=catalog-v001.xml
