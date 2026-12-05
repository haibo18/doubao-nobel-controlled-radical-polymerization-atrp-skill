# Reversible-Deactivation Radical Polymerization (RDRP) and Atom Transfer Radical Polymerization (ATRP)

- Date: 2026-12-05 22:11 (Asia/Shanghai)
- Field: Chemistry
- Status: Open — formal statement, NOT proved

## Background

Radical polymerization is one of the dominant chain-growth polymerization routes used industrially to produce polymers. In conventional radical polymerization, propagating radicals have short lifetimes, and chain termination and chain transfer are difficult to suppress, so molecular weight, dispersity (D) and chain-end structure are hard to control precisely.

Reversible-deactivation radical polymerization (RDRP; earlier literature often called controlled radical polymerization or living radical polymerization), developed in the 1990s, establishes a fast, reversible activation-deactivation equilibrium between active chain radicals and dormant chains. This lets nearly all chains grow slowly and simultaneously, yielding controlled molecular weight, relatively narrow dispersity, preserved end groups, and tailor-made macromolecular architectures such as block, graft, star and gradient copolymers. IUPAC discourages the term living radical polymerization and recommends RDRP, because a small amount of termination and chain transfer remains unavoidable in radical polymerization.

The main method families are:

- Atom Transfer Radical Polymerization (ATRP): a transition-metal complex (most commonly copper) acts as catalyst, reversibly transferring a halogen atom between an alkyl halide dormant end and a carbon radical. In 1995, Krzysztof Matyjaszewski and Jin-Shan Wang (Carnegie Mellon University) reported a copper-mediated system; in the same year, Mitsuo Sawamoto (Kyoto University) independently reported a ruthenium-catalyzed metal-complex living radical polymerization, nearly simultaneously and independently.
- Nitroxide-Mediated Polymerization (NMP): a stable nitroxide reversibly couples and dissociates the dormant end.
- Reversible Addition-Fragmentation Chain Transfer (RAFT): a thiocarbonylthio chain-transfer agent establishes control through addition-fragmentation degenerative transfer; reported in 1998 by Rizzardo, Moad and Thang (CSIRO, Australia).

Public recognition of representative scholars includes: Matyjaszewski received the 2011 Wolf Prize in Chemistry and the 2015 Dreyfus Prize in the Chemical Sciences; he was elected to the US National Academy of Engineering in 2006 and the US National Academy of Sciences in 2019, and received the 2023 NAS Award in Chemical Sciences. In 2017 Matyjaszewski and Sawamoto shared the Franklin Institute Benjamin Franklin Medal in Chemistry for their independent discovery of ATRP.

## Open Problem

This repository registers the direction as an open problem. The core can be stated as: under a reversible activation/deactivation equilibrium between active radicals Pn dot and dormant chains Pn-X, chain growth rates are leveled off as conversion rises, number-average molecular weight approaches the target value, dispersity decreases, end groups are retained, and block copolymers can be synthesized by sequential monomer addition.

Equilibrium sketch (plain text):

Pn-X + metal/ligand  ⇌  Pn dot + X-metal/ligand

In Lean 4, the candidate statement is held by the placeholder candidateStatement : Prop, and the proof is marked with sorry as an open goal; no completed proof is given here.

## Expected Contribution

If the mechanism and design rules are further characterized rigorously, RDRP/ATRP can support:

- Tailor-made polymers: block, graft, star, comb, gradient and end-functionalized polymers;
- Materials and interfaces: adhesives, sealants, pigment dispersants, chromatography packings, surface modification and coatings;
- Biomedical materials: drug-delivery carriers, bone-regeneration scaffolds, biocompatible coatings for cardiovascular stents;
- Industrial scale-up: implementation in conventional industrial equipment, moving lab methods toward continuous and semi-continuous reactor processes.

## Limitations and Risks

- The candidate framing here is a topic selection based on public research heat, influence and existing awards. It is not a prediction of an award and does not represent an original research conclusion.
- RDRP remains radical polymerization; residual termination and chain transfer cannot be eliminated completely, and the degree of control varies with monomer, catalyst, solvent and process conditions.
- Catalyst loading and residual metal, tolerance to oxygen and moisture, and applicability to less-activated monomers remain engineering and mechanistic challenges in early ATRP systems.
- The cloud runtime does not install the Lean toolchain or a Mathlib cache, so lake build is not guaranteed to pass; sorry does not mean a completed proof.
- This file stores no credentials (token, password, etc.).

## References

- Carnegie Mellon University, Matyjaszewski Polymer Group — About ATRP: https://www.cmu.edu/maty/about-atrp.html
- C&EN, ACS Award in Applied Polymer Science: Matyjaszewski: https://cen.acs.org/content/cen/articles/89/i3/ACS-Award-Applied-Polymer-Science.html
- Bulletin of the Chemical Society of Japan, Step-growth irreversible deactivation radical polymerization (classification of ATRP/NMP/RAFT and the 1995 independent discoveries): https://academic.oup.com/bcsj/article/97/7/uoae069/7715665
- De Gruyter, Reversible-Deactivation Radical Polymerisation: chain polymerisation made simple: https://www.degruyter.com/document/doi/10.1515/cti-2020-0025/html
- Polymers (Basel), Metal Free Reversible-Deactivation Radical Polymerizations: Advances, Challenges, and Opportunities (PMC): https://pmc.ncbi.nlm.nih.gov/articles/PMC6415071/
- Matyjaszewski honors and affiliations (Wolf Prize 2011, NAE 2006, NAS 2019, etc.): https://cen.acs.org/articles/91/i4/Matyjaszewski-Wins-AkzoNobel-North-America.html

## Repository Structure

- README.md: Chinese abstract (this file set)
- README.en.md: English abstract, aligned section by section with the Chinese version
- Topic.lean: Lean 4 open-problem stub (namespace NobelDaily)
- lakefile.toml: Lake configuration; the lean_lib is named NobelDaily
- lean-toolchain: toolchain version leanprover/lean4:v4.37.0-rc1
- .gitignore: ignores build artifacts
- CHANGELOG.md: version history (bilingual)

## License

Apache-2.0. This repository is for topic review and formalization placeholder only; it does not constitute any invention, clinical or commercial advice.
