---
title: "What is LLM Tokenization?"
description: "In this blog we will see what tokens are, how a tokenizer works and the different ways text gets split into tokens."
pubDate: 2026-12-03
tags: ["ai", "blogging", "blog", "non-tech", "tokenization", "tokens", "llm"]
---

# Introduction:

In my [last blog](/blog/word2vec-rnn-attention-transformer/), I kept saying the model looks at the words. To be honest, that's not fully correct. 😅 The model doesn't see words at all. It sees tokens.

We all hear this word every day. Context is in tokens, usage is in tokens, pricing is in tokens. But what is a token? Let's see that today.

### Token:

The dictionary says a token is a thing that represents something else. Like the tokens we get in an arcade or a bus. The coin is not the game or the ride, but it represents it.

In LLMs, it is the same idea. A token is a small piece of text, and the model uses it to represent our text. It can be a full word, part of a word, a single letter or even a space.

The model can't do maths on text, so each token is turned into a list of numbers called an embedding. That's what the model actually works with.

And it works both ways. Our prompt goes in as tokens, and the reply comes out as tokens, one at a time. When you see Claude typing the answer bit by bit, that's exactly what's happening.

### Tokenizer:

So who breaks the text into tokens? The tokenizer.

Think of it as a person sitting in front of the model. Before our prompt reaches the model, the tokenizer chops it into pieces and gives each piece a number. This number is called a Token ID.

Let's take the same sentence from my last blog.

```text
The cat ate the fish because it was hungry.
```

The tokenizer might split it like this:

```text
The | cat | ate | the | fish | because | it | was | hungry | .
```

Don't believe me? Try it yourself. OpenAI has a free [tokenizer](https://platform.openai.com/tokenizer) where you can paste any text and see how it gets split. I pasted our sentence and this is what I got.

![OpenAI tokenizer showing "The cat ate the fish because it was hungry." split into 10 coloured tokens from 43 characters.](/images/what-is-llm-tokenization-1.png)

10 tokens for 43 characters. Each colour is one token. Notice the space is stuck to the front of the word, like " cat" and " ate", and the full stop at the end is a token on its own.

You can also click Token IDs at the bottom to see the numbers instead of the text. That's because after splitting, each piece becomes a number. Every tokenizer has its own numbers, so the same word can have a different number in GPT and in Claude.

Where do these numbers come from? The tokenizer has a vocabulary, basically a big table of every token it knows. The Token ID is just the row number in that table.

This is called **encoding**. Text to numbers.

When the model replies, it gives back numbers, and the tokenizer converts them back into text we can read. This is called **decoding**. If you have done some Python with these models, you might have seen `tokenizer.decode()`. That's the one.

#### Some hidden tokens:

There are also some special tokens which we never type. For example, `<s>` to say "a new sentence starts here" or `<|assistant|>` to say "now the assistant is talking". The model sees these all the time, we don't.

Also, not every token is a full word. "tokenizing" can become `token` and `izing`. The tokenizer adds a small hidden mark to say `izing` is stuck to the previous piece and there is no space in between. BERT, for example, shows it as `##izing`.

### Why does every model split differently?

There are three things that decide it.

First is the algorithm. GPT models use something called Byte Pair Encoding (BPE) and BERT uses WordPiece. This is decided when the model is designed. We will see these algorithms in detail in a separate blog later.

Second is the settings, mainly how big the vocabulary is. Usually it is somewhere between 30,000 and 100,000 tokens.

Third is the data used to train the tokenizer. If it is trained mostly on English, it will have lots of English tokens. If it is trained on code, it will have tokens like `def` or `return`.

### Four ways to split:

Now, the interesting part. We can split text in four ways.

#### Word:

Just split by words. Older models like word2vec did this.

Sounds simple, but there are two problems. If a new word comes in that the model has never seen, it has no clue what to do. This is called the Out-of-Vocabulary (OOV) problem. And the vocabulary becomes huge, because "apology", "apologize" and "apologetic" are all stored separately even though they are almost the same.

#### Subword:

This is what the modern LLMs use, including Claude.

Here, the vocabulary has full words and also common pieces of words. So instead of storing all three "apology" words, it keeps `apolog` and adds the endings `y`, `ize` and `etic`.

If a new word comes in, it just gets broken into smaller pieces it already knows. No OOV problem, and the vocabulary stays small. Best of both.

#### Character:

Split into single letters. "play" becomes `p` `l` `a` `y`.

No OOV problem here as well, since every word is made of letters. But now the model has to learn spelling too. And it takes a lot more space. A subword token is about 3 letters on average, so this uses roughly 3 times more of the context window for the same text. Remember the [context blog](/blog/claude-code-commands-context-and-usage/)? That's a lot of context gone.

#### Byte:

Go even lower and split into bytes, the raw numbers computers use to store characters. Some models like ByT5 and CANINE work this way and don't need a tokenizer at all. I will describe these models in another blog.

Some tokenizers like the ones in GPT-2 and RoBERTa also keep all the bytes in their vocabulary. So even if they see a weird character or an emoji they don't know, they can still write it as bytes.

So, what's the difference?

| Type | "apologetic" becomes | Handles unseen words? | Vocabulary | Context used |
| ---- | -------------------- | ---------- | ---------- | ------------ |
| Word | `apologetic` | ❌ No | Huge | Low |
| Subword | `apolog` `etic` | ✅ Yes | Medium | Low |
| Character | `a` `p` `o` `l` ... | ✅ Yes | Tiny | High (about 3x) |
| Byte | raw bytes | ✅ Yes | Tiny (256) | High |

# Conclusion:

Models don't read words, they read tokens. The tokenizer turns our text into numbers going in and numbers back into text coming out. Out of the four ways to split, subwords won because they handle new words without filling up the context.

So next time you see your usage going up, you know what is being counted. 😊
