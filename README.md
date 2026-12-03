<p align="center">
  <img src="./uuno-logo.png" alt="UUNO logo" width="145">
</p>

<h1 align="center">UUNO-1B-7B</h1>

<p align="center">
  <strong>An open bilingual Finnish–English Mixture-of-Experts language model trained from scratch.</strong>
</p>

<p align="center">
  <code>7B total parameters</code> · <code>1.3B active parameters</code> · <code>65K context</code> · <code>Finnish &amp; English</code>
</p>

---

## About UUNO

UUNO-1B-7B is a bilingual Finnish–English sparse Mixture-of-Experts (MoE) language model trained from scratch by Joonas Tapaninaho as part of his master's thesis at the University of Oulu. The model is based on a modified version of the OLMoE architecture and closely follows the OLMo 3 Think training recipe, extending it to support Finnish alongside English.

UUNO was pre-trained from scratch on approximately 1.5 trillion tokens, followed by mid-training, long-context expansion and reasoning-based post-training. The project aims to support open and reproducible language model research, with a particular focus on Finnish.

## Model checkpoints

The UUNO checkpoints from different training stages are available on Hugging Face.

| Model | Training stage | Hugging Face |
| :--- | :--- | :--- |
| UUNO-1B-7B-Pretrain | Pre-training | [Model weights](https://huggingface.co/Jtapsa/uuno-1B-7B-pretrain) |
| UUNO-1B-7B-Midtrain | Mid-training | [Model weights](https://huggingface.co/Jtapsa/uuno-1B-7B-midtrain) |
| UUNO-1B-7B-Long | Long-context expansion (final base model) | [Model weights](https://huggingface.co/Jtapsa/uuno-1B-7B-long) |
| UUNO-1B-7B-SFT | Supervised fine-tuning | [Model weights](https://huggingface.co/Jtapsa/uuno-1B-7B-sft) |
| UUNO-1B-7B-DPO | Direct preference optimization | [Model weights](https://huggingface.co/Jtapsa/uuno-1B-7B-dpo) |
| **UUNO-1B-7B-Think** | **RLVR (final reasoning model)** | [**Model weights**](https://huggingface.co/Jtapsa/uuno-1B-7B-think) |

## Repository status

> [!NOTE]
> This repository is currently under development. Training code, configurations, data preparation and translation scripts, evaluation results, and further documentation will be added soon.

## Contact

For questions regarding UUNO, its training process, or further technical details, feel free to contact:

**Joonas Tapaninaho** — [tapaninaho.joonas@gmail.com](mailto:tapaninaho.joonas@gmail.com)

---

<p align="center">
  <b>Developed by Joonas Tapaninaho at the University of Oulu.</b><br>
  Trained on the LUMI supercomputer.
</p>

<p align="center">
  <sub>The UUNO logo was generated using ChatGPT.</sub>
</p>
