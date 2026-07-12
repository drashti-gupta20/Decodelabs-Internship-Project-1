# Decodelabs-Internship-Project-1
# Rule-Based AI Chatbot

## Objective

- This project is a simple rule-based chatbot built in Python. It uses a dictionary to match predefined user inputs with responses and includes a colorful terminal interface with typing animations.

---

## Language Used

- **Python 3**
- **Libraries:** `time` (for animations) and `sys` (for character-by-character printing)

**Why Python?**
Python has built-in dictionary support with O(1) lookup, which is the core data structure powering the chatbot's response engine.

---

## Features

- Continuous input loop (`while True`)
- Input sanitization (`.lower().strip()`)
- Punctuation handling — `"hello!"` and `"hello"` both work
- Dictionary-based knowledge base with 23 intents
- Fallback response for unknown inputs
- Clean exit command (`exit` / `quit`)
- Colorful CLI with typing and thinking animations

---

## Architecture: IPO Model

| Phase | Action |
|---|---|
| **INPUT** | Raw user text — sanitized via `.lower().strip()` |
| **PROCESS** | O(1) dictionary lookup — intent matching |
| **OUTPUT** | Response generation with fallback handling |

---

## Project Structure

```
ChatBot/
├── nova.py                                # Standalone Python file
└── README.md                             # Project documentation
```

## Supported Commands

| What you type | What NoVa says |
|---|---|
| `hello` / `hi` / `hey` | Greeting |
| `who are you` | Bot identity |
| `who made you` | Author info |
| `how are you` | Status check |
| `what is ai` | AI explanation |
| `what is python` | Python explanation |
| `what is machine learning` | ML explanation |
| `what is a chatbot` | Chatbot explanation |
| `what is a dictionary` | Dictionary/hashmap explanation |
| `what is ipo model` | IPO architecture |
| `what is o1 complexity` | Big-O explanation |
| `tell me a joke` | A programming joke |
| `tell me a fact` | An AI history fact |
| `what is the meaning of life` | Easter egg |
| `what can you do` | Lists capabilities |
| `help` | Lists commands |
| `thanks` / `thank you` | Acknowledgement |
| `bye` / `goodbye` | Farewell |
| `exit` / `quit` | Ends the session |

---

## Key Concepts

- **Control Flow** — `while True` loop as the chatbot heartbeat
- **Sanitization** — `lower()` + `strip()` + punctuation removal for input normalization
- **IPO Model** — Input → Process → Output architecture
- **Fallback Handling** — `.get(key, default)` for unknown inputs
- **Exit Strategy** — Clean `break` on kill command

https://colab.research.google.com/drive/10Ixf_LYO2eJBBPsxrMxbVrpdLAzDH4JJ?usp=sharing
