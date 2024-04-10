# Supercomputing 23 results

Those results where presented at SC23 and represent the state of the work at that date.

The benchmark were conductedon the Dynamical Core, on an Held-Suarez and Aquaplanet application of GEOS. We measured the performance at multiple points in the code to show the results of integration when looking at:

- directly ported code (including Fortran <-> Python transfers)
- component level
- model level

![Diagram explaining benchmark points in GEOS](./2426/results/img/sc23_model_diag.png)

All results are given in speed up for a "note to node" setup, e.g. a CPU-only node is compared to a CPU-GPU fat node.

On Discover we ran resolution benchmarks, with hardware setup as follows:

- 2 nodes – with Dual HDR Infiniband 2x200 Gbps
- 8x A100 GPUs – 40 GB (released 2021)
- 4x EPYC 7402 – 96 cores (released 2020)

![Benchmarks on Discover](./2426/results/img/sc23_discover.png)

On Perlmutter we ran scaling benchmarks for C720-L72 resoltion, with hardware setup as follows:

- Slingshot 11 interconnect
- 4x A100 GPUs – 40 GB (released 2021)
- 1x EPYC 7763 – 64 cores (released 2022)

![Benchmarks on Perlmutter](./2426/results/img/sc23_perlmutter.png)
