# AI-Enabled Virtual Staining Technologies for Fiber Bundle-Based Tumor Diagnosis

**Technologies de coloration virtuelle assistées par l'intelligence artificielle pour le diagnostic des tumeurs à partir de faisceaux de fibres optiques**

---

# 🇬🇧 English

## 1. Overview

This research project explores the use of Artificial Intelligence (AI) and Deep Learning techniques for virtual histological staining of biological tissues imaged through optical fiber bundles, with a particular focus on tumor diagnosis.

Conventional histopathological diagnosis generally relies on tissue biopsies, chemical staining procedures (such as Hematoxylin and Eosin — H&E), and microscopic examination. Although this approach remains a reference method, sample preparation and staining can be time-consuming and may limit real-time tissue assessment.

Autofluorescence imaging offers a label-free and minimally invasive alternative for visualizing biological tissues. However, fluorescence images differ significantly from conventionally stained histological images, which are familiar to pathologists.

AI-based virtual staining aims to bridge this gap by transforming fluorescence images into visually interpretable images that resemble conventional histological staining.

This research focuses on investigating how these technologies can be adapted to images acquired through coherent optical fiber bundles, particularly for minimally invasive and potentially real-time tumor assessment.

## 2. Research Objectives

The main objectives are:

- Understand the principles of fiber bundle-based imaging and virtual histological staining.
- Investigate existing Deep Learning approaches for fluorescence-to-histology image translation.
- Study image registration and preprocessing techniques.
- Explore neural network architectures for virtual staining.
- Investigate image reconstruction and registration challenges associated with fiber bundle imaging.
- Evaluate the visual and structural fidelity of generated images.
- Identify limitations in existing approaches and investigate potential improvements.

## 3. Research Questions

This research will investigate the following questions:

1. How can fluorescence images acquired through optical fiber bundles be transformed into virtually stained histological images?
2. Which Deep Learning architectures are suitable for fluorescence-to-histology image translation?
3. How do image registration and preprocessing affect virtual staining quality?
4. How can the preservation of relevant tissue structures be evaluated?
5. What are the main technical challenges and limitations of AI-based virtual staining for tumor diagnosis?

## 4. Proposed Methodology

The research will follow an experimental and literature-driven methodology.

### Step 1 — Literature Review

- Review existing virtual staining technologies.
- Investigate coherent fiber bundle imaging.
- Study existing AI-based medical image translation approaches.
- Identify research gaps and technical limitations.

### Step 2 — Dataset Exploration and Preparation

- Identify publicly available microscopy and histopathology datasets.
- Investigate the availability of fluorescence and corresponding histological reference images.
- Analyze image quality, dimensions, formats, and acquisition conditions.
- Apply appropriate preprocessing and image registration when required.

### Step 3 — Deep Learning Investigation

Potential architectures to investigate include:

- Convolutional Neural Networks (CNNs)
- U-Net
- Generative Adversarial Networks (GANs)
- Other image-to-image translation architectures

The final architecture will be selected based on the literature review, dataset characteristics, and experimental feasibility.

### Step 4 — Experimental Implementation

A preliminary experimental pipeline may include:

1. Image acquisition or dataset loading.
2. Image preprocessing.
3. Image registration, when paired references are available.
4. Deep Learning model development.
5. Virtual staining generation.
6. Quantitative and qualitative evaluation.

### Step 5 — Evaluation

Potential evaluation metrics include:

- PSNR (Peak Signal-to-Noise Ratio)
- SSIM (Structural Similarity Index)
- MAE (Mean Absolute Error)
- LPIPS (Learned Perceptual Image Patch Similarity)
- Morphological and structural assessment

Visual similarity alone will not be considered sufficient evidence of diagnostic reliability.

## 5. Expected Outcomes

The expected outcomes of this research include:

