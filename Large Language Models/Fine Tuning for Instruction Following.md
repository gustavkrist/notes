---
id: "Fine Tuning for Instruction Following"
aliases: []
tags: []
---
## Preparing Dataset

Want training data consisting of sets of instructions + output (and optionally input).

Example:
```json
[
    {
        "instruction": "Identify the verb in the following sentence: The cat sleeps on the couch.",
        "input": "",
        "output": "The verb in the sentence is \"sleeps.\""
    },
    {
        "instruction": "What is the plural form of \"goose\"?",
        "input": "",
        "output": "The plural form of \"goose\" is \"geese.\""
    },
    {
        "instruction": "List three primary colors.",
        "input": "",
        "output": "The three primary colors are red, blue, and yellow."
    }
]
```

## Development Flow

1. Pretraining
2. Instruction Finetuning
3. Alignment (using RLHF or DPO)

### RLHF (Reinforcement Learning from Human Feedback)

![[Pasted image 20261104010626.png]]

### DPO (Direct Preference Optimization)

![[Pasted image 20261104010700.png]]


