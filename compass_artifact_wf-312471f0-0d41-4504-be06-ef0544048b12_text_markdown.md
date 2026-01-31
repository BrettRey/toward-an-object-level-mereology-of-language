# Mereology and linguistics: Part-whole relations from phoneme to discourse

The formal study of part-whole relations—**mereology**—provides a rigorous framework for analyzing how linguistic entities decompose into constituents, yet its application reveals fundamental tensions between classical mereological axioms and the complex, often non-extensional structures of natural language. This report examines mereological theory and its applications across all levels of linguistic analysis, identifying both productive insights and significant challenges that push toward non-classical frameworks.

## Classical extensional mereology established the formal foundations

Stanisław Leśniewski coined "mereology" in 1927, developing it as a **nominalistic alternative to set theory** for mathematical foundations. Unlike set-theoretic membership, which is non-transitive, Leśniewski's parthood relation is transitive: if *a* is part of *b* and *b* is part of *c*, then *a* is part of *c*. Henry Leonard and Nelson Goodman reformulated this system in "The Calculus of Individuals and Its Uses" (*Journal of Symbolic Logic*, 1940), which became the primary vehicle through which mereology entered Anglo-American philosophy.

Classical Extensional Mereology (CEM) is built from a primitive binary predicate 'P' (parthood) with the following core axioms:

**Reflexivity** (P.1): Everything is part of itself—*Pxx*. This treats identity as an improper (limiting) case of parthood.

**Transitivity** (P.2): Any part of any part of a thing is itself part of that thing—*(Pxy ∧ Pyz) → Pxz*. If my finger is part of my hand and my hand part of my body, my finger is part of my body.

**Antisymmetry** (P.3): Two distinct things cannot be part of each other—*(Pxy ∧ Pyx) → x=y*. This rules out mereological loops.

**Weak Supplementation** (P.4): If *x* is a proper part of *y*, then *y* has another part disjoint from *x*. This captures the intuition that a whole cannot decompose into a single proper part.

**Strong Supplementation** (P.5): If *y* is not part of *x*, then *y* has some part disjoint from *x*. This generates the crucial **extensionality theorem**: composite objects with identical proper parts are identical.

**Unrestricted Fusion** (P.15): For any non-empty condition φ, there exists a fusion of all the φs. This controversial principle entails the existence of arbitrary mereological sums—even the fusion of your nose and the Eiffel Tower. David Lewis (*Parts of Classes*, 1991) defended this on grounds of "ontological innocence," while Kathrin Koslicki (*The Structure of Objects*, 2008) and Peter van Inwagen (*Material Beings*, 1990) reject it.

Major variants include **atomistic mereology** (everything has atomic parts—mereological simples) versus **atomless mereology** (everything divides infinitely—what Lewis called "gunk"); **extensional versus intensional mereology** (whether same parts entail same whole); and **locative mereology** (how parthood interacts with spatial location, developed by Roberto Casati and Achille Varzi in *Parts and Places*, 1999).

## Syntactic constituency partially resembles mereological structure

The question of whether syntactic constituents are "parts" of phrases in the mereological sense receives its most explicit treatment in **David Adger's** *Mereological Syntax* (MIT Press, 2024) and **Edith Moravcsik's** chapter "Syntax" in the *Handbook of Mereology* (Burkhardt et al., eds., Philosophia Verlag, 2017). Moravcsik argues that mereological analysis "resolves a paradox: it allows for something to be viewed as both 'one' and 'many' at the same time." She defines constituent structure as syntactic mereological structure, identifying symptoms of syntactic wholes: joint recurrence across sentences, joint replaceability by pro-forms, joint omissibility, and adjacency of parts.

Adger draws on **hylomorphic pluralistic mereology** from philosophers Kit Fine and Kathrin Koslicki rather than classical extensional mereology. His key innovations include introducing **Subjoin** as an operation that "takes two objects and makes one of them part of the other," using **dimensions of parthood** to differentiate complement relations from specifier relations, and providing **multiparthood** (multidominance) where a single object can be part of multiple larger objects. Under this framework, the relationship between a VP and its NP complement is genuinely mereological—the NP is a proper part of the VP, specifically a "1-part" (complement) distinguished from "2-parts" (specifiers).

Several problems challenge straightforward mereological analysis of syntax:

**Overlap and multiple motherhood** create difficulties. In sentences like *Jill expects him to succeed*, the pronoun "him" belongs simultaneously to the main clause and the subordinate clause. This violates CEM's extensionality principle, though Adger's multiparthood handles it naturally.