- A structured review of AI-based virtual staining technologies.
- An analysis of fiber bundle imaging challenges.
- Identification of limitations in existing approaches.
- A proposed experimental methodology.
- A preliminary Deep Learning implementation.
- Experimental results and a critical discussion of their limitations.
- Research perspectives for future development.

These are research objectives, not claims of completed results.

## 6. Technologies and Tools

| Category | Technologies |
|---|---|
| Programming language | Python |
| Deep Learning | PyTorch |
| Image processing | OpenCV, scikit-image |
| Data analysis | NumPy, Pandas |
| Visualization | Matplotlib |
| Experiment tracking | MLflow |
| Development environment | Jupyter Notebook |

The tools and architectures may evolve as the research progresses.

## 7. Research Scope and Limitations

This project is exploratory and experimental.

The availability of public datasets containing fiber bundle-acquired fluorescence images and corresponding histological references must be investigated.

Datasets containing conventional histopathology images may support preliminary experiments, but they cannot automatically validate a fiber bundle-specific virtual staining pipeline.

Furthermore, generated images must not be considered clinically validated diagnostic outputs without appropriate pathological and clinical evaluation.

## 8. Repository Structure

```text
virtual-staining-fiber-bundle/
│
├── README.md
│
├── literature_review/
│   ├── papers.md
│   ├── research_notes.md
│   └── comparison_matrix.csv
│
├── data/
│   ├── raw/
│   ├── processed/
│   └── README.md
│
├── notebooks/
│   ├── 01_data_exploration.ipynb
│   ├── 02_image_preprocessing.ipynb
│   ├── 03_image_registration.ipynb
│   └── 04_virtual_staining.ipynb
│
├── src/
│   ├── preprocessing/
│   ├── registration/
│   ├── models/
│   └── evaluation/
│
├── experiments/
│   ├── configurations/
│   └── results/
│
├── docs/
│   ├── methodology.md
│   └── research_proposal.md
│
└── requirements.txt
```

## 9. Research Status

**Current stage:** Literature review and research problem identification.

**Experimental environment:** Local environment.

**Data strategy:** Publicly available datasets.

**Research direction:** To be determined after the literature review.

The project will progressively evolve based on scientific evidence, dataset availability, and experimental findings.

## 10. References and Resources

