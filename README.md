# What's for dinner? · Homework 9

[Open the executed notebook in Colab](https://colab.research.google.com/github/NoaGigi/homework-9-dinner-memory/blob/main/dinner.ipynb) · [Memory design](memory-design.md) · [Development prompts](prompt.md)

The notebook includes the graph and all eight test outputs. I restarted the Colab runtime after T5 and ran setup A–E again without clearing the Store. T6–T8 used new conversations.

## Reflection

T6 was the first test to fail because the agent removed the allergy but also saved a preference for nuts that nobody had stated. I traced this to the write decision and clarified that lifting a restriction alone gives no evidence of a preference. On the next run, T4 saved a guest’s vegan diet as a household rule, which left no matching recipes in T5 or T6. I clarified the guest rule and added a check that moves recognized visitor restrictions into the current request before the tools save anything. In class, the agent stored facts and a summary of the last conversation, while my agent stores facts and dated dinners so it can exclude meals eaten in the last seven days without counting suggestions. I write both kinds of memory before filtering because a newly reported meal or a changed allergy can affect the answer immediately.

## Supabase Store after T8

![Three dinners and one household fact](store-after-T8.png)