**Discontinuous constituents** pose severe challenges. German separable verbs like *ankommen* split in main clauses (*Sie kommt an*), creating non-contiguous verb constituents. Geoffrey Huck and Almerindo Ojeda's *Discontinuous Constituency* (Syntax and Semantics vol. 20, Academic Press, 1987) remains the foundational treatment. Solutions include multi-level structure (underlying adjacency, surface separation) and HPSG's SLASH features for tracking gaps.

**Functional versus material parts** represent perhaps the deepest problem. The "subject" of a clause is a grammatical function—a relational notion—not simply a string of words. HPSG and LFG handle this via valence features (SUBJ, COMPS) distinct from constituent structure itself. Explicit mereological theorization of this distinction remains lacking, though medieval philosopher Walter Burley's distinction between functional parts (*secundum formam*) and material parts (*De toto et parte*) anticipates the issue.

## Non-concatenative morphology severely challenges spatial mereology

Standard concatenative morphology maps naturally onto simple mereological structures: **[un-[happy]]** analyzes as a two-part structure where root and prefix are proper parts whose fusion is the whole word. However, non-concatenative morphology disrupts this picture fundamentally.

**Root-and-pattern morphology** in Semitic languages presents the clearest challenge. John McCarthy's foundational work—"A Prosodic Theory of Nonconcatenative Morphology" (*Linguistic Inquiry* 12, 1981) and *Prosodic Morphology* (with Alan Prince, 1986)—introduced multi-tier representations. In Arabic, the root √k-t-b yields forms like *kataba* (he wrote), *kutiba* (it was written), *kitāb* (book). The consonantal root and vowel pattern are **not spatially contiguous parts**—they interleave. McCarthy's autosegmental analysis places consonants on one tier (k-t-b as root morpheme), vowels on another (a-a as vocalic morpheme), with a CV template (CVCVC) as prosodic morpheme. From a mereological perspective, the surface word is a composition of these morphemes, but the **parts are not spatially discrete substrings**—they interpenetrate.

**Infixation** poses similar problems. In Tagalog, the infix *-um-* appears after the first consonant of the base: *sulat* (write) → *s⟨um⟩ulat* (will write). The morpheme boundary interrupts the stem. If the stem is a whole with parts, how can a morpheme be inserted inside another morpheme?

**Suprasegmental morphology**—tone as a morpheme in many African languages—presents extreme challenges. A tonal morpheme has no segmental content; it modifies pitch pattern on existing syllables without adding material. If a morpheme doesn't add physical material, is it a "part" in any meaningful sense? This pushes toward understanding morphological parts as **features or functions** rather than material substrings.

Theoretical responses include **Realizational Morphology** (Gregory Stump, 2001; Stephen Anderson, 1992), where morphemes are operations on representations rather than pieces—abandoning spatial mereology for morphology; and **Word-based Morphology** (Mark Aronoff, 1976), treating words as wholes related by analogical patterns rather than constructed from morphemic parts.

## Phonological hierarchy exhibits quasi-mereological structure with critical divergences

The prosodic hierarchy developed by Elisabeth Selkirk (1978, 1984) and Marina Nespor and Irene Vogel (*Prosodic Phonology*, Foris, 1986) organizes phonological constituents into nested levels: **Utterance > Intonational Phrase > Phonological Phrase > Prosodic Word > Foot > Syllable > Mora**. The **Strict Layer Hypothesis** embodies quasi-mereological constraints: "A given nonterminal unit of the prosodic hierarchy Xp is composed of one or more units of the immediately lower category, Xp-1."

