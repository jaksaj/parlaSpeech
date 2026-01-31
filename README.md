# ParlaSpeech-HR ASR Experiments

This project reproduces the paper’s practical experiments on Croatian parliamentary speech using parameter-efficient fine-tuning (LoRA) with multiple ASR models.

## Notebooks (run order)
1. 00_setup.ipynb — install dependencies and check environment
2. 01_data_prep.ipynb — download ParlaSpeech-HR and build 2h/5h/10h/20h subsets
3. 02_training_utils.ipynb — shared helpers for preprocessing and metrics
4. 03_whisper_small_lora.ipynb — Whisper Small + LoRA
5. 04_wav2vec2_xlsr_lora.ipynb — Wav2Vec2-XLS-R-300M + LoRA
6. 05_mms_lora.ipynb — MMS-300M + LoRA
7. 06_wav2vec2_bert_lora.ipynb — Wav2Vec2-BERT + LoRA (fallback if OOM)
8. 07_results_compare.ipynb — plots and comparison

## Important setup notes
- Update `dataset_id` in each notebook to the exact Hugging Face dataset ID for ParlaSpeech-HR.
- The training notebooks should be run on a GPU machine. The laptop can be used for setup and data preparation.
- Results are saved to `results/*.csv` and aggregated in 07_results_compare.ipynb.

## Metrics
The notebooks compute and log:
- WER and CER (validation + test)
- Inference latency (ms)
- Peak GPU memory (GB)

## Outputs
- Fine-tuned checkpoints under `runs/`
- CSV result files under `results/`
- Plots generated in 07_results_compare.ipynb
