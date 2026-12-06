# Ageing and breast cancer | R2 research materials

Companion materials for **Prioritizing Age-Associated Genes in Breast Cancer Through Cross-Cohort Replication and Tumour Composition Analysis**.

## Download and reproduce

- [Full R2 reproducibility archive](Breast_Cancer_R2_Reproducibility.zip): public-input instructions, analysis scripts, derived results, exact source tables, figure generators, editable SVGs, PDF and 600 dpi PNG exports, and a SHA-256 manifest. Extract the archive and start with its internal README. Raw patient-level data and peer-review files are not included.
- Final manuscript artwork: [Fig. 1](Fig1.png), [Fig. 2](Fig2.png), [Fig. 3](Fig3.png), [Fig. 4](Fig4.png), [Fig. 5](Fig5.png), and [Supplementary Fig. S1](FigS1.png). The matching vector exports are in this directory.
- Key numerical results: [matched-control summary](S10_Matched_control_summary.json), [1,000 control draws](S10_Matched_control_counts.csv), [complete reconstructed external-test table](S11_Table_S5_reconstructed_locked_40.csv), and [composition sensitivity](S12_Table_S6_composition_all_models.csv).

## Verified results and scope

- **Original 1,079-tumour discovery cohort:** eight of 40 selected genes replicated directionally in 104 GSE42568 tumours.
- **Public 1,094-tumour reconstruction:** 84 of 304 eligible GenAge genes met the adjusted threshold, versus a matched median of 70 (empirical P = 0.073926). Seven of the newly selected 40 met the directional criterion in the same GSE42568 cohort; all seven were among the original eight. This was not a second independent replication.
- **Composition and subtype sensitivity:** all 12 directions were preserved in the matched 799-tumour analysis; seven retained statistical support at a 5% false discovery rate after joint adjustment.
- **Separate constructed workflow benchmark:** in 760 scenarios, the bounded and strong deterministic workflows tied on policy conformance (100%). Agreement with prescribed actions was 100% versus 84.2%, with differences confined to transient failures and resource stress.

The molecular results concern age at diagnosis, not validated clinical biomarkers or therapeutic targets. The benchmark does not validate biological claims or clinical performance. Historical pathway enrichment is not a biological result in R2. The [historical source and frozen benchmark](https://github.com/DoctorSukhera/breastcancer/tree/4789c28769ee02dcc68ca2c55a89505f184adc7e) are preserved.