This resembles stratified mereology with **apparent transitivity violations**: parthood seems intransitive across non-adjacent levels (moras are parts of syllables, syllables of feet, but moras aren't typically "parts" of feet in the same sense). Level-bounded phonological rules reference specific levels, not transitive parthood chains.

**Feature geometry**, established by George N. Clements ("The Geometry of Phonological Features," *Phonology Yearbook* 2, 1985), organizes features hierarchically under class nodes (Laryngeal, Supralaryngeal, Place, Manner). Are features "parts" of segments in a mereological sense? Features are constituent components, segments are individuated by feature bundles, and features can spread or delete independently. However, **non-additivity** (two segments sharing identical features may differ), the **extensionality problem** (the words 'no' and 'on' have the same letter-parts but are distinct), and the fact that feature geometry encodes **dominance** rather than mereological inclusion all argue against classical interpretation.

**Autosegmental phonology** (Goldsmith, 1976, 1990) poses the most fundamental challenge. Phonological representations consist of multiple linear sequences (tiers) connected by **association lines**. The central mereological challenge concerns **non-bijective mappings**: a single High tone can associate to multiple syllables (spreading), and multiple tones can associate to a single syllable (contour tones). Classical mereology assumes parts are uniquely localized within wholes, but in autosegmental phonology, a single tone is simultaneously "part of" multiple syllables while remaining a single entity.

**Floating tones**—morphemes containing only tonal specification without segmental content—create entities that are not part of any larger phonological structure until they "dock." This resembles potential parts awaiting composition, for which standard mereology provides no clear framework.

Association lines themselves constitute a **novel relation** that is neither parthood nor constituency nor identity—rather, a co-realization relation indicating simultaneous articulation without mereological fusion. This suggests phonological structure may require non-mereological primitives.

## Semantic mereology provides the most developed linguistic application

Godehard Link's "The Logical Analysis of Plurals and Mass Terms: A Lattice-theoretical Approach" (in *Meaning, Use, and Interpretation of Language*, De Gruyter, 1983) established the foundational framework. Champollion and Brasoveanu (2022) describe it as "one of the most influential works in formal semantics." Link proposes that the domain of individuals forms a **complete join semi-lattice** with partial ordering ≤ᵢ (individual parthood) and a join operation ⊔ mapping pairs of individuals to their mereological sum. Plurals denote sums: "the cats" denotes the mereological fusion of all individual cats. The ***-operator** applies to a set and outputs its upward closure under sum formation.

Link's crucial innovation is the **i-part versus m-part distinction**. **I-parts** (individual parts) operate in the domain of countable individuals—atomic, used for plurals and count nouns. "John and Mary" has i-parts John and Mary. **M-parts** (material parts) operate in the domain of quantities/matter—non-atomic, used for mass nouns. "The water" has m-parts as various portions. This two-sorted ontology addresses how the same physical stuff can be conceptualized differently: "The ring is new, but the gold it is made of is old."

**Fred Landman** extended Link's framework significantly. His "Groups" papers (*Linguistics and Philosophy* 12, 1989) introduce the **group formation operator (↑)** that "groups" a plurality into a single atomic entity: ↑{john, mary} is a group atom distinct from the sum john⊔mary. This handles collective versus distributive readings: "John and Mary are a happy couple" (collective) versus "John and Mary are happy" (distributive). His *Events and Plurality: The Jerusalem Lectures* (Kluwer, 2000) unifies neo-Davidsonian event semantics with Boolean semantics for plurals. His most recent *Iceberg Semantics for Mass Nouns and Count Nouns* (Springer, 2020) distinguishes "neat" mass nouns (furniture) from "mess" mass nouns (water).

**Event semantics** extends mereological analysis to the verbal domain. Emmon Bach's "The Algebra of Events" (*Linguistics and Philosophy* 9, 1986) applies Link's lattice-theoretic treatment: "Events are to processes as objects are to masses." Manfred Krifka's work (1989, 1992, 1998) demonstrates how **aspectual composition operates through homomorphisms**: the telicity of VPs depends on mapping relations between object structure and event structure. "Eat an apple" (quantized object → quantized event) is telic; "eat apples" (cumulative object → cumulative event) is atelic.

Whether **semantic composition itself is mereological** remains contested. The dominant view holds composition is **functional, not mereological**—function application (Heim & Kratzer 1998) rather than fusion. However, NP conjunction is genuinely mereological: ⟦John and Mary⟧ = j ⊔ m.

## Classical mereology faces four systematic challenges in linguistics

**Non-extensionality** presents the deepest challenge. Classical mereology's extensionality principle—same parts entail same whole—fails for linguistic structures. "Dog-house" and "house-dog" contain identical morphemes but differ; "The cat chased the dog" and "The dog chased the cat" have identical words but differ. Kit Fine (1999, 2010) develops non-extensional mereology with multiple compositional operations beyond mere fusion. His **hylomorphism** holds that material things are compounds of matter and form—the same matter can compose different wholes via different formal principles. Kathrin Koslicki (2008) proposes that objects are **structured wholes** with both material and formal parts: "it is integral to the existence and identity of an object... that its parts exhibit a certain manner of arrangement." The formal part specifies structure that differentiates otherwise identical aggregates.

**Functional versus material parts** create a fundamental conceptual divide. The "subject" is a grammatical function, not just a string. Friederike Moltmann (*Parts and Wholes in Semantics*, Oxford, 1997) argues that part-whole structure involves "not just a relation among parts, but also structure and more generally conditions of integrity (and functional role)." She demonstrates that transitivity of parthood depends on integration: a page is part of a book, a book part of a library, but a page is intuitively not part of the library—because books are integrated wholes. This suggests linguistics needs **two notions of parthood**: constituency (material) and grammatical relations (functional).

**Gradient membership and fuzzy boundaries** challenge CEM's crisp part-whole relations. Linguistic categories exhibit prototype effects (auxiliary verbs, determiners have fuzzy edges). Lech Polkowski's *Approximate Reasoning by Parts: An Introduction to Rough Mereology* (Springer, 2011) develops a notion of **"part to a degree"**: "Rough Mereology : Mereology = Fuzzy Set Theory : Set Theory." Aaron Cotnoir and Achille Varzi (*Mereology*, Oxford, 2021) discuss Boolean semantics for mereological indeterminacy allowing incomparable degrees of parthood.

**Temporal/procedural aspects** pose problems because speech unfolds in time while classical mereology is atemporal. Theodore Sider's four-dimensionalism (*Four-Dimensionalism*, Oxford, 2001) treats objects as "space-time worms" with temporal parts. A spoken sentence could have temporal parts (initial phonemes, middle, final). Paul Hovda's "Tensed Mereology" (*Journal of Philosophical Logic* 42, 2013) develops three-dimensionalist mereology with temporally relativized parthood.

## Key philosophical and linguistic literature spans multiple traditions

Peter Simons' *Parts: A Study in Ontology* (Clarendon Press, 1987) remains "the standard book on mereology" (Timothy Williamson), developing **Minimal Mereology** as a viable alternative to full classical mereology. Achille Varzi's "Mereology" entry in the *Stanford Encyclopedia of Philosophy* provides the authoritative survey. Aaron Cotnoir and Achille Varzi's *Mereology* (Oxford, 2021) is the definitive contemporary treatment with explicit philosophy of language applications.

In linguistics, Lucas Champollion and Manfred Krifka's "Mereology" chapter in *The Cambridge Handbook of Formal Semantics* (2016) covers applications to the nominal and verbal domains. Champollion's *Parts of a Whole: Distributivity as a Bridge Between Aspect and Measurement* (Oxford, 2017) develops mereological approaches to verbal aspect. Salvatore Florio and David Nicolas defend mereological approaches to plurals against plural logic critics in "Plurals and Mereology" (*Journal of Philosophical Logic*, 2021).

Notably, **explicit applications of mereology to phonology are essentially absent** from the literature—this represents a significant gap. Similarly, construction grammar and CGEL-style functional grammar have not systematically engaged with formal mereology despite implicit part-whole assumptions throughout their architectures.

## HPC theory and mereology may synthesize through construction grammar

Richard Boyd's Homeostatic Property Cluster theory (1988, 1991, 1999) treats natural kinds as defined not by necessary-and-sufficient conditions but by **clusters of co-occurring properties** maintained by homeostatic mechanisms. Kinds exhibit inherent vagueness; membership is gradient based on property clustering.

JTM Miller's "Words, Species, and Kinds" (*Metaphysics* 3, 2020) explicitly argues word-kinds are HPC kinds: "Words have projectible properties because stable mechanisms cause... repeated clusters of properties." The word 'table' clusters semantic content ⟨table⟩, phonetic form /ˈteɪb(ə)l/, and orthography 't-a-b-l-e', maintained by linguistic norms, learning, and communicative pressures.

The synthesis of HPC with mereology creates a **double-fuzzy problem**: if linguistic wholes are HPC kinds (gradient membership) AND their parts are also HPC kinds, we face nested gradience. This remains theoretically underexplored, but several approaches seem promising:

Polkowski's rough mereology already handles "part to a degree." If x is part of y to degree d₁, and y is an HPC kind with membership degree d₂, then x's contribution to y might combine these degrees.

Koslicki's formal parts could encode homeostatic mechanisms. The formal part specifies what property types are required and how they must be arranged—making the HPC mechanism itself a mereological part of the kind.

**Construction grammar** (Adele Goldberg 1995, 2006; William Croft 2001) provides the natural testing ground. Constructions are form-meaning pairings at various levels of abstraction; they exhibit prototype effects and gradient membership; complex constructions have sub-constructions as parts—but those parts are also potentially HPC kinds. The synthesis: a construction C is simultaneously an HPC kind (property clustering maintained by usage patterns) and a mereological whole (composed of sub-constructions as parts) whose parts are themselves HPC kinds with gradient membership.

Matthew Slater's "stable property cluster" refinement (2015) may better suit linguistics: constructions might be stable without requiring causal mechanisms in the strict biological sense.

## Conclusion

Mereology offers powerful formal tools for analyzing linguistic structure, with its most successful applications in **plural and mass noun semantics** (Link, Landman, Krifka) and increasingly in **syntax** (Adger). However, classical extensional mereology proves inadequate for natural language: **non-extensionality** (same parts, different wholes), **functional versus material parthood**, **gradient category membership**, and **temporal unfolding** all demand either non-classical variants or supplementary theoretical machinery.

The most productive path forward likely involves **Koslicki-style structured mereology** (distinguishing formal from material parts), **rough mereology** (allowing degrees of parthood), and integration with **HPC theory** (allowing gradient kind membership). Construction grammar—with its explicit commitment to prototype categories, form-function pairings, and usage-based mechanisms—provides the ideal empirical domain for testing such synthesis.

Key gaps remain: phonological mereology is essentially unexplored; the formal part/material part distinction awaits systematic linguistic theorization; and the interaction between mereological parthood and HPC-style gradient membership requires explicit formal treatment. These represent significant opportunities for interdisciplinary work connecting formal ontology, philosophy of language, and theoretical linguistics.

---

**Primary sources cited:**

- Adger, D. (2024). *Mereological Syntax*. MIT Press.
- Bach, E. (1986). "The Algebra of Events." *Linguistics and Philosophy* 9: 5-16.
- Boyd, R. (1991). "Realism, Anti-Foundationalism and the Enthusiasm for Natural Kinds." *Philosophical Studies* 61: 127-148.
- Casati, R. & Varzi, A. (1999). *Parts and Places*. MIT Press.
- Champollion, L. & Krifka, M. (2016). "Mereology." In *Cambridge Handbook of Formal Semantics*, pp. 369-388.
- Clements, G.N. (1985). "The Geometry of Phonological Features." *Phonology Yearbook* 2: 225-252.
- Cotnoir, A.J. & Varzi, A. (2021). *Mereology*. Oxford University Press.
- Fine, K. (1999). "Things and Their Parts." *Midwest Studies in Philosophy* 23: 61-74.
- Fine, K. (2010). "Towards a Theory of Part." *Journal of Philosophy* 107: 559-589.
- Goldberg, A. (2006). *Constructions at Work*. University of Chicago Press.
- Goldsmith, J.A. (1990). *Autosegmental and Metrical Phonology*. Blackwell.
- Koslicki, K. (2008). *The Structure of Objects*. Oxford University Press.
- Krifka, M. (1998). "The Origins of Telicity." In Rothstein (ed.), *Events and Grammar*, pp. 197-235.
- Landman, F. (1989). "Groups, I & II." *Linguistics and Philosophy* 12: 559-605, 723-744.
- Landman, F. (2000). *Events and Plurality*. Kluwer.
- Leonard, H. & Goodman, N. (1940). "The Calculus of Individuals." *Journal of Symbolic Logic* 5: 45-55.
- Lewis, D. (1991). *Parts of Classes*. Blackwell.
- Link, G. (1983). "The Logical Analysis of Plurals and Mass Terms." In *Meaning, Use, and Interpretation of Language*, pp. 302-323.
- McCarthy, J. (1981). "A Prosodic Theory of Nonconcatenative Morphology." *Linguistic Inquiry* 12: 373-418.
- Miller, J.T.M. (2020). "Words, Species, and Kinds." *Metaphysics* 3(1).
- Moltmann, F. (1997). *Parts and Wholes in Semantics*. Oxford University Press.
- Moravcsik, E. (2017). "Syntax." In *Handbook of Mereology*, pp. 544-547.
- Nespor, M. & Vogel, I. (1986). *Prosodic Phonology*. Foris.
- Polkowski, L. (2011). *Approximate Reasoning by Parts*. Springer.
- Simons, P. (1987). *Parts: A Study in Ontology*. Clarendon Press.
- Sider, T. (2001). *Four-Dimensionalism*. Oxford University Press.
- Varzi, A. (2016). "Mereology." *Stanford Encyclopedia of Philosophy*.