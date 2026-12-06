# Generative AI – Shakespeare Text Generation Using LSTM

## Project Overview

This project explores the application of Generative Artificial Intelligence (Generative AI) in natural language processing and creative text generation.

A Long Short-Term Memory (LSTM) neural network is developed using TensorFlow and Keras to generate Shakespeare-style text. The model learns sequential language patterns from the Shakespeare dataset and generates new text based on user-provided seed sentences.

The project also explores greedy decoding and temperature sampling to understand how different text generation strategies influence the diversity and predictability of generated content.

## Project Objectives

- Understand the fundamental concepts of Generative AI and text generation.
- Perform text preprocessing and word-level tokenization.
- Develop and train an LSTM-based neural network.
- Analyze model performance using training loss and accuracy.
- Implement autoregressive text generation.
- Compare greedy decoding and temperature sampling.
- Develop an interactive creative writing application.
- Explore GPT architecture and ethical considerations associated with Generative AI.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| TensorFlow | Deep learning framework |
| Keras | Neural network development |
| NumPy | Numerical computations |
| Matplotlib | Performance visualization |
| Google Colab | Development and training environment |
| GitHub | Version control and project documentation |

## Dataset

The project uses the publicly available Shakespeare dataset distributed by TensorFlow.

**Dataset source:** [Shakespeare Text Dataset](https://storage.googleapis.com/download.tensorflow.org/data/shakespeare.txt)

| Dataset Characteristic | Value |
|---|---:|
| Total characters | 1,115,394 |
| Total words before tokenization | 202,651 |
| Unique words before preprocessing | 25,670 |
| Total tokens | 204,089 |
| Vocabulary size including padding | 12,633 |
| Input sequence length | 50 |
| Training samples | 204,039 |

## Project Methodology

1. Download and explore the Shakespeare dataset.
2. Convert text to lowercase and perform word-level tokenization.
3. Generate fixed-length input sequences using a sliding window approach.
4. Develop the LSTM neural network.
5. Compile and train the model.
6. Visualize training loss and accuracy.
7. Implement greedy decoding and temperature sampling.
8. Develop an interactive creative writing application.
9. Save, reload and verify the trained model and tokenizer.

## Model Architecture

The model is implemented using the Keras Sequential API.

| Layer | Configuration |
|---|---|
| Input | 50 tokens |
| Embedding | 50 dimensions |
| LSTM | 150 units, return sequences enabled |
| Dropout | 0.2 |
| LSTM | 150 units |
| Dropout | 0.2 |
| Dense | 150 units, ReLU activation |
| Output | 12,633 units, Softmax activation |

### Training Configuration

| Parameter | Value |
|---|---|
| Optimizer | Adam |
| Loss function | Sparse categorical cross-entropy |
| Evaluation metric | Accuracy |
| Epochs | 10 |
| Batch size | 128 |
| Random seed | 42 |

## Model Performance

The model was trained for 10 epochs using GPU acceleration in Google Colab.

| Metric | Initial | Final |
|---|---:|---:|
| Training loss | 6.7963 | 5.4766 |
| Training accuracy | 3.34% | 8.67% |

Training loss decreased by approximately 19.42%, while training accuracy increased by 5.33 percentage points.

These results indicate that the model learned sequential patterns from the training dataset. However, the relatively low next-word prediction accuracy and repetitive generated outputs demonstrate limitations in language modeling and contextual understanding.

## Text Generation Techniques

### Greedy Decoding

Greedy decoding selects the word with the highest predicted probability at each iteration.

Although this approach is straightforward and deterministic, the generated text frequently contains repetitive phrases.

**Seed text:** 'to be or not to be'

**Generated output excerpt:**

> to be or not to be a king of the king and i have not not not the king of the king...

### Temperature Sampling

Temperature sampling introduces controlled randomness into the next-word selection process.

| Temperature | Expected Behavior |
|---|---|
| 0.5 | More predictable and less diverse |
| 1.0 | Original probability distribution |
| 1.5 | More diverse but potentially less coherent |

Temperature sampling produced more varied vocabulary than greedy decoding, although grammatical inconsistencies remained.

## Practical Application

An interactive creative writing application was developed using the trained LSTM model.

The application allows users to specify:

- A seed sentence.
- The number of additional words to generate.
- A temperature value between 0.1 and 2.0.

**Example input:**

- Seed text: 'king and his son'
- Number of words: 50
- Temperature: 0.8

**Generated output excerpt:**

> king and his son boy of the army gives me no wert i thank my country or do i throw me to the master's disgrace...

The application demonstrates the potential of Generative AI for creative writing assistance, dialogue generation, literary experimentation, and brainstorming.

## Model Persistence

The trained model and tokenizer are saved for future use.

| File | Description |
|---|---|
| 'shakespeare_lstm.keras' | Trained neural network |
| 'tokenizer.json' | Vocabulary and token mappings |

Both files were successfully reloaded and tested, allowing text generation without retraining the model.

## How to Run the Project

1. Open the notebook using Google Colab.
2. Select **Runtime -> Change runtime type**.
3. Enable GPU acceleration.
4. Execute the notebook cells sequentially.
5. Enter a seed sentence, word count and temperature when prompted.
6. Review the generated text and training visualizations.

The model and tokenizer files are generated when the notebook is executed.

## Ethical Considerations

Generative AI introduces several ethical challenges, including:

- Bias in training datasets and generated content.
- Generation of misleading or inaccurate information.
- Copyright and intellectual property concerns.
- Privacy risks associated with sensitive training data.
- Potential misuse of AI-generated content.

Responsible implementation requires appropriate dataset selection, transparency, human oversight, and evaluation of generated outputs.

## Limitations

- The model was trained on a single literary dataset.
- No independent validation or testing dataset was used.
- Greedy decoding produced repetitive text.
- Generated text contained grammatical inconsistencies.
- The model uses a fixed context length of 50 tokens.
- The implemented architecture is LSTM rather than a GPT-based Transformer.

## Future Improvements

- Introduce independent validation and testing datasets.
- Experiment with additional training epochs and hyperparameter tuning.
- Implement top-k and top-p sampling.
- Improve text preprocessing and punctuation preservation.
- Explore Transformer-based architectures such as GPT-2.
- Develop a graphical user interface using Streamlit or Gradio.

## Conclusion

This project demonstrates the implementation of a generative text model using LSTM neural networks. It provides practical experience in natural language processing, text preprocessing, deep learning, autoregressive text generation, and creative AI applications.

Although the model has limitations in grammatical coherence and contextual understanding, the project establishes a foundation for exploring more advanced generative language models.
