# Test runs with the third version of cp2k/cp2k pull request 7466 (1 Jan 2027)

One water molecule (or N₂ where stated), inputs of the regtests `QS/regtest-tddfpt-bse` with small changes, commit `e2cab46290`, 4 MPI ranks x 1 thread unless stated otherwise.
Each folder contains the input (`.inp`), the output (`.out`) and, if kept, the error output (`err`). Excitation energies in eV, `CheckSum E` (the number compared in the regtests) in Hartree.

| Folder | Input | Result |
|---|---|---|
| `H2O_bse_exp` | regtest `H2O_bse_exp.inp` | 7.805 |
| `explicit_soc` | `H2O_bse_exp.inp` with `&SOC` | triplet first (6.823), then the singlet with W = 0: 17.161 instead of 7.805; stops afterwards because the potential has no SOC parameters |
| `explicit_kernel_none` | `H2O_bse_exp.inp` with `KERNEL NONE` | 16.413, W = 0 without a message |
| `explicit_reduced` | `H2O_bse_exp.inp` with `&REDUCED_EXCITATION_SPACE`, only the two highest occupied orbitals active | 6.883 without a message |
| `plain_reduced` | the same with `DO_EXPLICIT F` | stops: "cp_fm_matvec: incompatible dimensions" |
| `ao_cholesky_reduced` | the same with `DO_AO` | stops with a clear message |
| `plain_exp` | `H2O_bse_exp.inp` with `DO_EXPLICIT F` | 7.805 |
| `plain_exp_abba` | the same with `TDA OFF` in `&GW%BSE` | stops: "Matrix (A-B) is not positive definite" |
| `explicit_abba` | `H2O_bse_exp.inp` with `TDA OFF` in `&GW%BSE` | stops: "Matrix (A-B) is not positive definite" |
| `plain_screening_rpa` | `DO_BSE` with `&SCREENING_IN_W RPA` | segmentation fault in `create_A` |
| `H2O_bse_exp_ao` | regtest `H2O_bse_exp_ao.inp` | stops: `AO_METHOD RI` needs the `&BSE` section in `&GW` |
| `ao_cholesky` | the same with `AO_METHOD CHOLESKY` | 7.786, `CheckSum E` 0.28613688 |
| `ao_cg` | the same with `AO_METHOD CG` | 7.786, `CheckSum E` 0.28613688 |
| `ao_ri_with_bse_section` | the same with `AO_METHOD RI` and `&BSE` in `&GW` | 7.804 |
| `H2O_bse_exp_ao_cholesky` | regtest `H2O_bse_exp_ao_cholesky.inp` | 7.804, `CheckSum E` 0.28680305 |
| `H2O_bse_exp_ao_chol_gpw` | regtest `H2O_bse_exp_ao_chol_gpw.inp` | 7.802, `CheckSum E` 0.28670805 |
| `H2O_sbse` | regtest `H2O_sbse.inp` (10 states) | 12.210, `CheckSum E` 2.4497188 |
| `H2O_sbse_ao` | regtest `H2O_sbse_ao.inp` (10 states) | 12.210, `CheckSum E` 2.4497187 |
| `H2O_sbse_debug` | regtest `H2O_sbse_debug.inp` (10 states) | 12.210, `CheckSum E` 2.4518170: only the tenth state is different |
| `sbse_9_states` | `H2O_sbse.inp` with 9 states | `CheckSum E` 2.2214283 |
| `sbse_ao_9_states` | `H2O_sbse_ao.inp` with 9 states | `CheckSum E` 2.2214283 |
| `sbse_debug_9_states` | `H2O_sbse_debug.inp` with 9 states | `CheckSum E` 2.2214283 |
| `sbse_9_states_2x2` | `H2O_sbse.inp` with 9 states, 2 MPI ranks x 2 threads | `CheckSum E` 2.2214283 |
| `sbse_ao_9_states_2x2` | `H2O_sbse_ao.inp` with 9 states, 2 MPI ranks x 2 threads | `CheckSum E` 2.2214283 |
| `sbse_debug_9_states_2x2` | `H2O_sbse_debug.inp` with 9 states, 2 MPI ranks x 2 threads | `CheckSum E` 2.2214283 |
| `n2_plain` | N₂, `DO_BSE` | 8.674, 8.686, 8.778 |
| `n2_explicit` | N₂, `DO_EXPLICIT` | 8.674, 8.686, 8.778 |
| `n2_ao_ri` | N₂, `DO_AO`, `AO_METHOD RI` | 8.674, 8.686, 8.778 |
| `n2_ao_ri_cholesky` | N₂, `DO_AO`, `AO_METHOD RI_CHOLESKY` | 8.674, 8.686, 8.778 |
| `n2_ao_cg` | N₂, `DO_AO`, `AO_METHOD CG` | 8.656, 8.666, 8.762 |
| `ao_without_explicit` | `H2O_bse_ao.inp` without `DO_EXPLICIT` | 7.804: `DO_AO` works now |
| `explicit_without_bse` | `DO_EXPLICIT` without `DO_BSE` | 7.804, works now |
| `sbse_no_explicit` | `H2O_sbse.inp` with `DO_EXPLICIT F` | 12.210, works now |
| `sbse_soc` | `H2O_sbse.inp` with `&SOC` | stops with a clear message |
| `explicit_uks` | `H2O_bse_exp.inp` with `UKS T` | stops with a clear message |
