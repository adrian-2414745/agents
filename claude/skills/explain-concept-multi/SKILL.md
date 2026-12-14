---
name: explain-concept-multi
description: Explain a concept from multiple perspectives.
argument-hint: "the concept to explain"
disable-model-invocation: true
---

user wants to understand "$ARGUMENTS".
Create a html document to explain it simply, also explain it in terms of mental models or system thinking, explain it as an analogy, explain it in contrast to something else to make the difference clearer.

Think of the best representation and diagram type that would help visualize and explain the concept, and add the diagram to the html document

Also add an interactive model explainer section to the html document:
- Draw a clean diagram of the concept's model as an inline `<svg>` element (clear labels, minimal styling, no clutter).
- If the concept involves change over time, flow, or state transitions, animate it. Drive the animation with JavaScript in the html `<script>` (not SMIL or `<script>` inside the svg), updating svg element attributes/classes.
- Make it interactive: add buttons and/or form inputs (e.g. sliders, number fields, selects) that trigger events or change parameters, and show the effect immediately in the svg so the user can experiment and see cause and effect. Include a reset control.
- Add a short caption next to the controls explaining what each one does and what to watch for in the diagram.
- Keep it self-contained: no external libraries or network requests, everything in the single html file.