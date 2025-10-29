README
This repository provides a comprehensive solution for fine-tuning the Llama-2 model using financial data from Yahoo Finance, retrieving related news articles, and gathering detailed company information. Additionally, it integrates this functionality with the LangChain framework, allowing seamless switching between different language model prompts and enabling detailed financial analysis.

Required Packages
huggingface_hub
datasets
transformers
loguru
tokenizers
langchain
bitsandbytes
accelerate==0.30.0
peft==0.4.0
trl==0.4.7
guardrail-ml==0.0.12
flash-attn --no-build-isolation
FlagEmbedding
bert-score
duckduckgo_search
scikit-learn
sqlite3 (included in Python standard library)


Summary of the Files

1. fine_tunning_lamma_model_yfinance.ipynb
In this notebook, we focus on fine-tuning the Llama-2 model using financial data from Yahoo Finance. The process involves several key steps:

Data Preparation: We gather historical stock data and related news articles for multiple companies (e.g., TESLA, FACEBOOK, APPLE, MICROSOFT) and save this data in CSV format for further use.
Data Processing: We process the stock data to calculate weekly returns, categorize these returns, and map them into descriptive labels. Additionally, we fetch and format news articles related to each stock.
Fine-Tuning Setup: We configure the Llama-2 model with Low-Rank Adaptation (LoRA) for efficient fine-tuning. This involves setting various hyperparameters and configurations for training the model.
Training: We split the data into training and validation sets, set up the training parameters, and fine-tune the model using the SFTTrainer from the trl library.
Saving the Model: After fine-tuning, the model is saved for later use.


2. langchain_LORA_llama2.ipynb
In this notebook, we test the fine-tuned Llama-2 model using the LangChain framework. The steps include:

Loading the Model: We load the fine-tuned Llama-2 model and tokenizer from the previously saved checkpoint.
Utility Functions: We define functions to fetch and format current stock data, news articles, and company information.
Prompt Design: We design a structured prompt that includes stock data, news articles, and a request for analysis and predictions.
LangChain Integration: We create a custom wrapper for the Llama-2 model and define a LangChain chain to handle the prompts and generate responses.
Testing and Analysis: We use the integrated setup to dynamically generate prompts and analyze the model's performance on current data. The output is stored in an SQLite database for record-keeping and further analysis.
This setup enables us to leverage the fine-tuned Llama-2 model for detailed financial analysis, combining historical data, news articles, and LangChain's prompt management capabilities.

3. 3_frontend_development.ipynb
In this notebook, we develop a frontend interface to interact with the fine-tuned Llama-2 model for financial analysis. The steps include:

Environment Setup: We mount Google Drive and install necessary packages such as transformers, tokenizers, langchain, accelerate, duckduckgo_search, and peft.
Model Loading: We load the pre-trained Llama-2 model and fine-tuned FinGPT-Forecaster model.
Utility Functions: We define functions to get the current date, calculate dates for previous weeks, map stock returns to labels, fetch and format stock data, retrieve news articles, and obtain company information.
Testing Function: We create a function test_demo to generate predictions and analysis based on historical stock data, news articles, and company information using a structured prompt for the model.
Frontend Development: We develop a simple HTML frontend that allows users to input a stock ticker and receive financial advice. This involves:
Creating an HTML template with input fields and a button to get advice.
Implementing JavaScript functions to handle user input and display the model's output.
Setting up a Flask server to process user requests and return the model's predictions.
This notebook integrates the Llama-2 model with a user-friendly web interface, allowing real-time financial analysis and predictions based on user input.