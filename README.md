# LLM_HALLUCINATION_DETECTION
A project exploring the detection and analysis of hallucinations in Large Language Models
# LLM Hallucination Detection

## About the Project
This project focuses on detecting hallucinations in Large Language Models (LLMs) using Natural Language Processing and DistilBERT. It classifies AI-generated text as either accurate or hallucinated.

## Technologies Used
- Python
- DistilBERT
- Hugging Face Transformers
- PyTorch
- Google Colab
- NLP

## Dataset
- WikiBio GPT-3 Hallucination Dataset
- 1,908 extracted sentences
- 80:20 training and testing split

## Methodology
1. Collected and preprocessed the dataset.
2. Converted text annotations into binary labels.
3. Used DistilBERT for text classification.
4. Applied tokenization and configured model parameters.
5. Generated predictions to identify potential hallucinations.

## Evaluation Results

| Metric | Score |
|---|---:|
| Accuracy | 58.3% |
| Precision | 58.3% |
| Recall | 100% |
| F1-Score | 0.7368 |
| Specificity | 0% |

The evaluation showed that the model identified all hallucinated samples but also incorrectly classified clean samples as hallucinations.

*Note: Evaluation was based on 12 samples.*

## Future Improvements
- Improve classification accuracy.
- Reduce false positive predictions.
- Evaluate using larger datasets.
- Explore additional hallucination detection techniques.

## Author
Minha Kadheeja  
B.Tech Computer Science and Engineering

