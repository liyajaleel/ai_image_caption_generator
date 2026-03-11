# AI Image Caption Generator

This project generates captions for images using a pretrained deep learning model.  
The system allows users to upload an image and automatically generates a descriptive caption.

## Objective
The goal of this project is to trace the lifecycle of data from user-uploaded images to the generated captions and analyze possible data integrity risks.

## Technologies Used
- Python
- Streamlit
- Hugging Face Transformers
- PyTorch
- Pillow

## Project Workflow

User Uploads Image  
↓  
Streamlit Web Interface  
↓  
Image Preprocessing (RGB conversion, resizing)  
↓  
Feature Engineering (Pixel → Tensor)  
↓  
Vision Transformer Encoder  
↓  
GPT-2 Language Decoder  
↓  
Caption Generation  
↓  
Display Caption

## Installation

Install dependencies using:

```
pip install -r requirements.txt
```

## Running the Application

Run the Streamlit app:

```
python -m streamlit run app.py
```

The application will open in your browser at:

```
http://localhost:8501
```

## Project Deliverables

- Data Lineage Diagram
- Provenance Risk Analysis
- Audit Readiness Checklist

## Model Used

The project uses a pretrained image captioning model from Hugging Face:

```
nlpconnect/vit-gpt2-image-captioning
```

This model combines a Vision Transformer encoder with a GPT-2 decoder to generate captions.

## Author

Liya Jaleel