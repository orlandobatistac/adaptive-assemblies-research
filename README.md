# Adaptive Assemblies

**Could an AI learn from one correction, remember it tomorrow and still run on a personal computer?**

Imagine teaching a system a new rule. Tomorrow, you give it a different example without repeating the rule. Can it apply what it learned and still solve yesterday’s tasks?

Adaptive Assemblies (AA) is a CPU-first research project exploring that question. We are testing whether small units with local memory can choose useful partners and update only the parts that need to change. Along the way, we built an **autonomous research lab** to test those ideas.

> **Research stage** · We have tested individual mechanisms on small synthetic tasks. An integrated learning system remains a research goal.

## How a GPT-style model learns

Training a large language model from scratch takes substantial computing power. During pretraining, the model repeatedly predicts the next piece of text. Its errors guide changes to the numerical weights that store learned patterns.

```mermaid
flowchart TD
    A["Training text"] --> B["Predict the next piece of text"]
    B --> C["Compare with the actual text"]
    C --> D["Adjust the model’s weights"]
    D -->|More examples| B
    D -->|After training| E["Trained model"]
    F["Your question and chat history"] --> G["Break text into pieces and represent them as numbers"]
    G --> H["Transformer layers use attention to connect relevant pieces"]
    E --> H
    H --> I["Choose the next piece of the answer"]
    I -->|Add it to the context| H
    I -->|When finished| J["Answer"]
```

A correction in a chat can change the next answer because it is in context. Ordinary text generation typically leaves the model’s weights unchanged. A product can also save information for later use.

## How we want AA to learn

We want to find out whether the units involved in a decision can use feedback to improve future decisions without retraining the entire network.

```mermaid
flowchart TD
    A["Question or new experience"] --> B["Activate relevant units"]
    B --> C["① Recall local information"]
    B --> D["② Choose partners"]
    B --> E["③ Share what each unit knows"]
    C --> F["Combine contributions"]
    D --> F
    E --> F
    F --> G["Answer"]
    G -.-> H["Feedback or correction"]
    H -.-> I["Update the units involved"]
    I -.-> B
```

**This diagram shows one possible design.** Our goal is efficient learning from experience. If a different design works better, we will follow the evidence.

The numbered steps have **isolated synthetic tests**. The dotted loop is the learning goal. The branches show functions that could overlap. We have yet to demonstrate the complete loop or a speed advantage over GPT.

### What we found

1. **Memory.** A broken lookup and a missing record can look identical. Checking the stored records directly distinguished all **64 pairs** in our test.
2. **Partner choice.** One bit of history improved accuracy by **8.33 percentage points** on a two-round logic task when relationships stayed stable. The gain disappeared when partners’ roles were randomly reassigned.
3. **Cooperation.** On an ordered table of eight records, sharing a signal with the next record cut worst-case extra reads from **28 to 7** while preserving the best achievable balance between two tasks. This measures reads, not energy or overall speed.

## The lab we built along the way

We wanted a way to keep testing ideas between research sessions. That became a second engineering project.

People set the research questions and resource limits. Each hour, AI agents can review prior results, design a small test, run isolated Python code on a CPU server and record the evidence in GitHub. The director can advance an idea, revise it once or retire it.

**One idea we dropped:** a lookup design used 47% fewer bytes for its containers, but met the CPU target in only four of eight comparisons. It needed seven. The lab kept the simpler dictionary for that workload.

## What would count as progress?

Teach AA a new rule, test it on unseen examples and check what it forgot. Compare it with a conventional network at similar accuracy, counting update time, response latency, memory and communication.

## Research lead

[Orlando Rafael Batista Curiel](https://github.com/orlandobatistac) · Independent research in Charlotte, North Carolina

This overview contains selected preliminary findings as of December 17, 2026. AI agents assisted with experiment design, execution and analysis.

### Background reading

[GPT background](https://arxiv.org/abs/2005.14165) · [How OpenAI models are trained](https://help.openai.com/en/articles/7842364-how-chatgpt-and-our-foundation-models-are-developed)
