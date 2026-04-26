# 🔵 XAI Logical Visualization

> **Explainable AI through classical logic** — replacing black-box probability scores with animated Euler circle diagrams derived from Aristotelian syllogistic reasoning.

---

## Overview

Modern AI systems suffer from a fundamental transparency problem: they return a confidence score with no explanation of *how* they got there. This project proposes a different front-end for AI inference — one rooted in classical logic.

Instead of outputting `confidence: 0.87`, the system generates a **visual logical trace** using:

- **Syllogistic figures** (Barbara, Celarent) to represent the reasoning structure
- **Euler circle diagrams** to render set relationships spatially
- **Step-by-step inference animation** showing the chain from premises to conclusion

```
Major Premise  →  Minor Premise  →  Inference  →  Conclusion
      ↓                 ↓                               ↓
   [Set P]  +       [S ⊆ M]           →        [S ⊆ P]  or  [S ∩ P = ∅]
```

---

## Demo

| Mode | Mood | Structure | Diagram |
|------|------|-----------|---------|
| **Barbara** | AAA-1 | All M are P · All S are M → All S are P | Nested circles (S ⊆ M ⊆ P) |
| **Celarent** | EAE-1 | No M are P · All S are M → No S are P | Separated circles (M ∩ P = ∅) |

**Example — Barbara:**
```
All mammals are warm-blooded.
All dogs are mammals.
∴ All dogs are warm-blooded.
```

**Example — Celarent:**
```
No reptiles are warm-blooded.
All snakes are reptiles.
∴ No snakes are warm-blooded.
```

---

## Features

- 🎞️ **Animated inference** — Euler circles build step-by-step (P → M → S → Conclusion)
- 🔍 **XAI Trace panel** — a structured "reasoning receipt" showing each logical step
- 🔀 **Switchable syllogism modes** — Barbara (universal affirmative) and Celarent (universal negative)
- 🎨 **Distinct visual encoding** — containment vs. disjointness rendered spatially, not numerically
- ⚡ **Zero dependencies for logic** — pure React + SVG, no external AI runtime required

---

## Getting Started

### Prerequisites

- Node.js 18+
- React 18+

### Installation

```bash
git clone https://github.com/your-username/xai-logical-viz.git
cd xai-logical-viz
npm install
npm run dev
```

### Usage

```jsx
import XAILogicViz from './xai-logical-viz';

export default function App() {
  return <XAILogicViz />;
}
```

---

## Project Structure

```
xai-logical-viz/
├── xai-logical-viz.jsx     # Main component
│   ├── EulerDiagram        # SVG Euler circle renderer
│   ├── PremiseCard         # Animated premise display
│   └── XAILogicViz         # Root app shell
├── README.md
└── package.json
```

---

## How It Works

### 1. Syllogistic Encoding

Each syllogism mode is defined by its logical mood and figure:

```js
const SYLLOGISM_MODES = {
  barbara: { mood: "AAA-1", type: "universal_affirmative" },
  celarent: { mood: "EAE-1", type: "universal_negative" },
};
```

### 2. Euler Circle Rendering

Set relationships are encoded geometrically via SVG:

- **Barbara** → `S ⊆ M ⊆ P`: three concentric/nested circles
- **Celarent** → `S ⊆ M`, `M ∩ P = ∅`: M and P rendered as non-overlapping sets

### 3. Inference Animation

The `animStep` state drives a 4-phase reveal:

```
Step 1 → Render P (major term)
Step 2 → Render M (middle term)
Step 3 → Render S (minor term)
Step 4 → Show conclusion + XAI trace
```

### 4. XAI Trace

On conclusion, the panel outputs a structured logical trace:

```
STEP 01 — Set P defined
STEP 02 — Set M ⊆ P (containment verified)
STEP 03 — Set S ⊆ M → S ⊆ P (transitivity applied)
```

---

## Roadmap

- [ ] All 256 syllogistic moods (valid and invalid)
- [ ] Custom premise input with live diagram update
- [ ] Export reasoning trace as JSON/PDF
- [ ] Integration hook for real AI model outputs → syllogism mapping
- [ ] Venn diagram mode (for particular propositions: Some S are P)
- [ ] Dark/light theme toggle

---

## Background & Motivation

This project is part of a broader research direction: **Section 5 — Explainable AI via Logical Visualization**.

> *"A major challenge in modern AI is the 'black box' nature of deep learning. The logical diagrams provided in the sources — specifically the Syllogistic figures and Euler circles — can be used as a front-end for Explainable AI. Instead of providing a probability score, an AI could generate a visual representation (like the Venn-style diagrams for Barbara or Celarent) to show the user exactly how it moved from premises to conclusion."*

The key insight is that **classical logic already has a visual language** — one developed over centuries precisely to make reasoning legible. XAI doesn't need to invent new notation. It needs to connect modern inference back to that tradition.

---

## License

MIT

---

## Contributing

PRs welcome. If you're extending to new syllogistic figures, see the `SYLLOGISM_MODES` object — each entry needs a `mood`, `color` triple, `example`, and `type` field.
