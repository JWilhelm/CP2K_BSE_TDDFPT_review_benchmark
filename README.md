# BSE kernels in TDDFPT: test runs for the review of cp2k/cp2k pull request 7466

One water molecule, inputs of the regtests `QS/regtest-tddfpt-bse` with small changes, 2 MPI ranks x 1 thread.
Each folder contains the input (`.inp`), the output (`.out`) and the error output (`err`).

## Coulomb term of sBSE

`sbse_singlet` is `H2O_sbse.inp` with the pull request as it is; `sbse_singlet_coulomb_kept` is the same input after the three lines
that set the result to zero were removed (`keep_coulomb_part.diff`). Excitation energies in eV:

| State | Pull request | Without the three lines |
|---|---|---|
| 1 | 12.20970 | 12.20970 |
| 2 | 14.38193 | 14.38193 |
| 3 | 14.50703 | 14.76539 |
| 4 | 16.60662 | 16.90014 |
| 5 | 18.45936 | 18.76842 |
| 6 | 20.68472 | 21.81455 |
| 7 | 25.43795 | 25.44828 |
| 8 | 25.58381 | 25.58381 |
| 9 | 25.77120 | 25.77120 |
| 10 | 28.10000 | 28.10000 |

The regtest checks the square root of the sum of squares of all ten energies (`CheckSum E`, in Hartree): 2.4282771 with the pull request, 2.4497187 without the three lines.

## All runs

| Folder | Input | Result |
|---|---|---|
| `plain` | `DO_BSE` (regtest `H2O.inp`) | finishes |
| `bse_only` | `H2O_bse_ao.inp` without `DO_AO` and `DO_EXPLICIT` | finishes |
| `ao_without_explicit` | `H2O_bse_ao.inp` without `DO_EXPLICIT` | same energies as `bse_only`: `DO_AO` is ignored |
| `explicit` | regtest `H2O_bse_exp.inp` | finishes |
| `ao_explicit` | regtest `H2O_bse_ao.inp` | finishes |
| `sbse_singlet` | regtest `H2O_sbse.inp` | finishes, Coulomb term lost |
| `sbse_singlet_coulomb_kept` | same input, three lines removed | finishes |
| `sbse_triplet` | `H2O_sbse.inp` with `RKS_TRIPLETS T` | segmentation fault |
| `w_only_explicit` | `DO_BSE_W_ONLY` and `DO_EXPLICIT` | segmentation fault |
| `explicit_uks` | `H2O_bse_exp.inp` with `UKS T` | segmentation fault |
| `plain_uks` | `H2O.inp` with `UKS T` | segmentation fault |
| `plain_screening_rpa` | `H2O.inp` with `&SCREENING_IN_W RPA` | segmentation fault |
| `explicit_nlumo8` | `H2O_bse_exp.inp` with `NLUMO 8` | stops with a failed assertion |
| `plain_nlumo8` | `H2O.inp` with `NLUMO 8` | stops with an error |

The folder [`third_version`](third_version) contains the runs with the version of 31 Dec 2026.
