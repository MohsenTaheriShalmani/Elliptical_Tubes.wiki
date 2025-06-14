### ETRep: Elliptical Tube Representation under the Relative Curvature Condition

Welcome to the ETRep package wiki!
The ETRep package provides a framework for modeling, transforming, and analyzing **elliptical tubes** (ETReps) under the **Relative Curvature Condition (RCC)**. It is designed for use in shape analysis of elliptical tubes and related geometric modeling applications.

---

## Overview

* **Package:** `ETRep`
* **Maintainer:** [[Mohsen Taheri Shalmani](https://orcid.org/0000-0003-4044-8507)](https://orcid.org/0000-0003-4044-8507)
* **CRAN Release:** [[CRAN Page](https://cran.r-project.org/package=ETRep)](https://cran.r-project.org/package=ETRep)

* **GitHub:** [[Elliptical\_Tubes](https://github.com/MohsenTaheriShalmani/Elliptical_Tubes)](https://github.com/MohsenTaheriShalmani/Elliptical_Tubes)

---

## Key Features

* Construct discrete elliptical tubes
* Intrinsic and non-intrinsic interpolation and transformations
* Compute intrinsic and non-intrinsic means
* Simulate elliptical tubes based on references
* Validate the legality of tubes under RCC
* Extensive 3D plotting support

---

## Data Objects

* `tube_A`, `tube_B`: Sample elliptical tubes
* `colon3D`: Realistic colon-shaped tube

---

## Core Functions

### Creation & Validation

* `create_Elliptical_Tube(...)`: Build ETReps from Euler angles or frames
* `check_Tube_Legality(tube)`: Validate a tube under RCC

### Transformations

* `intrinsic_Transformation_Elliptical_Tubes(tube1, tube2, ...)`
* `nonIntrinsic_Transformation_Elliptical_Tubes(tube1, tube2, ...)`

### Distance & Mean

* `intrinsic_Distance_Between2tubes(tube1, tube2)`
* `nonIntrinsic_Distance_Between2tubes(tube1, tube2)`
* `intrinsic_mean_tube(tubes, ...)`
* `nonIntrinsic_mean_tube(tubes, ...)`

### Simulation

* `simulate_etube(referenceTube, numberOfSimulation, ...)`: Generate synthetic tubes

---

## Plotting

Use `plot_Elliptical_Tube(...)` to visualize ETReps with customizable options:
Use `tube_Surface_Mesh` to provide a quadrilateral or triangular surface mesh representation

* `plot_frames`, `plot_skeletal_sheet`, `plot_r_project`, `plot_normal_vec`
* Color options, overlay plotting, etc.

<img src="https://github.com/MohsenTaheriShalmani/Elliptical_Tubes/blob/main/Figures/elliptical_tube_6.png?raw=true" width="400"/>



---

## References

* Taheri, M., Pizer, S. M., & Schulz, J. (2024). [*[The Mean Shape under the Relative Curvature Condition](https://doi.org/10.48550/arXiv.2404.01043)*](https://doi.org/10.48550/arXiv.2404.01043), arXiv.
* Taheri, M. (2024). [*[Shape Statistics via Skeletal Structures](https://doi.org/10.13140/RG.2.2.34500.23685)*](https://doi.org/10.13140/RG.2.2.34500.23685), PhD Thesis, University of Stavanger.

---

## Installation

```r
# From CRAN
install.packages("ETRep")

```

---

## Example: Create and Plot an ETRep

```r
library(ETRep)

numberOfFrames <- 15
EulerAngles_Matrix <- matrix(c(rep(0, numberOfFrames),
                                rep(-pi/20, numberOfFrames),
                                rep(0, numberOfFrames)),
                             ncol = 3)

tube <- create_Elliptical_Tube(
  numberOfFrames = numberOfFrames,
  method = "basedOnEulerAngles",
  EulerAngles_Matrix = EulerAngles_Matrix,
  ellipseRadii_a = rep(3, numberOfFrames),
  ellipseRadii_b = rep(2, numberOfFrames),
  connectionsLengths = rep(4, numberOfFrames),
  plotting = TRUE
)
tube_Surface_Mesh(tube = tube)
```