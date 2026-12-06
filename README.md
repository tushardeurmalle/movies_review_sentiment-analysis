
# IMDb Movie Review Sentiment Analysis using DistilBERT

A Natural Language Processing (NLP) project that uses a fine-tuned Transformer model, **DistilBERT**, to classify movie reviews as **Positive** or **Negative**.

## About the Project

Sentiment analysis is the process of identifying opinions or emotions expressed in text.

In this project, I fine-tune a pre-trained DistilBERT model using the IMDb movie review dataset to perform binary sentiment classification.

The model predicts whether a given movie review expresses positive or negative sentiment.

## Dataset

- **Dataset:** IMDb Movie Reviews
- **Source:** Hugging Face
- **Dataset ID:** `stanfordnlp/imdb`
- **Training Samples:** 25,000
- **Testing Samples:** 25,000
- **Text Column:** `text`
- **Label Column:** `label`

### Labels

- `0` = Negative
- `1` = Positive

Dataset Link: https://huggingface.co/datasets/stanfordnlp/imdb

## Model Used

**DistilBERT (distilbert-base-uncased)**

DistilBERT is a smaller and faster version of BERT. It is suitable for NLP tasks and provides good performance with fewer computational resources.

Model Link: https://huggingface.co/distilbert/distilbert-base-uncased

## Technologies Used

- Python
- PyTorch
- Hugging Face Transformers
- Hugging Face Datasets
- Hugging Face Evaluate
- Scikit-learn
- Matplotlib
- Google Colab

## Project Workflow

1. Install required Python libraries.
2. Load the IMDb dataset from Hugging Face.
3. Explore and understand the dataset.
4. Analyze positive and negative review distribution.
5. Load the DistilBERT tokenizer.
6. Tokenize movie reviews.
7. Load the pre-trained DistilBERT model.
8. Fine-tune the model using the training dataset.
9. Evaluate the model using the test dataset.
10. Calculate Accuracy, Precision, Recall and F1-Score.
11. Generate a Confusion Matrix.
12. Test the model using custom movie reviews.
13. Save the trained model and tokenizer.

## Model Evaluation

The model is evaluated using the following metrics:

| Metric | Description |
|---|---|
| Accuracy | Measures overall correct predictions |
| Precision | Measures how many predicted labels are correct |
| Recall | Measures how many actual labels are correctly identified |
| F1-Score | Harmonic mean of Precision and Recall |
| Confusion Matrix | Shows correct and incorrect predictions |

### Results

Update this table with your actual results after model training.

| Evaluation Metric | Score |
|---|---|
| Accuracy | Add your result |
| Precision | Add your result |
| Recall | Add your result |
| F1-Score | Add your result |

## Example Predictions

### Positive Review

**Input:**
"The acting was fantastic, the story was amazing, and I really enjoyed watching this movie."

**Expected Output:** POSITIVE

### Negative Review

**Input:**
"The movie was boring, the acting was terrible, and the story was disappointing."

**Expected Output:** NEGATIVE

## How to Run the Project

### Step 1: Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/imdb-sentiment-analysis.git
```

### Step 2: Open the Notebook

Open the `.ipynb` file using Google Colab or Jupyter Notebook.

### Step 3: Install Dependencies

```bash
pip install torch transformers datasets evaluate accelerate scikit-learn matplotlib
```

### Step 4: Run the Notebook

Execute all notebook cells from top to bottom.

The dataset and pre-trained model will be downloaded automatically.

### Step 5: Test Custom Reviews

Enter your own movie reviews to predict whether they express positive or negative sentiment.

## Project Structure

```text
imdb-sentiment-analysis/
│
├── README.md
├── imdb_sentiment_analysis.ipynb
└── requirements.txt
```

## Future Improvements

- Develop a Streamlit web application.
- Create an interactive sentiment analysis interface.
- Compare DistilBERT with other Transformer models.
- Improve predictions for sarcastic and mixed-sentiment reviews.
- Deploy the trained model online.
- Publish the fine-tuned model on Hugging Face Hub.

## Learning Outcomes

Through this project, I learned:

- Fundamentals of Natural Language Processing.
- Working with Hugging Face datasets.
- Text preprocessing and tokenization.
- Transformer architecture and DistilBERT.
- Fine-tuning pre-trained models.
- Model evaluation using classification metrics.
- Making predictions using a trained NLP model.

## References

- IMDb Dataset: https://huggingface.co/datasets/stanfordnlp/imdb
- DistilBERT Model: https://huggingface.co/distilbert/distilbert-base-uncased
- Hugging Face Documentation: https://huggingface.co/docs/transformers

---

**Project Title:** IMDb Movie Review Sentiment Analysis  
**Domain:** Natural Language Processing (NLP)  
**Model:** DistilBERT  
**Task:** Binary Sentiment Classification
