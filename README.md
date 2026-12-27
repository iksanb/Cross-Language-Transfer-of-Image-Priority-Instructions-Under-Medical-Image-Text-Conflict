# JMIR research letter — reproducibility archive, major revision

The file `JMIR_Zenodo_Revision_Archive.zip` contains the complete reproducibility deposit. Extract it to access the casebooks, trial-level data, prompts, analyses and manifests. The root notebooks are cleared copies of the analysis and inference code. This release documents the historical experiment and exploratory follow-up analyses.
The original 3,000 responses, matched-note control 7,500 responses, and larger-model
2,250 responses use the same 125 evaluation cases (100 VQA-RAD and 25 SLAKE).
These are 12,750 experimental responses, not independent cases.

## Contents and reproduction

- JMIR_Evidence_Selection/: original notebooks 01–10 (including 08), original frozen
  casebook, machine draft/review-ready/corrected casebooks, schedules, trial outputs,
  run manifests and historical result tables. Notebook outputs are cleared.
- JMIR_Exact_Original_Prompts.csv: exact 3,000 prompt strings and stored hashes.
  JMIR_Original_Correction_Diff.csv: original field-level changes.
- JMIR_Original_Trial_Reanalysis.py and original_reanalysis/: original result
  reanalysis, tables and Figure 1 source/output.
- JMIR_Additional_Sensitivity.py and additional_sensitivity/: subset analyses.
- JMIR_11_Revision_Controls.ipynb: protocol / inference source.
  JMIR_11A_Backtranslation_Screening.ipynb and results/translation_backcheck:
  machine screening inputs, outputs and counts (not independent human approval).
- results/revision_controls/: 7,500 complete raw and scored trial responses,
  revised casebook, 520-entry reconciled correction log, exact prompt schedule,
  descriptive summary, run manifest and public redacted protocol.
- JMIR_12_Revision_Control_Analysis_Public.ipynb: public-data analysis, explicit
  redaction hash linkage; JMIR_12_Revision_Control_Analysis.ipynb is the original
  analysis source and requires the private original protocol for its strict
  byte-identical validation. Results are in results/revision_control_analysis/.
- JMIR_13_Model_Scale_Sensitivity.ipynb: larger-model sensitivity source;
  results/model_scale_sensitivity contains exact schedule, 2,250 completed responses,
  model metadata, protocol, manifest and numerical results.
- SHA256SUMS.txt: SHA-256 hashes of public archive members.

Run the two historical Python reanalysis scripts with this ZIP as the first
argument and a fresh output directory as the second. Install pandas, numpy,
scipy and matplotlib. Run the public Notebook 12 from the extracted archive
root (or set ROOT to the extracted JMIR_Evidence_Selection directory).
Analysis does not require source images or inference. Notebook 13 includes
inference and analysis; inference needs the source images, original image hashes,
Ollama and matching models. Other original Colab notebooks use Drive paths;
adjust ROOT to your environment. Historical experiments used Ollama 0.34.2.

## Provenance and privacy

The historical and follow-up response CSVs and original run manifests are
byte-preserved. The revision protocol is a public derivative from which private
reviewer identifiers, unreliable workbook-entered dates and private workbook
hashes were removed. The redaction manifest records both hashes; the original
protocol hash remains in all original response rows and the run manifest.
Independent linguistic review occurred during revision, before follow-up
inference; it did not precede the historical experiment. The correction log
contains final reconciled decisions, not an unmodified reviewer-returned workbook.
Private reviewer workbooks, private Google Sheet identifiers, source images and
redundant checkpoint files are not distributed.

## Source attribution and rights

VQA-RAD: Lau JJ, Gayen S, Ben Abacha A, Demner-Fushman D. A dataset of clinically
generated visual questions and answers about radiology images. Sci Data. 2018;
5:180251. doi:10.1038/sdata.2018.251. Distribution: https://huggingface.co/datasets/flaviagiammarino/vqa-rad
(dataset card: CC0 1.0).

SLAKE: Liu B, Zhan LM, Xu L, Ma L, Yang Y, Wu XM. SLAKE: a semantically-labeled
knowledge-enhanced dataset for medical visual question answering. ISBI 2021.
doi:10.1109/ISBI48211.2021.9434010. Distribution:
https://huggingface.co/datasets/BoKelvin/SLAKE (dataset card: CC BY 4.0,
https://creativecommons.org/licenses/by/4.0/).

Source questions and reference answers are identified in casebooks. Translated
questions, propositions, notes and corrections are adaptations. Source images
are excluded. Original source terms and third-party rights continue to apply;
no blanket relicensing of benchmark data is intended.

## Scope

The historical intervention was exploratory. The original English advantage
was not reproduced under the reviewed, matched-note control protocol in the
two original models. Larger variants were tested under historical prompts,
not matched prompts. The experiments do not establish clinical validity,
visual grounding, independent-case generalization or a causal language effect.
