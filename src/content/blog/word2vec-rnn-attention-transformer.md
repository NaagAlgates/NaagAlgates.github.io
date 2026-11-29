---
title: "From word2vec to Transformer: How Attention Changed Everything"
description: "In this blog we will see how word2vec, RNN with attention and the Transformer are different, and why attention matters, with a simple example."
pubDate: 2026-11-29
tags: ["ai", "blogging", "blog", "non-tech", "attention", "transformer", "word2vec", "rnn"]
---

# Introduction

If you have been following my [Claude Code commands](/blog/claude-code-commands-diff-and-rewind/) series, you might be wondering why this blog all of a sudden. 😅

Here is the reason. I use Claude every day, and every day it understands what I mean, even when I type half a sentence. So I started asking myself, how does it actually know what I'm talking about?

While reading about it, one word kept coming up again and again: **attention**. Older models didn't have it, then it was added as an extra, and now the models we use are built around it.

So in today's post we will take a short break from the commands and see how we got here, in three steps.

Don't worry, the commands series will continue in the next blog.

### The example

Let's use two sentences for the whole blog:

- "The cat ate the fish because **it** was hungry."
- "The girl loved the gift because **it** was beautiful."

For us it's easy. In the first sentence "it" is the cat. In the second one "it" is the gift. Same "it", different meaning. Let's see if the models can work that out.

### 1. word2vec (2013): Just a dictionary

word2vec has no attention.

It learns from nearby words while it is being trained, but once it is trained it becomes a lookup table. Every word gets a fixed list of numbers, and that's it.

So the word "it" gets the exact same numbers in both sentences. Cat sentence, gift sentence, it doesn't matter. word2vec cannot tell whether "it" means the cat or the gift, because it never looks at the sentence the word is in.

Just like a dictionary. The meaning printed next to a word doesn't change based on the sentence we read it in.

**Credits:** Tomas Mikolov, Kai Chen, Greg Corrado and Jeffrey Dean at Google. Paper: [Efficient Estimation of Word Representations in Vector Space](https://arxiv.org/abs/1301.3781).

### 2. RNN + Attention (2014): A loop with a plugin

Recurrent Neural Networks (RNNs) were the first models to read full sentences. But they read one word at a time, in order:

```text
The → cat → ate → the → fish → because → it → ...
```

The problem? In long sentences they forget the early words. By the time they reach "it", the "cat" is fading away.

So researchers added **attention** as an extra, a plugin on top of the RNN. It lets the model jump back and look at the earlier words when it needs them.

It worked, but the RNN was still reading one word after another. So it was slow.

**Credits:** The attention part came from Dzmitry Bahdanau, Kyunghyun Cho and Yoshua Bengio. Paper: [Neural Machine Translation by Jointly Learning to Align and Translate](https://arxiv.org/abs/1409.0473). RNNs themselves are much older than this.

### 3. The Transformer (2017): Built around attention

The creators of the Transformer asked a simple question. If attention is doing the useful work, why do we still need the slow word-by-word loop?

So they threw the RNN away completely.

Instead of using attention as a plugin, the Transformer is built around **self-attention** from the ground up. It looks at every word in the sentence at the same time. So when it reaches "it", it can look at "cat", "fish" and "hungry" all at once and work out that "it" is the cat.

Because it reads all the words together instead of one by one, it is also much faster to train. That's why the models we use today, including Claude, are built on Transformers.

**Credits:** Ashish Vaswani, Noam Shazeer, Niki Parmar, Jakob Uszkoreit, Llion Jones, Aidan N. Gomez, Łukasz Kaiser and Illia Polosukhin, mostly working at Google at the time. Paper: [Attention Is All You Need](https://arxiv.org/abs/1706.03762).

### So, what's the difference?

| Technology | Uses attention? | Reads sentences? | Understands context? |
| ---------- | --------------- | ---------------- | -------------------- |
| word2vec | ❌ No | ❌ No (single words only) | ❌ No (fixed numbers) |
| RNN + Attention | ⚠️ Yes (added as a plugin) | ✅ Yes (one word at a time) | ⚠️ Partly (and slow) |
| Transformer | ✅ Yes (built around it) | ✅ Yes (all words together) | ✅ Yes (full context) |

# Conclusion:

Today we explored how word2vec, RNN with attention and the Transformer are different. To summarise, word2vec gives every word fixed numbers, RNNs read sentences word by word and needed attention as an extra, and the Transformer is built around attention and reads every word at once.

So next time Claude knows that "it" means the cat, now we know why. 😊

