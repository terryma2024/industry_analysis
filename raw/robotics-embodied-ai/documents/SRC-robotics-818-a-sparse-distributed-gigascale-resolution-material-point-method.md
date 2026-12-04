---
source_id: "SRC-robotics-818"
title: "A Sparse Distributed Gigascale Resolution Material Point Method"
source_type: "paper_record"
publisher: "Qiu et al. / ORNL"
source_date: "2023"
url: "https://impact.ornl.gov/en/publications/a-sparse-distributed-gigascale-resolution-material-point-method/"
evidence_grade: "S"
capture_method: "defuddle"
captured_at: "2026-12-04T01:35:58+00:00"
tags:
  - raw/source
  - source-type/paper-record
  - evidence/s
aliases:
  - SRC-robotics-818
---
# A Sparse Distributed Gigascale Resolution Material Point Method

- [Computational Coupled Physics](https://impact.ornl.gov/en/organisations/computational-coupled-physics/)

Research output: Contribution to journal › Article › peer-review

12 Scopus citations

## Abstract

In this article, we present a four-layer distributed simulation system and its adaptation to the Material Point Method (MPM). The system is built upon a performance portable C++ programming model targeting major High-Performance-Computing (HPC) platforms. A key ingredient of our system is a hierarchical block-tile-cell sparse grid data structure that is distributable to an arbitrary number of Message Passing Interface (MPI) ranks. We additionally propose strategies for efficient dynamic load balance optimization to maximize the efficiency of MPI tasks. Our simulation pipeline can easily switch among backend programming models, including OpenMP and CUDA, and can be effortlessly dispatched onto supercomputers and the cloud. Finally, we construct benchmark experiments and ablation studies on supercomputers and consumer workstations in a local network to evaluate the scalability and load balancing criteria. We demonstrate massively parallel, highly scalable, and gigascale resolution MPM simulations of up to 1.01 billion particles for less than 323.25 seconds per frame with 8 OpenSSH-connected workstations.

| Original language | English |
| --- | --- |
| Article number | 22 |
| Journal | [ACM Transactions on Graphics](#) |
| Volume | 42 |
| Issue number | 2 |
| DOIs | - [https://doi.org/10.1145/3570160](https://doi.org/10.1145/3570160) |
| State | Published - |

### Funding

This work has been supported in part by NSF CAREER 2153851, CCF2153863, ECCS-2023780, DOE ORNL contract 4000171342, NSF 2244651 and 2301040. Additionally, this work was supported by the Exascale Computing Project (17-SC-20-SC), a collaborative effort of the U.S. DOE Office of Science and the NNSA. This research used resources of the Oak Ridge Leadership Computing Facility at the Oak Ridge National Laboratory, which is supported by the Office of Science of the U.S. Department of Energy under Contract No. DE-AC05-00OR22725. This manuscript has been authored by UT-Battelle, LLC under Contract No. DE-AC05-00OR22725 with the U.S. Department of Energy (DOE). The publisher, by accepting the article for publication, acknowledges that the United States Government retains a non-exclusive, paid-up, irrevocable, world-wide license to publish or reproduce the published form of this manuscript, or allow others to do so, for United States Government purposes. The DOE will provide public access to these results of federally sponsored research in accordance with the DOE Public Access Plan. This work has been supported in part by NSF CAREER 2153851, CCF2153863, ECCS-2023780, DOE ORNL contract 4000171342, NSF 2244651 and 2301040. Additionally, this work was supported by the Exascale Computing Project (17-SC-20-SC), a collaborative effort of the U.S. DOE Office of Science and the NNSA. This research used resources of the Oak Ridge Leadership Computing Facility at the Oak Ridge National Laboratory, which is supported by the Office of Science of the U.S. Department of Energy under Contract No. DE-AC05-00OR22725. This manuscript has been authored by UT-Battelle, LLC under Contract No. DE-AC05-00OR22725 with the U.S. Department of Energy (DOE).

## Keywords

- High Performance Computing
- Material Point Method
- distributed system and computing

## Access to Document

- [10.1145/3570160](https://doi.org/10.1145/3570160)

## Other files and links

- [Link to publication in Scopus](https://www.scopus.com/pages/publications/85153854543)

## Cite this

- APA
- Author
- BIBTEX
- Harvard
- Standard
- RIS
- Vancouver
