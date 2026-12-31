# TCDC experimental results

These data accompany the experimental evaluation of TCDC on an NVIDIA GeForce RTX 4090. The package contains selected machine-readable results and experiment logs. It covers inference performance, output agreement, and range checks. It excludes model binaries, images, keys, estimation of cryptographic security, and training code.

## Data guide

| Paper location | Files | Unit of observation |
| --- | --- | --- |
| Table 6 | noise_profile_full.csv and exp_noise_full.log | 47 summaries by operation and input subset. Subsets overlap. The log preserves some maxima with higher precision than the exported CSV. |
| Table 7 | stage1_operators.log | 7 exhaustive checks with 512 inputs each and 3 spot checks with 32 inputs each. The 128-stream timings refer to batches. |
| Table 8 and Fig. 2 | micro_bridging_real.csv and exp2_micro_bridging.log | 18 single-stream configurations, each summarized over 30 timed runs after 3 warm-ups. Times are in milliseconds. Individual repeat times are unavailable here. |
| Table 9, Fig. 3a and Section 5.6 | network_summary.csv and network_per_image.csv | 22 backend configurations and 136 individual execution records across three groups. |
| Table 9 and Fig. 3a | TCDC_matched_timings.csv | 21 model and image combinations run on all three backends. The model and the test-bin index together identify the pair. |
| Table 9, lower panel | fp_mod_verify.csv and exp_fp_*.log | Two plaintext reference records and six encrypted executions. The four logs include individual output vectors for these boundary cases. |
| Table 10 and Fig. 3b | layercheck_summary.csv | 28 summaries by model, backend, layer and stage. Multiple rows can refer to the same inputs. |
| Table B.1 and Table 9 accuracy column | layer_ranges_10k.csv | 22 layer records across five models. Accuracy is repeated for each layer of a model and refers to 10,000 plaintext test images per model. |

## How to read the network data

- In network_per_image.csv, main covers the 122 standard 9-bit shifted executions. The backend counts are 80 for tcdc and 21 each for redsec_seq and unfused_real. Each record contains predictions and the maximum logit discrepancy. The ten individual logits per execution are not stored here.
- overflow covers six unshifted executions on two inputs. The backend names end in _full. Compare to the modular reference using fp_mod_verify.csv. The plaintext comparison in network_per_image.csv uses the integer reference. In fp_mod_verify.csv the ptxt_only rows have no encrypted result, and -1 marks unavailable fields.
- precision covers eight executions with P equal to 2048 or 8192. These include cases where agreement failed. Keep them separate from the main sample.
- Model paths in the CSV files are identifiers. Test-bin indices refer to the class-interleaved test files used in the experiments. They are not original MNIST record numbers. Use model, backend and P to join the network summaries to individual runs. Times ending in _s are seconds, times ending in _ms are milliseconds. Accuracy and agreement fields in network_summary.csv are percentages on the encrypted evaluation subsets.
- The labels REDsec_Seq and redsec_seq denote the study's bitwise baseline. Unfused_TCDC and unfused_real denote Unfused TCDC. In the microbenchmark, full means standard ReLU and shift2 applies a two-bit right shift.

## Paired latency check

Sum the time columns over the 21 rows of TCDC_matched_timings.csv before dividing. The totals are 2828.89 seconds for the bitwise baseline, 2284.70 for Unfused TCDC and 1882.92 for TCDC. The pooled speedups are 1.502 and 1.213, respectively. Logged per-image times are rounded to 0.01 seconds. The separate aggregate CSV retains more precision.

## Provenance and processing

The source runs are from results_plan1, results_extra and results_noise_fp. The matched timing file was checked against the three backend logs for every pair. network_per_image.csv transcribes the per-image records from stages 2 through 7. network_summary.csv reproduces the corresponding rows from plan1_experiments.csv, excluding the extra sign-only control outside the reported comparisons. layer_ranges_10k.csv transcribes stage0_train_models.log and stage0_train_fmnist.log. Source log names are included for traceability. Six subset labels containing commas in noise_profile_full.csv have been quoted for standard CSV readers. Numeric strings were preserved. Figures and tables may round values for display.
