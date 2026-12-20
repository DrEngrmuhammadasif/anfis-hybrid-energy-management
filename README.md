Adaptive Neuro-Fuzzy (ANFIS) Hybrid Energy Management for Electric Heavy-Duty Vehicles

Research project. Associated publication: ASME IDETC-CIE 2025, DOI 10.1115/DETC2025-168304. Recipient of the Best Paper Award 2025.

Overview

This repository documents an adaptive neuro-fuzzy inference system (ANFIS) energy management strategy for electric heavy-duty vehicles, with a focus on robustness to vehicle payload variation.

Engineering problem and motivation

Heavy-duty electric vehicles operate under widely varying payload conditions, which change vehicle dynamics and power demand. A fixed energy management strategy tuned for one payload condition can perform poorly under others. This work develops an adaptive neuro-fuzzy control strategy that adjusts to payload variation while keeping the interpretability of a fuzzy rule-based controller.

Methodology and system architecture

The energy management strategy combines fuzzy logic control with a neural-network-based adaptation layer (ANFIS), trained to tune fuzzy membership functions and rules according to estimated vehicle payload. The controller is evaluated across a range of payload scenarios and driving cycles representative of heavy-duty vehicle operation.

Technical tools

MATLAB and Simulink, fuzzy logic and ANFIS toolboxes.

Verified principal findings and limitations

The adaptive ANFIS strategy maintains energy management performance across the payload range studied more consistently than a fixed fuzzy controller, as reported in the associated publication, which received the ASME IDETC-CIE 2025 Best Paper Award. Findings are specific to the heavy-duty vehicle model, payload range and driving cycles used in the study.

Contribution and authorship

This work was carried out as part of my PhD research at the DIMEAS department, Politecnico di Torino, under the supervision of Prof. Angelo Bonfitto, and is published with my co-authors as listed in the paper.

Publication citation and DOI

ASME IDETC-CIE 2025, DOI: 10.1115/DETC2025-168304. Best Paper Award 2025.

Researcher profiles

ORCID: https://orcid.org/0009-0009-7713-8343
Google Scholar: https://scholar.google.com/citations?user=jdM9HXgAAAAJ

Code and data availability

This repository currently provides documentation of the published methodology rather than the full experimental codebase. Underlying code and datasets are part of ongoing institutional research and are not yet publicly released.
