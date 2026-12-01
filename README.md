# LLM-Based Network Log Anomaly Detection

An experimental cybersecurity and natural language processing research project investigating zero-shot large language model (LLM) classification of MikroTik network logs in a wireless Internet service provider (WISP) environment.

## Research question

Can a general-purpose LLM distinguish normal network activity from anomalous events using raw log windows, without task-specific training? How reliable are its classifications and natural-language explanations?

## Methodology

1. Segment network logs into 1,000 non-overlapping windows of 10 non-empty log entries.
2. Assign ground-truth labels (NORMAL or ANOMALOUS).
3. Submit each window to GPT-4.1 Mini through the OpenAI Responses API using zero-shot prompting.
4. Record predicted labels, event categories, explanations and raw responses.
5. Compare predictions against the reference labels.

## Repository contents

| File | Purpose |
| --- | --- |
| `build_dataset.py` | Generate fixed-size log windows |
| `run_gpt_classification.py` | Run LLM classification |
| `dataset_1000_windows_labeled.csv` | Labeled experimental dataset |
| `gpt_results.csv` | Recorded model predictions and explanations |
| `Final_Exibit.docx` | Project document |

## Experimental results

The recorded zero-shot baseline uses ANOMALOUS as the positive class.

| Metric | Value |
| --- | ---: |
| Samples | 1,000 |
| Accuracy | 40.60% |
| Precision | 4.77% |
| Recall | 44.44% |
| F1-score | 8.62% |
| Balanced accuracy | 42.39% |
| False-positive rate | 59.66% |
| Majority-class accuracy baseline | 93.70% |

| Actual / Predicted | NORMAL | ANOMALOUS |
| --- | ---: | ---: |
| NORMAL | 378 | 559 |
| ANOMALOUS | 35 | 28 |

The results demonstrate substantial limitations of zero-shot classification on this imbalanced dataset. High false-positive rates motivate investigation of contextual prompting, temporal segmentation and alternative detection methods. Model explanations are not independently validated evidence of incidents.

## Reproducing the experiment

Requires Python and an OpenAI API key.

```bash
git clone https://github.com/leofab701/LLM_Network_log.git
cd LLM_Network_log
python -m venv .venv
source .venv/bin/activate
python -m pip install openai
```

Configure the `OPENAI_API_KEY` environment variable securely. To classify the existing labeled dataset:

```bash
python run_gpt_classification.py
```

This incurs API charges and overwrites `gpt_results.csv`; back up the existing results first. To generate a new dataset, configure `LOG_PATH` in `build_dataset.py` (default: `/var/log/mikrotik/sample_logs.txt`), run the script with at least 10,000 non-empty log lines, and supply ground-truth labels in the expected CSV.

## Limitations and future research

- Class imbalance and limited temporal context.
- High false-positive rate and lack of comparative model evaluation.
- Potential prompt injection through untrusted log entries.
- Future directions: few-shot prompting, statistical and machine-learning baselines, semantic and temporal segmentation, local LLMs, and structured output validation.

## Security and research status

Review and sanitize network logs before external API transmission or public sharing. Never commit API credentials. This is an experimental research prototype, not a production intrusion detection system. No software license has been specified.
