# Hamza Hentabli, Ph.D.

**AI/ML Drug Discovery & Cheminformatics Scientist** · Columbia, MO

I am a cheminformatics scientist working on AI and machine learning methods for small-molecule drug discovery. My research focuses on molecular descriptors and fingerprints, QSAR and bioactivity prediction, molecular similarity searching, and virtual screening. I currently work as a postdoctoral researcher in the Department of Chemistry at the University of Missouri, where I develop and benchmark computational methods for hit finding and post-docking enrichment.

[Google Scholar](https://scholar.google.com/citations?user=-7dUlnMAAAAJ) · [ORCID](https://orcid.org/0000-0002-9530-2815) · [LinkedIn](https://www.linkedin.com/in/hentabli-hamza-ph-d-99192a101)

## Core Stack

Python · RDKit · scikit-learn · PyTorch · Cheminformatics & virtual screening

## Open-Source Focus

I am building practical, reusable open-source tools for cheminformatics and QSAR, with an emphasis on workflows that researchers and students can apply to real bioactivity data.

- **[chem-curate](https://github.com/hentablihamza/chem-curate)** — Reproducible bioactivity and chemical structure curation pipeline (RDKit standardization, unit harmonization, duplicate aggregation, PAINS/Brenk alerts, and audit reports) for QSAR and ML drug discovery.
- **[qsar-split-bench](https://github.com/hentablihamza/qsar-split-bench)** — Benchmark random, scaffold, Butina cluster, and time splits side by side to measure data leakage and optimistic bias in QSAR and ML drug discovery.
- **[chembl-easy](https://github.com/hentablihamza/chembl-easy)** — Search ChEMBL and download clean, ML-ready bioactivity data, solving common access problems (timeouts and retries, caching, pagination, ambiguous targets, mixed units, duplicate measurements, SMILES search) for students and researchers.
- **[practical-cheminformatics-course](https://github.com/hentablihamza/practical-cheminformatics-course)** — Hands-on 12-notebook course taking students and researchers from RDKit basics to QSAR modeling, honest validation, and virtual screening, each notebook running in Google Colab with one click on small real public datasets.
- **[practical-biopython-course](https://github.com/hentablihamza/practical-biopython-course)** — Hands-on 12-notebook Biopython course for bioinformatics and structural biology, from sequences and NCBI Entrez to BLAST, alignments, phylogenetics, and protein–ligand structures, following the drug target EGFR with real public data, each notebook running in Google Colab with one click.
- **[practical-molecular-dynamics-course](https://github.com/hentablihamza/practical-molecular-dynamics-course)** — Step-by-step 12-notebook molecular dynamics course with OpenMM, MDTraj, and MDAnalysis, from Newton's equations and force fields to thermostats, PME, protein preparation, equilibration, trajectory analysis, free energy landscapes, and protein–ligand MD of EGFR with erlotinib, each notebook running in Google Colab with one click.
- **[docking-made-easy](https://github.com/hentablihamza/docking-made-easy)** — Reproducible AutoDock Vina docking: protein preparation, a search box computed automatically from the co-crystal ligand, ligand preparation from SMILES, batch screening, tidy result tables, and a symmetry-corrected redocking check against the crystal pose (1.15 Å on EGFR/erlotinib, PDB 1M17).
- **[fingerprint-similarity-guide](https://github.com/hentablihamza/fingerprint-similarity-guide)** — Benchmark-backed 12-notebook guide to which molecular fingerprint and similarity metric work best for which task — virtual screening, scaffold hopping, activity cliffs, and nearest-neighbour QSAR — with every number computed from executed code on public data (DUD-E EGFR, ChEMBL, Delaney ESOL), each notebook running in Google Colab with one click.
- **[schrodinger-hpc](https://github.com/hentablihamza/schrodinger-hpc)** — SLURM job scripts and license-free Python tools for running Schrödinger (Glide docking, LigPrep) at scale on academic HPC, with ligand and binding-pocket extraction helpers.
- **[attention-explained](https://github.com/hentablihamza/attention-explained)** — A step-by-step, figure-rich course explaining the attention mechanism and transformers from scratch through NLP, with runnable toy examples you can open in Google Colab.
- **[practical-nlp-course](https://github.com/hentablihamza/practical-nlp-course)** — Hands-on 12-notebook NLP course covering classical text representation, from one-hot vectors and Bag-of-Words through TF-IDF, n-grams, topic models, and word embeddings, up to classic ML text classification and honest evaluation, each notebook running in Google Colab with one click.
- **[practical-image-processing-course](https://github.com/hentablihamza/practical-image-processing-course)** — Hands-on 10-notebook course in classical image processing and computer vision: pixels and colour spaces, histograms, spatial filtering, edges, the 2-D Fourier transform, morphology, geometric transforms, and segmentation, with every algorithm written in NumPy first and compared with OpenCV and scikit-image, each notebook running in Google Colab with one click.
- **[siamese-networks-explained](https://github.com/hentablihamza/siamese-networks-explained)** — A short, figure-rich walkthrough of Siamese networks for similarity learning: twin shared-weight encoders, pair and triplet data preparation, contrastive and triplet losses, a tiny PyTorch training loop, and a small chemistry example with RDKit fingerprints, each notebook running in Google Colab with one click.
- **[autoencoders-explained](https://github.com/hentablihamza/autoencoders-explained)** — A short, figure-rich walkthrough of autoencoders: the encoder–bottleneck–decoder idea, denoising of signals and images, inpainting, a tiny U-Net, latent-space visualisation and clustering, anomaly detection, variational generation, and the same ideas applied to 200 drug molecules with RDKit fingerprints and a character-level SMILES VAE, each notebook running in Google Colab with one click.
- **[steganography-watermarking-course](https://github.com/hentablihamza/steganography-watermarking-course)** — A short hands-on course in image steganography and digital watermarking (LSB hiding, PSNR, steganalysis, visible and DCT watermarks on a sample diploma), taught to L3 undergraduate students at the University of Médéa.
- **[cheminformatics-agent-benchmark](https://github.com/hentablihamza/cheminformatics-agent-benchmark)** — A deterministic, code-graded benchmark for AI agents doing cheminformatics: 25 RDKit tasks in five families (parsing and sanitization, descriptors, substructure, similarity and clustering, modelling and evaluation), each with a reference solution, a tolerance-based grader (no LLM judge), a runner that emits a JSON scorecard, and a failure taxonomy (salts as parents, wrong split, rotatable-bond definitions, label leakage).
- **[protein-agent](https://github.com/hentablihamza/protein-agent)** — A small, deterministic, code-graded benchmark for AI agents doing protein-structure parsing and annotation: five easy Biopython/PDB tasks (chain inventory, atom distance, binding-site residues, heteroatom counts, header facts), each with a reference solution, a tolerance-based grader (no LLM judge), a runner that emits a JSON scorecard, and a failure taxonomy (alternate locations, dropped insertion codes, SEQRES counted as observed, centroid vs all-atom binding shells).

## Selected Publications

- **The Last Mile Problem: A Critical Assessment of Physics-Based and AI Tools for Small Molecule Binding Prediction in Virtual Screening.** *Journal of Chemical Information and Modeling*, 2026. [doi:10.1021/acs.jcim.6c00942](https://doi.org/10.1021/acs.jcim.6c00942)
- **Convolutional Neural Network Model Based on 2D Fingerprint for Bioactivity Prediction.** *International Journal of Molecular Sciences*, 2022. [doi:10.3390/ijms232113230](https://doi.org/10.3390/ijms232113230)
- **Feature Reduction for Molecular Similarity Searching Based on Autoencoder Deep Learning.** *Biomolecules*, 2022. [doi:10.3390/biom12040508](https://doi.org/10.3390/biom12040508)
- **Improved Deep Learning Based Method for Molecular Similarity Searching Using Stack of Deep Belief Networks.** *Molecules*, 2020. [doi:10.3390/molecules26010128](https://doi.org/10.3390/molecules26010128)
- **A New Graph-Based Molecular Descriptor Using the Canonical Representation of the Molecule.** *The Scientific World Journal*, 2014. [doi:10.1155/2014/286974](https://doi.org/10.1155/2014/286974)

---

I am open to industry roles in AI/ML drug discovery and computational chemistry.
