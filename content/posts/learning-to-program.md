---
title: "Learning to program is less useful to build things, but it's still a very powerful way to understand how they work"
aliases:
  - /posts/programming-as-a-way-of-understanding/
date: 2026-12-12T12:21:29-05:00
draft: false
---

_This article has been posted to my [Substack](https://cjauvin.substack.com/p/learning-to-program-is-less-useful) also._

The advent of modern AI brought the pervasive idea that programming,
as a skill, is not really useful anymore. Before LLMs, you would need
to spend many months, or years, mastering the intricacies of
Javascript and React, to build a reasonable app, but now, it's clear
that ChatGPT can do it, better than us.

It's true that programming is useful to build tools and applications,
but there is another use for it, that has been rather overlooked
historically: it can be a way to build a complete, mechanical and
procedural understanding of something.

In a way that is very similar to the role of mathematics,
understanding something as a program (which is actually a special
kind of mathematics) can yield a deeper, more satisfying
understanding, that can feel more logically complete.

So in this sense, as a professor of Computer Science, I would like to
propose a clarification of the role of learning to program: we should
be clear with students that they are probably not going to build
programs by writing them anymore, as we used to do, only 3 years ago.
But programming, as a cognitive tool, has not gone anywhere. Suppose for
instance that you'd like to better understand the notion of a
"language model", that is at the heart of the LLM technology. You
could read about it in a textbook, but you could also study a toy
version of it, using a Python program:

```python
import random
from collections import defaultdict

words = open("corpus.txt").read().split()
next_words = defaultdict(list)
for a, b in zip(words, words[1:]):
    next_words[a].append(b)

word = "the"
for _ in range(30):
    print(word, end=" ")
    word = random.choice(next_words[word] or words)
```

But for this, of course, you need to know how to read and understand
the program!

So I think that it should be clear that studying programming has not
become a waste of time because it's an "obsolete craft": it is still a
very valid and powerful tool for exploration and understanding of
complex ideas.

_Update: I have started gathering, on a [Notebooks](/notebooks/) page, some of the notebooks I write to study subjects in exactly this way._
