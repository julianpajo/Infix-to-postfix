# Infix-to-postfix

The goal is to develop a neural network capable of translating mathematical expressions from traditional **infix notation**—where operators are placed between operands (e.g., `((b / b) + c) / c`)—into **postfix notation** (also known as **Reverse Polish Notation**), where operators follow their operands (e.g., `b b / c + c /`).

The proposed implementation is based on an **encoder-decoder architecture employing multi-head self-attention mechanisms**. The model design follows the principles introduced in the *Attention Is All You Need* paper by Vaswani et al.
