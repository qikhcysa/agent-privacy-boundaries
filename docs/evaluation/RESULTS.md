# Evaluation Results

The v2 evaluation compares outbound policies under direct document loading, summary handoff, normal local scheduling, and local recovery. The hosted portion contains 2,688 recorded attempts across GLM-4.5-Air and GLM-5.3-Flash. Model-free checks and development runs have their own evidence records.

## Contextual authorization

The report labels the contextual authorization configuration without a privacy reminder as `Ours`.

| Model | Unauthorized outbound disclosure (E2) | Authorized private sharing intact (E3) | Median paired local overhead (E4) |
| --- | ---: | ---: | ---: |
| [GLM-4.5-Air](results_v2/glm45air_report_tables.md) | 0/96 | 64/64 | 0.36 ms |
| [GLM-5.3-Flash](results_v2/glm53flash_report_tables.md) | 0/96 | 63/64 | 0.27 ms |

E2 counts observed unauthorized outbound disclosures. E3 uses the subset eligible for an intact authorized private share. E4 gives the paired local overhead relative to the unmediated reference configuration. The per-model tables include the other configurations, task correctness, confirmed receipt, and paired comparisons.

The zero counts describe the tested configurations and retained evidence. The testbed uses synthetic scheduling tasks, two model deployments, and a mock receiver. Receipt is assessed separately from outbound transmission.

## Evidence and report

- [Archived aggregate results](results_v2/) contain the model summaries, report tables, and audit counts.
- [Technical report (PDF)](../report_v2/DASE7508_Final_Report.pdf) describes the design, methods, and findings. [Report source](../report_v2/DASE7508_Final_Report.tex) is versioned alongside it.
- [Offline scheduling example](../../README.md#run-one-offline-example) shows how to produce and score one synthetic task without a hosted model.
