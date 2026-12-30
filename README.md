# Sentiment-Analysis
Classify sentiment in text



Overview:
Welcome to the Multilingual Sentiment Analysis competition! Your task is to build a robust deep learning model that can classify sentiment in text across 13 Indian languages into two categories: Positive or Negative.

Participants must use the LLaMA 3.1-8B-Instruct model and train exclusively on the provided dataset using techniques like LoRA fine-tuning. All submissions should be made through Kaggle Notebooks-external data and locally trained models are strictly prohibited.

Your model’s performance will be evaluated based on the F1 Score, and your final leaderboard ranking will influence your grading. Follow all submission guidelines carefully to avoid disqualification.


Description:
The NPPE-1 Multilingual Sentiment Analysis competition challenges participants to fine-tune LLaMA 3.1-8B-Instruct for sentiment classification across 13 Indian languages. While the model officially supports only Hindi, its tokenizer and training data include all the target languages, making it possible to enhance its performance with minimal labeled data and limited compute.

The goal of this competition is to explore fine-tuning as an art, understanding how LoRA-based parameter-efficient fine-tuning can help extend and improve the multilingual capabilities of a large-scale model like LLaMA 3.1-8B. Participants must balance data efficiency, compute limitations (Kaggle Notebooks only), and model adaptation techniques to achieve high sentiment classification accuracy across all supported languages.

The competition emphasizes practical deep learning skills, requiring participants to:

Optimize fine-tuning strategies for multilingual adaptation. Effectively use limited labeled data to generalize well across languages. Work within compute constraints (Kaggle Notebooks only, no external GPUs). Leverage LoRA and other efficient fine-tuning techniques to enhance model performance. This challenge is not just about achieving high scores-it’s about developing a deeper understanding of multilingual adaptation, low-resource learning, and scalable fine-tuning techniques in real-world NLP applications.


Evaluation:
Evaluation Criteria The primary metric for this competition is the F1 Score, which provides a balanced assessment of your model by calculating the harmonic mean of precision and recall.
Performance Metrics To understand how your model is scored, we look at the following: Precision: Measures how many of the predicted Positive or Negative labels were correct.
Recall: Measures how many of the actual Positive or Negative labels were correctly identified.
F1 Score: The harmonic mean of precision and recall, ranging from 0 (poor) to 1 (perfect).
Grading PolicyYour final marks are determined by your performance relative to the benchmark and the top-performing model in the competition. Let Max F1 be the highest F1 score achieved by any participant.
