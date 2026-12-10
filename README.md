# RNN / Sequence Modeling Practice

Notebook work toward understanding recurrent networks, starting from text representation.

`RNN_from_Scratch.ipynb` currently covers:

- tokenization, integer encoding and padding of review text with Keras preprocessing utilities
- a Keras `Embedding` model trained on sentiment labels, then inspection of the learned word vectors with cosine similarity
- a hand-written NumPy single-layer network (sigmoid activation, forward pass, backpropagation, MSE cost)
- notes toward a TensorFlow encoder-decoder (sequence-to-sequence) model

Status: work in progress. A from-scratch recurrent cell is not implemented here yet (see `LSTM_USING_NUMPY` for an LSTM
cell in NumPy). The notebook is large because it keeps its saved outputs.

Dependencies: `numpy`, `tensorflow`, `jupyter`.
