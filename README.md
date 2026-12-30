# NeuroAnalyse – AI-Based Neuroimaging Decision Support for Alzheimer's Research

NeuroAnalyse is a research prototype that uses 3D deep learning to estimate Centiloid values from brain imaging. The Centiloid scale is a standardized measure of amyloid burden. The project was developed as our B.Sc. graduation project in Computer Engineering at TED University.

🏆 **1st Place – Genç Beyinler Yeni Fikirler (Young Minds, New Ideas) Ankara 2026**, organized by the Turkish Informatics Association (TBD) Ankara Branch and TED University.

**Status:** Graduation version completed in June 2026 (July 2025 – June 2026). The research continues at TED University's Center for Applied Data Science (CADS).

> NeuroAnalyse is a research prototype. It does not provide a diagnosis and would require clinical validation before any medical use.

<p align="center">
  <img src="poster.jpg" alt="NeuroAnalyse project poster" width="600">
</p>

---

## Research Question

Amyloid accumulation is one of the earliest brain changes linked to Alzheimer's disease. Amyloid PET can measure it directly, but the scan is expensive and not available in many clinics. Structural MRI and FDG-PET are far more common.

NeuroAnalyse asks whether a 3D deep learning model can estimate amyloid burden from these more accessible scans. Instead of a categorical label such as CN, MCI or AD, the model predicts a continuous Centiloid value. This gives a more detailed picture, especially in borderline cases, and leaves the final interpretation to experts.

---

## Overview

| Stage | Summary |
|---|---|
| **Data** | 3D brain scans from the ADNI and OASIS research cohorts, each linked to a Centiloid reference value and checked for incomplete or corrupted records. |
| **Preprocessing** | A neuroimaging pipeline built with SPM12 in MATLAB to standardize the scans and focus on Alzheimer-related brain regions. |
| **Modeling** | 3D CNN architectures trained and compared in PyTorch for Centiloid regression. A ResNet-based model was selected for the prototype. |
| **Prototype** | Returns the estimated Centiloid value with a visual output and a downloadable PDF report. |

The system was designed to accept both MRI and FDG-PET. The final prototype runs on MRI, which gave stronger results in our experiments.

---

## My Contributions

NeuroAnalyse was built by a four-person team. I worked on every stage of the research and AI pipeline.

- **Literature review:** Studied amyloid imaging, the Centiloid scale and deep learning methods for 3D neuroimaging to shape the project's approach.
- **Data:** Collected and organized the ADNI and OASIS scans, matched each subject with its Centiloid value and prepared a reliable dataset for training.
- **Preprocessing:** Worked on the SPM12 pipeline in MATLAB, which aligns each scan to a standard brain space and isolates Alzheimer-related regions to give the models consistent inputs.
- **Models:** Trained and evaluated several 3D CNN architectures in PyTorch for Centiloid regression and compared their results to choose the model for the prototype.

### Related individual research

Alongside the team project, I wrote an individual research paper supervised by Prof. Dr. Gökçe Nur Yılmaz. It compares PlainCNN, ResNet and DenseNet architectures for Centiloid estimation from 1,753 whole-brain FDG-PET scans from ADNI.

---

## Tech Stack

Python · PyTorch · MATLAB · SPM12

---

## Data and Code Availability

- Data used in this project were obtained from the ADNI database (adni.loni.usc.edu) and from OASIS under their data use agreements. **No imaging data is shared in this repository.**
- To protect data privacy, no real scans were used on the poster. Its visuals were generated with AI for illustration.
- The source code and detailed methodology are not public, as this is a team project and the research is ongoing.

---

## Team

**Elif Konak · Elif Gökçen Küçükaydın · Selen Özkaplan · Hasan Arda Aydoğan**

Mentor: **Prof. Dr. Gökçe Nur Yılmaz**

CMPE 492 Graduation Project · Department of Computer Engineering · TED University
