######################
Terminology guidelines
######################

Instance libraries for terminologies follow schemas from the openMINDS controlledTerms module, which share a common conceptual structure.

To ensure consistency across terminology instance libraries, the following additional guidelines apply. 
Individual terminologies may be subject to further specifications or exceptions.

Expected fields
===============

- Each instance contribution should define a ``name`` and a ``definition``.
- Where preferred sources are defined for a terminology, corresponding cross-references and/or ontology identifiers should be provided (see below).

Field conventions
=================

Name and identifier
-------------------

- The ``"@id"`` label is derived from the ``name`` field.
- Avoid abbreviations as primary names unless explicitly agreed.

Definition
----------

- Use a single-sentence structure: ``"A/An [superordinate class] [connector] [distinguishing characteristic(s) and/or function]."``.
- Aim for ≤ 20 words where possible.
- Do not restate the name of the term.
- Avoid circular definitions.
- Ensure the definition differentiates the term from others within the same class.
- Include only essential characteristics.
- Avoid characteristics that are not universally applicable. If essential, explicitly qualify them (e.g., using "typically").
- Avoid examples unless explicitly agreed.
- Cite external sources when quoting or adapting definitions.

Description
-----------

- Provide a standalone summary complementing the definition.
- Do not repeat the definition.
- Aim for at least 3 sentences and fewer than 300 words, where possible.
- Include examples where helpful.
- Cite external sources when quoting or adapting content.

Synonyms
--------

- Use exact synonyms, including commonly used abbreviations.

Ontologies and cross-references
-------------------------------

- Reference matching `InterLex`_ terms where available (as preferred or additional ontology identifiers).
- Reference matching `INCF KnowledgeSpace`_ entries where available (as preferred or additional cross-references).
- Use preferred ontology and cross-reference sources as specified for the respective terminology (see below).
- Do not duplicate preferred ontology identifiers or cross-references among the respective additional ones.

Terminology-specific conventions
================================

Preferred ontology sources
--------------------------

Use the following preferred ontology sources instead of InterLex
for the respective terminologies:

- `UBERON`_: AgeCategory, AnatomicalCavity, ExternalBodyRegion,
  MuscularStructure, NervousSystemStructure, Organ,
  OrganismSubstance, OrganismSystem, OrganSystemStructure,
  SkeletalStructure, TissueStructure, VascularStructure.
- `NCBI Taxonomy`_: BiologicalOrder, Species.
- `PATO`_: BiologicalSex, Laterality.
- `ChEBI`_: ChemicalMixtureType.
- `MONDO`_: Disease, DiseaseModel.
- `PSO`_: PublicationStatus.
- `GOCC`_: SubcellularEntity.
- `STATO`_: TypeOfUncertainty.
- `UO`_: UnitOfMeasurement.

Preferred cross-reference sources
---------------------------------

Use the following preferred cross-reference sources instead of
INCF KnowledgeSpace for the respective terminologies:

- `Schema.org`_: ActionStatusType.
- `PubChem`_: ChemicalMixtureType, MolecularEntity.
- `Wikidata`_: ProgrammingLanguage, SovereignState, SupranationalBody.


.. _instance libraries: https://openminds.docs.om-i.org/en/latest/instance_libraries.html
.. _issue tracker: https://github.com/openMetadataInitiative/openMINDS_instances/issues
.. _linking openMINDS library instances: https://openminds.docs.om-i.org/en/latest/shared/getting_started/connecting_openMINDS_instances.html#linking-openminds-library-instances
.. _InterLex: https://scicrunch.org/scicrunch/interlex/search
.. _INCF KnowledgeSpace: https://knowledge-space.org/
.. _instance statistics: https://openmetadatainitiative.github.io/openMINDS_instances/
.. _UBERON: https://www.ebi.ac.uk/ols4/ontologies/uberon
.. _NCBI Taxonomy: https://www.ncbi.nlm.nih.gov/datasets/taxonomy/
.. _PATO: https://www.ebi.ac.uk/ols4/ontologies/pato
.. _ChEBI: https://www.ebi.ac.uk/chebi/
.. _MONDO: https://www.ebi.ac.uk/ols4/ontologies/mondo
.. _PSO: https://sparontologies.github.io/pso/current/pso.html
.. _GOCC: https://amigo.geneontology.org/amigo/search/ontology
.. _STATO: https://www.ebi.ac.uk/ols4/ontologies/stato
.. _UO: https://www.ebi.ac.uk/ols4/ontologies/uo
.. _Schema.org: https://schema.org/docs/full.html
.. _PubChem: https://pubchem.ncbi.nlm.nih.gov/
.. _Wikidata: https://www.wikidata.org/wiki/Special:Search
