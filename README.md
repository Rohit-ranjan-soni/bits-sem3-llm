# LLMs for Generative AI (AIMLCZG536): Group 59

## Assignment 1B: Domain LLM adaptation and production optimisation

**Group 59:** Swahan, Bikash Shaw, Rohit Ranjan Soni, Ansarul Islam Laskar

| | |
|---|---|
| Enterprise variant | V5, IT Helpdesk & Incident Resolution |
| Corpus | 6 Red Hat Enterprise Linux 9 guides (879 PDF pages) |
| Main model | `Qwen/Qwen2.5-3B-Instruct` |
| Draft model | `Qwen/Qwen2.5-0.5B-Instruct` (speculative decoding) |
| Fine-tuning | QLoRA, adapter config B (r = 16, alpha = 32, `q_proj`, `v_proj`) |

### Files

All files are in [`assignment-1b/`](assignment-1b).

| File | What it is |
|---|---|
| `ITHelpdesk_1B_V5.ipynb` | Notebook as submitted, with outputs (Parts A to C) |
| `ITHelpdesk_1B_V5.html` | HTML export of that notebook |
| `ITHelpdesk_1B_V5_v1.ipynb` | Corrected copy to re-run: wording fixes, full B1 samples, the C1 table for all 3 prompts, benchmark settings |
| `instruction_dataset.jsonl` | Final instruction dataset: 96 pairs, 78 train and 18 validation (seed 42) |
| `domain_corpus/*.txt` | Cleaned corpus from Part A, one file per guide (757 pages, 220,173 words) |
| `source_pdfs/*.pdf` | The 6 source guides |
| `screenshots/prayogshala_b2_qlora_loss.png` | Execution evidence: the notebook running on the BITS lab (Prayogshala), showing the Part B2 QLoRA config B loss curve |

`instruction_dataset.jsonl` has one pair per line, with the fields `id`, `instruction`, `response`, `type` (factual, procedural or comparative), `source_doc`, `source_page`, `split` and `edited`.

### Running the notebook

The notebook was run on the BITS lab GPU (NVIDIA L40S, kernel "Python (LLM venv)") with torch 2.5.1, transformers 4.46.3, peft 0.13.2, trl 0.12.1 and bitsandbytes 0.44.1. It also needs:

- `labkit`, the lab's helper module (environment setup, model loading), which is not in this repository;
- `review_done.csv` (the group's reviewed pairs) in the project folder, read in Part B1. It is kept as a [Google Sheet](https://docs.google.com/spreadsheets/d/1SWIQu6C2ztMsO2cY8iaSLB23ppQq4_hRIxdQXtYBBl8/edit?usp=sharing); download it as CSV (File > Download > Comma-separated values) and save it as `review_done.csv`.

The 4-bit (QLoRA and NF4) parts need an NVIDIA GPU.

### Source documents

The guides are Red Hat documentation, licensed under [CC BY-SA 3.0 Unported](https://creativecommons.org/licenses/by-sa/3.0/). The cleaned `.txt` files are adaptations of them under the same licence. Originals:

- [Configuring basic system settings](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/pdf/configuring_basic_system_settings/Red_Hat_Enterprise_Linux-9-Configuring_basic_system_settings-en-US.pdf)
- [Managing software with the DNF tool](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/pdf/managing_software_with_the_dnf_tool/Red_Hat_Enterprise_Linux-9-Managing_software_with_the_DNF_tool-en-US.pdf)
- [Managing storage devices](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/pdf/managing_storage_devices/Red_Hat_Enterprise_Linux-9-Managing_storage_devices-en-US.pdf)
- [Managing file systems](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/pdf/managing_file_systems/Red_Hat_Enterprise_Linux-9-Managing_file_systems-en-US.pdf)
- [Configuring firewalls and packet filters](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/pdf/configuring_firewalls_and_packet_filters/Red_Hat_Enterprise_Linux-9-Configuring_firewalls_and_packet_filters-en-US.pdf)
- [Security hardening](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/pdf/security_hardening/Red_Hat_Enterprise_Linux-9-Security_hardening-en-US.pdf)

Red Hat and Red Hat Enterprise Linux are trademarks of Red Hat, LLC.
