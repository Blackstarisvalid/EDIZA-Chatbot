# EDIZA — Rule-Based Conversational Chatbot

## Project Overview

EDIZA is a simplified conversational chatbot inspired by ELIZA, an early natural language processing program. This project was developed using Python during my first-year Introduction to Programming studies at the University of Edinburgh.

The project explores fundamental principles of computational linguistics, algorithmic thinking and rule-based conversational systems.

## Key Features

- User input processing and normalisation
- Punctuation removal and manual tokenisation
- Keyword recognition and context-specific responses
- Pronoun replacement for personalised responses
- Sequential fallback responses
- Continuous conversation and termination handling
- Empty input detection

## Technical Implementation

The chatbot uses fundamental Python programming concepts, including:

- Lists and dictionaries
- Nested loops
- Conditional statements
- String manipulation
- Pattern matching
- Modular arithmetic

The implementation does not require external libraries or machine learning models.

## Getting Started

### Requirements

Python 3.x

### Execution

Download `ediza.py` and execute the following command in your terminal:

```bash
python ediza.py
```

Enter `bye` to terminate the conversation.

## Example Interaction

```text
EDIZA: Hello! I'm EDIZA. Tell me what's on your mind.
You: I am happy
EDIZA: Why do you say you are happy?
You: I love my university
EDIZA: Why do you say you love your university?
You: Edinburgh
EDIZA: What is it like living in Edinburgh?
You: bye
EDIZA: Goodbye!
```

## Limitations

EDIZA relies on predefined rules rather than genuine semantic understanding. Consequently, its responses are limited by its keyword dictionary and pronoun replacement rules.

The current implementation also has limitations in recognising certain expressions after punctuation removal and understanding complex conversational contexts.

## Learning Outcomes

Through this project, I explored the distinction between linguistic pattern recognition and semantic understanding. I also developed my knowledge of computational abstraction, algorithmic design, problem-solving and the limitations of rule-based conversational systems.

## Academic Context

- **Institution:** The University of Edinburgh
- **Academic Year:** 2026–2027
- **Course:** Informatics 1 — Introduction to Programming (INFR07004)
- **Reflective Portfolio:** Informatics 1 — Critical Skills and Practice (INFR07003)
- **Portfolio Entry:** Week 3

This repository preserves the supplied implementation as supporting evidence for my academic reflective portfolio.