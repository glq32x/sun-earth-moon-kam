# Perpetual confinement in the doubly averaged Sun–Earth–Moon system

This repository accompanies Liqun Gao’s R15.3 preprint, *Invariant Torus Barriers and Perpetual Orbital Bounds in the Spatial Doubly Averaged Sun–Earth–Moon System with Realistic Parameters*. [Zenodo record and citation](https://doi.org/10.5281/zenodo.24687107)

## The problem and result

Can an invariant torus prevent trajectories in the spatial, doubly averaged Newtonian Sun–Earth–Moon point-mass model from reaching high lunar eccentricity? For the fixed nominal parameters in Table 1 and every pair of initial arguments of periapsis, the preprint establishes a separating invariant two-torus on each relevant energy surface. The secular solutions exist for all forward time, and the geometrically reconstructed Earth–Moon distance stays strictly between **253,252 km and 515,548 km** for every choice of fast angles. The theorem concerns the doubly averaged flow and geometric reconstruction from its secular elements.

## Paper and reproducibility

- [Preprint PDF, version R15.3](https://zenodo.org/records/24687107/files/Gao_R15.3_Invariant_Torus_Barriers.pdf?download=1)
- [Computational certificate, verification scripts, and run logs (ZIP)](https://zenodo.org/records/24687107/files/lunar-confinement-verification.zip?download=1)

Extract the ZIP and run the following command from the extracted directory. The replay requires Python 3.10+ with `mpmath` and `sympy`, plus an x86-64 GCC C++17 compiler with OpenMP and extended-precision `long double` with a 64-bit significand. Keep assertions enabled. The supplement specifies the arithmetic checks and compiler flags.

```sh
python verify_proof.py --cxx g++ --threads 4
```

The archive contains the recorded run, which verified **479,150 complex grid points with zero failures**. The command above runs a fresh verification and writes separate logs.

### SHA-256

- PDF `88bcaf5bfe2446e94f2eac99ad514cf61e292d0998450846693508f86602a551`
- ZIP `458c43d3f7ea4f7d766425d1abb636a2eab7678bd7256c1baf48e75ef13a0dd8`

中文简介：本预印本证明，在给定标称参数的空间双平均日地月点质量模型中，不变环面为指定初始条件提供永久屏障。论文和计算证书均可从上方的 Zenodo 链接下载。
