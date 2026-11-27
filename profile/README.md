# Sigman Lab · University of Utah

We are a physical organic chemistry group in the Department of Chemistry at the University of Utah.
We combine experiments, computation and data science to understand how catalysts work, and we use
what we learn to design better catalysts and reactions. Much of our work builds statistical models
that link molecular descriptors to reaction outcomes such as selectivity and yield. The code here
is the toolkit behind that work, plus the code and data for our papers.

🌐 **Website:** https://www.sigmanlab.com

---

## 🧰 Tools

| Tool | What it does | Please cite |
|---|---|---|
| [**HT_TSs_Opt**](https://github.com/SigmanGroup/HT_TSs_Opt) | High-throughput generation, optimization and featurization of transition states and catalytic intermediates, with MLR and active-learning modeling | [*Nature* **2026**, *651*, 637](https://www.nature.com/articles/s41586-026-10239-7) |
| [**GetProperties**](https://github.com/SigmanGroup/GetProperties) | Automated collection and processing of molecular properties from Gaussian jobs (parallel version of [Get_Properties](https://github.com/SigmanGroup/Get_Properties)) | [Zenodo](https://doi.org/10.5281/zenodo.10651726) |
| [**SMART-molecular-descriptors**](https://github.com/SigmanGroup/SMART-molecular-descriptors) | SMART probe pockets and cavity-specific steric descriptors | [*Digit. Discov.* **2025**, *4*, 451](https://doi.org/10.1039/D4DD00329B) |
| [**kraken**](https://github.com/SigmanGroup/kraken) | The updated Kraken workflow for phosphine ligand descriptors | [*J. Am. Chem. Soc.* **2022**, *144*, 1205](https://doi.org/10.1021/jacs.1c09718) |
| [**Threshold**](https://github.com/SigmanGroup/Threshold) | Finds single-parameter thresholds in reaction data | [*Science* **2021**, *374*, 301](https://doi.org/10.1126/science.abj4213) |
| [**Multi-Threshold-Analysis-Public**](https://github.com/SigmanGroup/Multi-Threshold-Analysis-Public) | Decision-tree classification of active and inactive compounds from descriptors | [*Eur. J. Org. Chem.* **2024**, *27*, e202400428](https://doi.org/10.1002/ejoc.202400428) |
| [**Multiobjective_Optimization**](https://github.com/SigmanGroup/Multiobjective_Optimization) | Multi-objective optimization with bisphosphine ligand parameters | [*J. Am. Chem. Soc.* **2023**, *145*, 110](https://doi.org/10.1021/jacs.2c08513) |
| [**python-modeling**](https://github.com/SigmanGroup/python-modeling) | The group's workflow for multivariate linear regression (MLR) modeling | |
| [**BO_modeling**](https://github.com/SigmanGroup/BO_modeling) | Nested cross-validation for regression and classification on chemical datasets | |
| [**chemical_space_and_clustering**](https://github.com/SigmanGroup/chemical_space_and_clustering) | Chemical space maps and clustering methods | |
| [**BNNY**](https://github.com/SigmanGroup/BNNY) | The N,N-bidentate nitrogen ligand descriptor library (BUNNY) | [*ACS Catal.* **2026**, *16*, 11532](https://doi.org/10.1021/acscatal.6c02585) |
| [**CopperMap**](https://github.com/SigmanGroup/CopperMap) | Predicts success in Cu-catalyzed C–N (Ullmann) couplings | *Sci. Adv.* **2024**, *10*, eadn3478 |
| [**NCI-Diagnostic-Toolkit**](https://github.com/SigmanGroup/NCI-Diagnostic-Toolkit) | Suggests the most likely noncovalent interaction behind your data | [*J. Org. Chem.* **2024**, *89*, 17237](https://doi.org/10.1021/acs.joc.4c01790) |
| [**Commercial_Search**](https://github.com/SigmanGroup/Commercial_Search) | Filters very large molecule lists and checks commercial availability | |
| [**QueryPubChemVendors**](https://github.com/SigmanGroup/QueryPubChemVendors) | Adds PubChem IDs, SMILES and vendors to a Reaxys search | |
| [**pymol_sterimol_visualization**](https://github.com/SigmanGroup/pymol_sterimol_visualization) | Draws MORFEUS Sterimol arrows in PyMOL | |
| [**InteractivePlots**](https://github.com/SigmanGroup/InteractivePlots) | Tutorial for interactive model and chemical-space plots | |

## 📄 Code and data for our papers

Newest first. Each repository holds the code and data for one paper.

| CV # | Paper | Repository |
|---|---|---|
| 334 | A data science approach toward the sequence-aware design of ROMP-derived copolymers (with the Johnson lab, MIT). *Submitted* | [CyclicOlefin_ReactivityRatio_Project](https://github.com/SigmanGroup/CyclicOlefin_ReactivityRatio_Project) |
| 332 | Active learning–based approaches for Cu-catalyzed Ullmann coupling with N1,N2-diarylbenzene-1,2-diamine ligands (with the Buchwald lab). *Submitted* | [Ullmann2_dashboard](https://github.com/SigmanGroup/Ullmann2_dashboard) ([dashboard](https://sigmangroup.github.io/Ullmann2_dashboard/)) |
| 331 | Data-driven investigation of asymmetric photo-organocatalyzed alkylation of indoles. [*ACS Catal.* **2026**, *16*, 22187](https://doi.org/10.1021/acscatal.6c06766) | [Dual-Catalysis-Indoles](https://github.com/SigmanGroup/Dual-Catalysis-Indoles) |
| 329 | A predictive betaine organocatalyst platform for asymmetric 1,3-dipolar cycloadditions enabled by interaction-aware modeling. [*J. Am. Chem. Soc.* **2026**, *148*, 49472](https://doi.org/10.1021/jacs.6c15837) | [Betaine-Catalyst](https://github.com/SigmanGroup/Betaine-Catalyst) |
| 327 | Enantioselective γ-lactonization of alkyl chains guided by data science (with the Costas lab). *In revision* | [MLR_modeling_tests](https://github.com/SigmanGroup/MLR_modeling_tests) |
| 325 | On the origin of scission selectivity for phosphoranyl radicals in photoredox catalysis (with the Doyle lab). [*J. Am. Chem. Soc.* **2026**, *148*, 37121](https://doi.org/10.1021/jacs.6c11233) | [Phosphoranyl-Radical-Scission](https://github.com/SigmanGroup/Phosphoranyl-Radical-Scission) |
| 323 | Using data science tools to explore rate matching in a Ni-catalyzed cross-electrophile coupling (with the Reisman lab). [*J. Am. Chem. Soc.* **2026**, *148*, 42104](https://doi.org/10.1021/jacs.6c10810) | [XEC_rate_matching](https://github.com/SigmanGroup/XEC_rate_matching) |
| 321 | BUNNY: an N,N-bidentate nitrogen ligand descriptor library. [*ACS Catal.* **2026**, *16*, 11532](https://doi.org/10.1021/acscatal.6c02585) | [BNNY](https://github.com/SigmanGroup/BNNY) |
| 310 | Transferable enantioselectivity models from sparse data. [*Nature* **2026**, *651*, 637](https://www.nature.com/articles/s41586-026-10239-7) | [HT_TSs_Opt](https://github.com/SigmanGroup/HT_TSs_Opt) |
| 303 | Bisphosphine ligand conformer selection to enhance descriptor database representation. [*Chem. Sci.* **2025**, *16*, 20473](https://doi.org/10.1039/D5SC04691B) | [BisphosphineConformerSelection](https://github.com/SigmanGroup/BisphosphineConformerSelection) |
| 302 | A data science-guided approach for the development of Ni-catalyzed homo-Diels–Alder reactions (with the Reisman lab). [*J. Am. Chem. Soc.* **2025**, *147*, 31175](https://doi.org/10.1021/jacs.5c09948) | [Ni-Catalyzed-hDA](https://github.com/SigmanGroup/Ni-Catalyzed-hDA) |
| 299 | Leveraging data science to elucidate ligand features for Pd-catalyzed enantioretentive N-arylations in aqueous media. [*J. Am. Chem. Soc.* **2025**, *147*, 28981](https://doi.org/10.1021/jacs.5c07224) | [SVM-Pipeline](https://github.com/SigmanGroup/SVM-Pipeline) |
| 294 | Pd-catalyzed desulfonylative fluorination of (hetero)aryl sulfonyl fluorides (with the Sanford lab). [*Chem. Sci.* **2025**, *16*, 18936](https://doi.org/10.1039/D5SC00912J) | [Desulfonylative_Fluorination](https://github.com/SigmanGroup/Desulfonylative_Fluorination) |
| 293 | Development of a thioetherification of heteroarene electrophiles with broad scope. [*J. Am. Chem. Soc.* **2025**, *147*, 7050](https://doi.org/10.1021/jacs.4c18304) | [Thioetherification-modeling](https://github.com/SigmanGroup/Thioetherification-modeling) |
| 289 | Macrocyclic analogs of (+)-saxitoxin: insights into the structure of zetekitoxin AB (with the Looper lab). [*ChemBioChem* **2025**, e202500170](https://doi.org/10.1002/cbic.202500170) | [STX_Hydration_Equilibria](https://github.com/SigmanGroup/STX_Hydration_Equilibria) |
| 287 | SMARTpy: a Python package for cavity-specific steric molecular descriptors. [*Digit. Discov.* **2025**, *4*, 451](https://doi.org/10.1039/D4DD00329B) | [SMART-molecular-descriptors](https://github.com/SigmanGroup/SMART-molecular-descriptors) |
| 277 | Multi-threshold analysis for chemical space mapping of Ni-catalyzed Suzuki–Miyaura couplings. [*Eur. J. Org. Chem.* **2024**, *27*, e202400428](https://doi.org/10.1002/ejoc.202400428) | [Multi-Threshold-Analysis-Public](https://github.com/SigmanGroup/Multi-Threshold-Analysis-Public) |
| 276 | Using data science tools to reveal inhibitor structure relationships in frontal ROMP (with the Moore lab). [*J. Am. Chem. Soc.* **2024**, *146*, 16375](https://doi.org/10.1021/jacs.4c04622) | [REMAT-front](https://github.com/SigmanGroup/REMAT-front) |
| 273 | Computational library enables pattern recognition ("fingerprinting") of noncovalent interactions and application as a modern linear free energy relationship (with the Jacobsen lab). [*J. Org. Chem.* **2024**, *89*, 17237](https://doi.org/10.1021/acs.joc.4c01790) | [NCI-Diagnostic-Toolkit](https://github.com/SigmanGroup/NCI-Diagnostic-Toolkit) |
| 267 | Small molecule properties define partitioning into biomolecular condensates (with the Rosen lab). [*Nat. Chem.* **2024**, *16*, 1794](https://www.nature.com/articles/s41557-024-01630-w) | [small-molecule-partitioning](https://github.com/SigmanGroup/small-molecule-partitioning) |
| 266 | Predicting success in Cu-catalyzed C–N coupling reactions using data science. *Sci. Adv.* **2024**, *10*, eadn3478 | [CopperMap](https://github.com/SigmanGroup/CopperMap), [ullmann_project](https://github.com/SigmanGroup/ullmann_project) |
| 254 | Using data science for mechanistic insights and selectivity predictions in a non-natural biocatalytic reaction (with the Hyster lab). [*J. Am. Chem. Soc.* **2023**, *145*, 17656](https://doi.org/10.1021/jacs.3c03639) | [enzyme-MLR-GluER](https://github.com/SigmanGroup/enzyme-MLR-GluER) |
| 250 | Data-driven multi-objective optimization tactics for catalytic asymmetric reactions using bisphosphines. [*J. Am. Chem. Soc.* **2023**, *145*, 110](https://doi.org/10.1021/jacs.2c08513) | [Multiobjective_Optimization](https://github.com/SigmanGroup/Multiobjective_Optimization) |
| 240 | Design and application of a screening set for monophosphine ligands in cross coupling. [*ACS Catal.* **2022**, *12*, 7773](https://doi.org/10.1021/acscatal.2c01970) | [PHOSS-ligand-set-design](https://github.com/SigmanGroup/PHOSS-ligand-set-design) |
| 232 | A comprehensive discovery platform for organophosphorus ligands for catalysis (Kraken). [*J. Am. Chem. Soc.* **2022**, *144*, 1205](https://doi.org/10.1021/jacs.1c09718) | [kraken](https://github.com/SigmanGroup/kraken) |
| 228 | Stereoconvergent and -divergent synthesis of tetrasubstituted alkenes by Ni-catalyzed cross-couplings. [*J. Am. Chem. Soc.* **2021**, *143*, 19078](https://doi.org/10.1021/jacs.1c08399) | [Ni_stereoconvergent_coupling](https://github.com/SigmanGroup/Ni_stereoconvergent_coupling) |
| 221 | Univariate classification of phosphine ligation state and reactivity in cross-coupling catalysis (with the Doyle lab). [*Science* **2021**, *374*, 301](https://doi.org/10.1126/science.abj4213) | [Threshold](https://github.com/SigmanGroup/Threshold) |
| 219 | N-Ammonium ylide mediators for electrochemical C–H oxidation (with the Baran lab). [*J. Am. Chem. Soc.* **2021**, *143*, 7859](https://doi.org/10.1021/jacs.1c03780) | [umap_baran_mediators](https://github.com/SigmanGroup/umap_baran_mediators) |

Not linked to a paper yet: [Ni_OA_TS_Pipeline](https://github.com/SigmanGroup/Ni_OA_TS_Pipeline) (work in progress; keep it off the front page until its paper is out).

## 📚 Citing our tools

If you use one of these tools, please cite the paper listed above or in its README. Questions and bug
reports are welcome as GitHub Issues on that repository.