- [PubMed](https://pubmed.ncbi.nlm.nih.gov/)
- [Google Scholar](https://scholar.google.com/)
- [IEEE Xplore](https://ieeexplore.ieee.org/)
- [BioImage Archive](https://www.ebi.ac.uk/bioimage-archive/)
- [The Cancer Imaging Archive (TCIA)](https://www.cancerimagingarchive.net/)
- [PyTorch Documentation](https://pytorch.org/docs/)
- [OpenCV Documentation](https://docs.opencv.org/)

**Related research topic:** [AI-enabled virtual staining technologies for fiber bundle-based tumor diagnosis — TU Dresden](https://tu-dresden.de/ing/elektrotechnik/iee/mst/ressourcen/dateien/sa_da/themen/TW_SA_DA_VirtualStain.pdf?lang=en)

---

# 🇫🇷 Français

## 1. Présentation du projet

Ce projet de recherche explore l'utilisation de l'intelligence artificielle (IA) et des techniques de Deep Learning pour la coloration histologique virtuelle de tissus biologiques acquis à travers des faisceaux de fibres optiques, avec un intérêt particulier pour le diagnostic des tumeurs.

Le diagnostic histopathologique conventionnel repose généralement sur le prélèvement de tissus par biopsie, des procédures de coloration chimique (notamment l'hématoxyline-éosine — H&E) et l'observation au microscope.

Bien que cette approche demeure une méthode de référence, la préparation et la coloration des échantillons peuvent être chronophages et limiter l'analyse des tissus en temps réel.

L'imagerie par autofluorescence offre une alternative sans marquage chimique et relativement peu invasive pour visualiser les tissus biologiques. Cependant, les images de fluorescence présentent des caractéristiques différentes des images histologiques conventionnellement colorées auxquelles les pathologistes sont habitués.

La coloration virtuelle assistée par l'IA cherche à établir un lien entre ces deux modalités en transformant des images de fluorescence en images présentant une apparence similaire aux colorations histologiques conventionnelles.

Cette recherche vise à étudier l'adaptation de ces technologies aux images acquises à travers des faisceaux cohérents de fibres optiques, notamment dans le contexte de l'évaluation tumorale mini-invasive et potentiellement en temps réel.

## 2. Objectifs de recherche

Les principaux objectifs sont :

- Comprendre les principes de l'imagerie par faisceaux de fibres optiques et de la coloration histologique virtuelle.
- Étudier les approches existantes de Deep Learning pour la transformation d'images de fluorescence en images histologiques.
- Analyser les techniques de recalage et de prétraitement des images.
- Explorer les architectures de réseaux neuronaux adaptées à la coloration virtuelle.
- Étudier les problèmes de reconstruction et de recalage propres à l'imagerie par faisceaux optiques.
- Évaluer la fidélité visuelle et structurelle des images générées.
- Identifier les limites des approches existantes et explorer des pistes d'amélioration.

## 3. Questions de recherche

Cette recherche s'articule autour des questions suivantes :

1. Comment transformer des images de fluorescence acquises à travers des faisceaux de fibres optiques en images histologiques virtuellement colorées ?
2. Quelles architectures de Deep Learning sont adaptées à la transformation d'images de fluorescence en images histologiques ?
3. Quel est l'impact du recalage et du prétraitement des images sur la qualité de la coloration virtuelle ?
4. Comment évaluer la préservation des structures tissulaires pertinentes ?
5. Quels sont les principaux défis techniques et les limites des technologies de coloration virtuelle assistées par IA pour le diagnostic tumoral ?

## 4. Méthodologie envisagée

La recherche suivra une démarche combinant étude bibliographique et expérimentation technique.

### Étape 1 — Recherche bibliographique

- Étudier les technologies existantes de coloration virtuelle.
- Analyser les principes de l'imagerie par faisceaux cohérents de fibres optiques.
- Étudier les approches de traduction d'images médicales par IA.
- Identifier les lacunes scientifiques et les limites techniques.

### Étape 2 — Exploration et préparation des données

- Identifier des jeux de données publics en microscopie et en histopathologie.
- Vérifier la disponibilité d'images de fluorescence et de leurs références histologiques correspondantes.
- Analyser la qualité, les dimensions, les formats et les conditions d'acquisition des images.
- Effectuer le prétraitement et le recalage des images lorsque cela est nécessaire.

### Étape 3 — Étude des modèles de Deep Learning

Les architectures susceptibles d'être étudiées comprennent :

- Convolutional Neural Networks (CNN)
- U-Net
- Generative Adversarial Networks (GAN)
- Autres architectures de traduction d'images

Le choix définitif du modèle dépendra de la littérature scientifique, des caractéristiques des données et de la faisabilité expérimentale.

### Étape 4 — Expérimentation technique

Le pipeline expérimental préliminaire pourra comprendre :

1. Acquisition ou chargement des images.
2. Prétraitement des données.
3. Recalage des images lorsque des références appariées sont disponibles.
4. Développement du modèle de Deep Learning.
5. Génération des images virtuellement colorées.
6. Évaluation quantitative et qualitative des résultats.

### Étape 5 — Évaluation

Les métriques susceptibles d'être utilisées sont :

- PSNR : rapport signal sur bruit de crête.
- SSIM : indice de similarité structurelle.
- MAE : erreur absolue moyenne.
- LPIPS : mesure de similarité perceptuelle.
- Évaluation morphologique et structurelle des images.

La similarité visuelle ne sera pas considérée comme une preuve suffisante de fiabilité diagnostique.

## 5. Résultats attendus

Les résultats attendus de cette recherche sont :

- Une revue structurée des technologies de coloration virtuelle assistées par IA.
- Une analyse des défis de l'imagerie par faisceaux de fibres optiques.
- L'identification des limites des approches existantes.
- Une proposition de méthodologie expérimentale.
- Une première implémentation en Deep Learning.
- Des résultats expérimentaux accompagnés d'une analyse critique.
- Des perspectives pour de futurs travaux de recherche.

Il s'agit d'objectifs de recherche et non de résultats déjà obtenus.

## 6. Technologies et outils

| Catégorie | Technologies |
|---|---|
| Langage de programmation | Python |
| Deep Learning | PyTorch |
| Traitement d'images | OpenCV, scikit-image |
| Analyse de données | NumPy, Pandas |
| Visualisation | Matplotlib |
| Suivi des expériences | MLflow |
| Environnement de développement | Jupyter Notebook |

Les outils et architectures pourront évoluer en fonction de l'avancement de la recherche.

## 7. Périmètre et limites de la recherche

Ce projet possède une orientation exploratoire et expérimentale.

La disponibilité de jeux de données publics contenant des images de fluorescence acquises par faisceaux de fibres optiques et leurs références histologiques correspondantes devra être vérifiée.

Les jeux de données conventionnels d'histopathologie peuvent permettre de réaliser des expérimentations préliminaires, mais ils ne suffisent pas automatiquement à valider un pipeline de coloration virtuelle spécifiquement adapté aux faisceaux optiques.

Par ailleurs, les images générées ne doivent pas être considérées comme des résultats diagnostiques cliniquement validés sans évaluation appropriée par des spécialistes en anatomopathologie et des études cliniques adaptées.

## 8. Structure du dépôt

```text
virtual-staining-fiber-bundle/
│
├── README.md
│
├── literature_review/
│   ├── papers.md
│   ├── research_notes.md
│   └── comparison_matrix.csv
│
├── data/
│   ├── raw/
│   ├── processed/
│   └── README.md
│
├── notebooks/
│   ├── 01_data_exploration.ipynb
│   ├── 02_image_preprocessing.ipynb
│   ├── 03_image_registration.ipynb
│   └── 04_virtual_staining.ipynb
│
├── src/
│   ├── preprocessing/
│   ├── registration/
│   ├── models/
│   └── evaluation/
│
├── experiments/
│   ├── configurations/
│   └── results/
│
├── docs/
│   ├── methodology.md
│   └── research_proposal.md
│
└── requirements.txt
```

## 9. État d'avancement

**Étape actuelle :** recherche bibliographique et identification de la problématique.

**Environnement expérimental :** environnement local.

**Stratégie de données :** jeux de données publics.

**Orientation scientifique :** à déterminer après l'analyse de la littérature.

Le projet évoluera progressivement en fonction des publications scientifiques, de la disponibilité des données et des résultats expérimentaux.

## 10. Références et ressources

- [PubMed](https://pubmed.ncbi.nlm.nih.gov/)
- [Google Scholar](https://scholar.google.com/)
- [IEEE Xplore](https://ieeexplore.ieee.org/)
- [BioImage Archive](https://www.ebi.ac.uk/bioimage-archive/)
- [The Cancer Imaging Archive (TCIA)](https://www.cancerimagingarchive.net/)
- [Documentation PyTorch](https://pytorch.org/docs/)
- [Documentation OpenCV](https://docs.opencv.org/)

**Sujet de recherche associé :** [AI-enabled virtual staining technologies for fiber bundle-based tumor diagnosis — TU Dresden](https://tu-dresden.de/ing/elektrotechnik/iee/mst/ressourcen/dateien/sa_da/themen/TW_SA_DA_VirtualStain.pdf?lang=en)

---

## License and Disclaimer / Licence et avertissement

This repository is intended for scientific research and educational purposes. It does not provide a clinically validated diagnostic system.

Ce dépôt est destiné à la recherche scientifique et à l'apprentissage. Il ne constitue pas un système de diagnostic médical cliniquement validé.