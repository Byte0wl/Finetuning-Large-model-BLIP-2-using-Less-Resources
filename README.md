# Fine-tuning BLIP2 on Flickr8k for Image Captioning

This project fine-tunes a pretrained **BLIP2 vision-language model** on the **Flickr8k dataset** to generate captions for images.
The training is performed using **LoRA (Low-Rank Adaptation)** for parameter-efficient fine-tuning.

---

## 🚀 Features
- Uses **Flickr8k** dataset from Hugging Face Datasets
- Implements a **custom Dataset class** for images + captions
- Efficient fine-tuning with **LoRA**
- Local-only workflow (no Hugging Face Hub login required)
- Saves both the **model** and **processor** locally
- Includes an **inference cell** to test the fine-tuned model on custom images

---

## 📂 Notebook Workflow
1. **Setup** – Import libraries and load dataset 
2. **Dataset Class** – Define preprocessing for images and captions 
3. **Exploration** – Inspect dataset samples and shapes
4. **Model Loading** – Load base BLIP2 model and prepare for quantization
5. **LoRA Configuration** – Setup LoRA for fine-tuning
6. **Training Setup** – Define `TrainingArguments` (local saving only)
7. **Trainer Initialization** – Initialize Hugging Face `Trainer` with dataset + model
8. **Training** – Fine-tune BLIP2 with LoRA
9. **Saving** – Save the merged model and processor **locally**
10. **Inference** – Load the saved model and generate captions for test images

---

## 🛠 Requirements
- Python 3.8+
- PyTorch
- Hugging Face Transformers
- Datasets
- PEFT (for LoRA)
- Pillow (for image loading)

Install with:
pip install torch transformers datasets peft pillow

