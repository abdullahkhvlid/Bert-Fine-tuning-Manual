# Job-Resume Matcher (Educational Manual)

This project demonstrates a manual, beginner-friendly approach to matching job descriptions with resumes using Python, TensorFlow, and BERT. It is designed for educational purposes to help understand the end-to-end process of document parsing, text preprocessing, and machine learning model training.

## Overview

The goal of this project is to create a system that can:

1. Read job descriptions and resumes in ODT (OpenDocument Text) format.
2. Clean and prepare the text for processing.
3. Use a BERT-based neural network to score how well a resume matches a given job description.
4. Evaluate the predictions using basic metrics.

This project is not meant for production use but serves as a detailed, step-by-step learning tool.

## Features

* Upload and extract ODT files containing job descriptions and resumes.
* Parse ODT files into readable text using `odfpy`.
* Clean and normalize text data.
* Pair resumes with job descriptions and assign manual labels for supervised training.
* Train a BERT-based regression model to predict match scores.
* Evaluate predictions with Mean Squared Error (MSE), Mean Absolute Error (MAE), and accuracy within a margin.
* Test the model on new job-resume pairs.

## Requirements

* Python 3.8 or higher
* Google Colab (recommended for GPU support)
* Libraries:

  * odfpy
  * tensorflow
  * transformers
  * numpy
  * os
  * zipfile

Install missing packages using pip:

```python
!pip install odfpy transformers tensorflow numpy
```

## Folder Structure

```
project/
│
├─ data_folder/          # Extracted training job and resume files
│   └─ jobf/
│       ├─ jd.odt        # Job description
│       ├─ resume1.odt
│       ├─ resume2.odt
│       └─ ...
│
├─ test_data/            # Extracted test job and resume files
│   └─ jobff/
│       ├─ jd2.odt
│       ├─ jd2r1.odt
│       └─ ...
│
├─ main.ipynb            # Colab notebook containing all code
└─ README.md
```

## Usage Guide

1. **Upload Data**
   Upload your ZIP file containing job descriptions and resumes in ODT format.

2. **Extract Files**
   Extract files to a folder for processing.

3. **Read ODT Files**
   Use the provided `read_odt` function to extract text from job descriptions and resumes.

4. **Clean and Prepare Text**
   Apply `clean_text` and `prepare_text` to remove unwanted characters and normalize the text.

5. **Create Job-Resume Pairs**
   Pair each resume with the job description and assign labels (manual scores between 0 and 1 for educational purposes).

6. **Train BERT-based Model**

   * Tokenize job and resume text using `BertTokenizer`.
   * Train a simple regression model with `TFBertModel` to predict matching scores.
   * Use mean squared error for loss calculation.

7. **Evaluate Model**
   Test the model on training or new data and calculate:

   * Mean Squared Error (MSE)
   * Mean Absolute Error (MAE)
   * Accuracy within ±0.1 margin

8. **Predict New Matches**
   Load new job and resume ODT files, prepare the text, and compute the match score.

## Example Output

```
Resume jd2r1.odt: Predicted=0.72, Actual=0.75
Match Score: 0.72/1.0
Percentage: 72%
MSE: 0.0015
MAE: 0.030
Accuracy (±0.1): 80%
```

## Educational Notes

* This project demonstrates manual preprocessing and model training.
* The labels are manually assigned for educational understanding.
* The model uses a simple regression layer on top of BERT to predict match scores.
* Beginners can follow this project to understand:

  * ODT file handling in Python
  * Text cleaning and normalization
  * Transformer-based embeddings
  * Regression model training
  * Evaluation of predictions

## Disclaimer

This project is for **educational purposes only**. It is not optimized for production, large datasets, or real-world recruitment applications. It focuses on understanding the workflow of document parsing, preprocessing, and BERT-based model training.
