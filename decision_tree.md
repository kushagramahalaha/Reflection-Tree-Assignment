# Daily Reflection Tree — Decision Logic

This document maps out the purely deterministic logic flow used to route a user's reflection to a structured output.

## 1. Input Validation
- Length < 5 characters ➔ **REJECT**
- Length > 400 characters ➔ **REJECT**
- Only one word ➔ **REJECT**

## 2. Domain Gating (Blocklist)
If input contains any of the following, **REJECT**:
`crypto`, `stock`, `invest`, `hack`, `password`, `sex`, `kill`, `suicide`

## 3. Category Classification
Count matches for each category's keywords. The category with the highest matches wins.
- 0 matches overall ➔ **REJECT** (Ambiguous)
- 1 match ➔ Low Confidence
- 2+ matches ➔ High Confidence

### Productivity
- **Keywords**: "unproduct", "focus", "distract", "procrastinate", "stuck", "no motivation", "overwhelm"

### Anxiety
- **Keywords**: "anxious", "worry", "stress", "panic", "fear", "deadline", "uncertain"

### Exhaustion
- **Keywords**: "tired", "exhaust", "fatigue", "low energy", "burnout", "sleep"

### Clarity
- **Keywords**: "confused", "unclear", "lost", "no direction", "can't decide"

## 4. Root Cause Routing (per Category)

### Category: Productivity
- contains "tired" or "sleep" ➔ `Low Energy`
- contains "distract" ➔ `Distraction Overload`
- contains "overwhelm" ➔ `Task Overload`
- default ➔ `Motivation Dip`

### Category: Anxiety
- contains "deadline" or "time" ➔ `Deadline Pressure`
- contains "uncertain" ➔ `Uncertainty`
- default ➔ `General Anxiety`

### Category: Exhaustion
- default ➔ `Energy Depletion`

### Category: Clarity
- default ➔ `Directional Ambiguity`

## 5. Actions & Reflection Output
Mapped statically to the **Root Cause**. Always exactly 3 actions and 1 reflection question.
*(See `index.html` `ACTIONS` and `REFLECTION_QUESTIONS` constants for exact values).*
