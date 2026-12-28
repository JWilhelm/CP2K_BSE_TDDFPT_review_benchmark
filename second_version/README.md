# Test runs with the second version of cp2k/cp2k pull request 7466 (28 Dec 2026)

One water molecule, inputs of the regtests `QS/regtest-tddfpt-bse` with small changes, commit `4a46e60e32`, 4 MPI ranks x 1 thread.
Each folder contains the input (`.inp`), the output (`.out`) and the error output (`err`). First excitation energy in eV.

| Folder | Input | Result |
|---|---|---|
| `plain` | `DO_BSE` (regtest `H2O.inp`) | finishes |
| `bse_only` | `H2O_bse_ao.inp` without `DO_AO` and `DO_EXPLICIT` | finishes, 7.750 |
| `ao_without_explicit` | `H2O_bse_ao.inp` without `DO_EXPLICIT` | 7.750 as `bse_only`: `DO_AO` is ignored |
| `ao_explicit` | regtest `H2O_bse_ao.inp` | finishes, 7.786 |
| `explicit` | regtest `H2O_bse_exp.inp` | finishes, 7.804 |
| `explicit_soc` | `H2O_bse_exp.inp` with `&SOC` | triplets first (6.823), then singlets with W = 0: 17.161 instead of 7.804; stops afterwards because the potential has no SOC parameters |
| `explicit_kernel_none` | `H2O_bse_exp.inp` with `KERNEL NONE` | finishes, W = 0 without a message: 16.412 |
| `explicit_without_bse` | `H2O_bse_exp.inp` with `DO_BSE F` | segmentation fault |
| `explicit_gw_only` | `H2O_bse_exp.inp` with `DO_BSE_GW_ONLY T` instead of `DO_BSE T` | segmentation fault |
| `explicit_uks` | `H2O_bse_exp.inp` with `UKS T` | segmentation fault |
| `plain_uks` | `H2O.inp` with `UKS T` | segmentation fault |
| `plain_screening_rpa` | `H2O.inp` with `&SCREENING_IN_W RPA` | runtime error in `create_A` |
| `explicit_nlumo5`, `explicit_nlumo8` | `H2O_bse_exp.inp` with `NLUMO 5` / `NLUMO 8` | stops with a failed assertion, without an explanation |
| `plain_nlumo8` | `H2O.inp` with `NLUMO 8` | stops with an error (incompatible dimensions) |
| `sbse_singlet` | regtest `H2O_sbse.inp` | finishes, 12.210 |
| `sbse_no_explicit` | `H2O_sbse.inp` with `DO_EXPLICIT F` | finishes without a message, 2.779 |
| `sbse_triplet` | `H2O_sbse.inp` with `RKS_TRIPLETS T` | stops with a clear message |
| `sbse_triplet_no_explicit` | the same with `DO_EXPLICIT F` | segmentation fault |
| `w_only_explicit` | `DO_BSE_W_ONLY` and `DO_EXPLICIT` | stops with a clear message |
| `explicit_forces` | `H2O_bse_exp.inp` with `RUN_TYPE ENERGY_FORCE` and `&EXCITED_STATES` | stops with a clear message |
| `sbse_soc` | `H2O_sbse.inp` with `&SOC` | segmentation fault |
| `short_regtest_original` | regtest `H2O_bse_ao.inp`, 2 MPI ranks x 2 threads | 21.7 s |
| `short_regtest_3_states_cutoff_300` | the same with `NSTATES 3` and `CUTOFF 300` | 9.1 s, `CheckSum E` 0.60155470 |
