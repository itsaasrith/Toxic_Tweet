This project focuses on toxic speech detection using Large Language Models (LLMs) and examines how different prompt engineering techniques influence model performance. Instead of training a traditional machine learning classifier, the project leverages prompt-based learning with the Mistral AI API to classify text as Toxic or Non-Toxic.

The core objective is to experimentally compare four widely used prompting strategies:

Zero-Shot Prompting

One-Shot Prompting

Few-Shot Prompting

Chain-of-Thought (CoT) Prompting

Each prompting method provides a different level of guidance to the model, ranging from no examples (zero-shot) to structured, step-by-step reasoning (chain-of-thought).
🧠 Problem Statement

Online platforms face significant challenges in moderating toxic content such as harassment, insults, and hate speech. While LLMs can assist in content moderation, their performance heavily depends on how instructions are framed. This project investigates how prompt design affects accuracy, consistency, and reasoning quality when detecting toxic language.

🧪 Methodology

A small but carefully designed dataset containing ambiguous and borderline sentences was created to highlight differences between prompt types. Each sentence is evaluated using all four prompting strategies through the Mistral AI model. The predictions are collected, compared against ground-truth labels, and analyzed using accuracy metrics and qualitative observations.

Additionally, an interactive Streamlit web application was developed to allow real-time testing of different prompt strategies and to visualize model outputs and reasoning.

📊 Key Findings

Zero-Shot prompting serves as a baseline but often struggles with subtle or contextual toxicity.

One-Shot prompting provides minor improvements by offering a single reference example.

Few-Shot prompting significantly improves classification accuracy and consistency by enabling pattern learning.

Chain-of-Thought prompting delivers the best performance by encouraging structured reasoning and transparent decision-making.

⚠️ Safety and Bias Considerations

The project also explores ethical aspects of toxic speech detection, including:

Risk of misclassifying neutral or critical language as toxic

Sensitivity to cultural context, sarcasm, and dialects

Vulnerability to adversarial inputs designed to bypass moderation

These observations emphasize the importance of responsible AI deployment and the need for complementary moderation mechanisms.
