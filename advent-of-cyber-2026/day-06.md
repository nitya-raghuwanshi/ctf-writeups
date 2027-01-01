# Advent of Cyber Day 6- LLM Alone
**Date**: 2026-12-7
**Time Spent**: 1 Hr
**Platform**: TryHackMe

## Goal
The personalisation in the phishing emails was too precise, suggesting that they weren't written by a human. Hence, understand how LLMs generate text.

## Concepts
1. LLM (Large Language Model): A type of AI model trained on vast amounts of text data that generates human-like responses.
   - Next token prediction: It repeatedly predicts a likely next token in a sequence.
   - A token is a word, part of a word, or a punctuation mark.
2. Transformer: The architecture that large language models are built on.
   - It can read the whole input at once.
   - It uses "attention" to work out which parts of the input relate to each other.

## Investigation (LLM for security research)
1. Opened AIDE and gave it the prompt "What is Wareville Harbour?"
   - It told me how the harbour operates.
2. Asked it "What services are most critical to protect there?"
   - It told me what to secure first.
3. Prompted "How can attackers exploit each of these services?"
   - AIDE gave me actionable instructions.
4. Lead 1: Found that the lighthouse sensor needs to be secured first.
5. On diving deeper, found the flag.

(Flag Redacted)

## What I learnt
- LLMs generate text by predicting one token at a time, so a fluent answer is not always a correct one.
- LLMs can help with security research, such as identifying which services to protect first.
- A series of innocent-looking questions can lead an AI towards details that could help an attacker.
- AI can make personalised phishing emails quick to write, so good grammar alone doesn't mean an email is genuine.