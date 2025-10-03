# Vatsal LLM Chatbot (1.1B Parameters)

A lightweight, high-performance large language model (LLM) chatbot built for conversational AI applications. This project demonstrates how to run, fine-tune, and interact with a 1.1B parameter model locally.

---

## Creator
![Vatsal Photo](vatsal_profile.jpg)

---

## Vatsal LLMs Chatbot Implementation with Gradio

We offer an easy way to interact with Vatsal LLMs. This guide explains how to set up a local Gradio demo for a chatbot using TinyLlama.  

A demo is also available on:  
- Hugging Face Space: [TinyLlama/tinyllama_chatbot](https://huggingface.co/spaces/TinyLlama/tinyllama-chat)  
- Colab: [Colab Notebook](https://colab.research.google.com/drive/1qAuL5wTIa-USaNBu8DH35KQtICTnuLsy?usp=sharing)

---

## Features

- **1.1B Parameter Model** – Small enough for local experimentation, yet powerful for meaningful conversations.  
- **Interactive Chat** – Terminal, GUI, and Gradio-based interfaces.  
- **Customizable** – Fine-tune for specific domains or tasks.  
- **Python-based** – Easy to integrate with Python projects.  

---

## Requirements

- Python >= 3.8  
- PyTorch >= 2.0  
- Transformers >= 4.34.0  
- Gradio >= 4.13.0  
- CUDA (optional, for GPU acceleration)  

Install dependencies and than Run the LLM :

```bash
pip install -r requirements.txt -c constraints.txt

python chat_gradio/app.py 
