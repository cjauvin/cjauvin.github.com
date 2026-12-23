---
title: "Notebooks"
hidemeta: true
showToc: false
comments: false
notebooks:
  - name: "Integrated Information Theory, from scratch"
    url: "https://github.com/cjauvin/study-notebooks/blob/main/integrated-information/iit_basics.ipynb"
    image: "/images/notebooks/integrated-information.jpg"
    action: "Read"
    tech: "networkx"
    blurb: "Giulio Tononi's theory says that how conscious a system is can be calculated, as a number called φ. This notebook builds that calculation from nothing, on networks of two to four on/off units: transition tables, cutting the wires between parts to measure what is lost, then a series of experiments, like why noise destroys integration. It ends on what the theory claims, and why nobody has computed the φ of a brain."
  - name: "Visualizing the Riemann zeta function"
    url: "https://github.com/cjauvin/study-notebooks/blob/main/riemann-zeta/zeta.ipynb"
    image: "/images/notebooks/riemann-zeta.jpg"
    action: "Read"
    tech: "mpmath"
    blurb: "The most famous function in number theory, seen from several angles: the real axis with its pole and trivial zeros, domain colouring of the complex plane, the landscape of its absolute value, the critical line and its zeros, and the explicit formula that rebuilds the count of primes from those zeros."
  - name: "Inside the zeta function: the walk behind each value"
    url: "https://github.com/cjauvin/study-notebooks/blob/main/riemann-zeta/zeta_walk.ipynb"
    image: "/images/notebooks/zeta-walk.jpg"
    action: "Read"
    tech: "mpmath"
    blurb: "A sequel to the previous notebook, after the video *Into the Eye*. One single value of zeta is a sum, and adding its terms one at a time draws a walk of shrinking steps. Why is that walk so wild, and why does it trace stars before settling? It all comes down to one number, the turning angle."
  - name: "What is a digital sample?"
    url: "https://github.com/cjauvin/study-notebooks/blob/main/digital-sampling/sampling.ipynb"
    image: "/images/notebooks/digital-sampling.jpg"
    action: "Read"
    tech: "plain Python"
    blurb: "Digital sound is a list of numbers, plus how many of them to play per second. With nothing but Python lists and for loops: typing a sound by hand, sample rate, aliasing, bit depth, what is inside a WAV file, and finally the musician's sample, with a small sampler and a drum machine."
  - name: "Galois and the symmetry of equations"
    url: "https://github.com/cjauvin/study-notebooks/blob/main/galois/galois.ipynb"
    image: "/images/notebooks/galois.jpg"
    action: "Read"
    tech: "sympy"
    blurb: "Why is there a formula for the solutions of equations of degree two, three and four, but none for degree five? From the quadratic formula and Cardano's to the symmetries of a triangle, groups, the symmetries of x³ = 2, and finally why the group of a quintic like x⁵ − x − 1 cannot be broken down."
---

I often write notebooks to study a subject that intrigues me. I start from
almost nothing and build the idea step by step in Python, with figures along
the way, until I can see how the thing actually works.

I think that programming, even now that AI can write most of our code, is
still one of the best ways to really understand something, and a notebook is
an ideal environment for it: explanation, code and results sit side by side,
and every claim can be checked by running it. I wrote more about this in
[Learning to program is less useful to build things, but it's still a very powerful way to understand how they work](/posts/learning-to-program/).

All the notebooks are in my [study-notebooks](https://github.com/cjauvin/study-notebooks)
repository on GitHub, which shows them with their saved results. To run and
change them yourself, clone the repository and launch Jupyter.

{{< projects key="notebooks" >}}
