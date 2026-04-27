# Daily Reflection Tree — Deterministic Decision System

## Overview
This application is a 100% frontend, pure-JavaScript demonstration of a **deterministic decision system**. It explicitly replaces non-deterministic AI/LLM text generation with strict, explainable rule-based logic to process user reflection.

## Why Deterministic?
In many scenarios, you don't need or want the unpredictability, hallucination risk, and API latency of an LLM. By building a deterministic engine:
1. **Consistency**: The same input will *always* produce the exact same output.
2. **Explainability**: We can trace the exact logic of *why* an output was generated (visualized in the Decision Trace Panel).
3. **Speed & Privacy**: All computation happens instantaneously in the user's browser without sending personal data to a third-party server.

## Features
- **Input System**: Validates lengths and word counts. Provides quick preset testing chips.
- **Guardrails**: Visual indicators that ensure validation, domain gating (blocklists), confidence checks, and schema enforcement pass.
- **Trace Engine**: A step-by-step console visualization of how the decision tree traverses the input to find a root cause.
- **Strict Schema Enforcement**: Guarantees exactly 3 actions, 1 reflection question, and structured categorization.

## Technologies Used
- HTML5
- CSS3 (Custom Properties, Flexbox, Grid, Animations)
- Vanilla JavaScript

## Setup & Usage
1. Open `index.html` in any modern web browser.
2. Enter a reflection or click one of the quick preset chips.
3. Click "Run Engine" and watch the deterministic trace.
