---
layout: post
title: "A Field Guide to the Five Worlds of P vs. NP"
date: 2026-12-14
---

Every password you've ever typed is guarded by a math problem that nobody has proven is hard. So why hasn't anyone cracked it, and what happens to the internet if someone does?

In 1995, a computer scientist named Russell Impagliazzo laid out the possible answers. There are five, and he described each one as a world we might be living in. They differ on a question you've probably bumped into if you've taken a CS class: are some problems hard for computers no matter how clever the code is? In one world, nothing is hard, and your bank password is worthless. In another, plenty is hard, and we still can't keep a secret. We'd like to be living in the fifth one. More than thirty years later, nobody has proven that we are.

I ran into all this on <a href="https://www.youtube.com/watch?v=VirX62ECp6E">a podcast</a>, where Tim Roughgarden spent an hour walking through Impagliazzo's paper. Roughgarden is a professor at the Institute for Advanced Study in Princeton, and he runs the research group at the venture firm a16z. Before that he taught at Stanford and Columbia. A lot of people got their first serious pass at algorithms from his Stanford course online or his *Algorithms Illuminated* books.

The paper is called "A Personal View of Average-Case Complexity." I went looking for an illustrated version of it, something with drawings and maps, pitched at a high schooler in AP Computer Science who likes puzzles. I couldn't find one. The paper is written for researchers, and the good journalism assumes you already know what NP means. So this post is my attempt. If you've written a `for` loop and you've noticed the padlock in your browser's address bar, you have enough to follow along.

<!-- HERO: hand-drawn map of five islands in a row, left to right, under one sky. A small boat between the third and fourth. -->

<!-- ============ OUTLINE BELOW. Notes, not prose. ============ -->

## Part 1: The Tools

### Solving vs. Checking

- Open with a Sudoku. Filling it in takes a while. Checking a finished one takes a minute.
- Second example: a combination lock. Trying every combination is slow, testing one is instant.
- The whole post hangs on this gap, so spend time here.
- Drawing: a maze seen from inside (solving) next to the same maze seen from above with the path drawn in (checking).

### P and NP Without the Jargon

- P: problems a computer can solve fast.
- NP: problems where a computer can check an answer fast.
- Everything in P is also in NP. The open question is whether NP is bigger.
- "Fast" means the work grows like `n²`, not like `2ⁿ`. Tie it to nested loops vs. trying every subset.
- Lean snippet: brute-force subset sum, 6 or 7 lines, with a note on what happens at `n = 60`.
- Diagram: two nested blobs, with a question mark on the border between them.

### Hard for Whom? Worst Case vs. Average Case

- This is the idea the paper is named for, and the one school skips.
- A problem can have a few monster instances and still be easy almost every time you meet it.
- For secrets, "hard sometimes" is useless. A lock that only jams a burglar one night in a million is not a lock.
- Drawing: a bag of puzzle pieces, mostly small and friendly, two or three with teeth.

### One-Way Functions

- Easy to do, hard to undo. Mixing two paint colors. Multiplying two big primes.
- Lean snippet: `p * q` is one line. Recovering `p` and `q` from the product is a loop that never finishes.
- This is the ingredient every password hash and every encrypted message depends on.
- Nobody has proven a single one-way function exists. Leave that sitting there for later.
- Drawing: a slide. Easy down, no ladder back up.

### Secrets Between Strangers

- Symmetric: we both hold the same key. Works, but we had to meet first to share it.
- Public-key: I mail you an open padlock. Anyone can snap it shut. Only I can open it.
- This is the padlock in the address bar. You never met the website.
- Drawing: two people on opposite cliffs, one tossing an open padlock across.

## Part 2: The Five Worlds

<!-- MASTER DIAGRAM: the five islands on one line. Left end labeled "computers can do anything". Right end labeled "we can keep secrets". Reuse this map as a "you are here" marker at the top of each world. -->

- Credit Impagliazzo for the names and for the device of walking through each world.
- Mention that he tells it with a story about young Gauss and a teacher hunting for a problem Gauss can't solve. Point readers to the paper for that telling. Use our own running characters here.
- Running characters (ours): pick two. A student who wants every homework problem solved, and a friend who wants to pass notes nobody else can read. Each world is good for one, both, or neither.

For each world, same four beats: what's true, a day in the life, who's happy, the catch.

### Algorithmica

- P = NP. Anything you can check, you can solve.
- Day in the life: scheduling, protein design, proofs of math theorems, all found by search.
- The catch: every code can be cracked the same way. No passwords, no private messages.
- Student is thrilled. Note-passer is out of luck.

### Heuristica

- Hard problems exist, but you'd have to go looking for them. The ones you meet are easy.
- Day in the life: almost identical to Algorithmica.
- The catch: making a hard puzzle takes more effort than solving it, so still no secrets.

### Pessiland

- Hard problems are everywhere, and you can make them on demand.
- What you can't make is a hard problem that you already hold the answer to. No one-way functions.
- The worst of the five. Homework is hard and notes can still be read.
- Explain the name.

### Minicrypt

- One-way functions exist. Passwords, signatures and shared-key encryption all work.
- The catch: two people have to meet before they can talk privately.
- Day in the life: a courier hands you a key before you can log in to anything.

### Cryptomania

- Public-key cryptography exists. Strangers can set up a secret in public view.
- This is the world the internet assumes.
- The catch: lots of problems we'd love to solve stay hard.

### The Whole Map

- Summary table: world, are problems hard, can you make secrets, can strangers share secrets.
- The master diagram again, now with every island labeled.

## Part 3: Where Are We?

### What We Know For Sure

- Short section. Nothing is proven. We can't rule out Algorithmica.
- Everything online runs on a bet that we're in Cryptomania.
- Why the bet looks good: decades of very smart people failing to break the same few problems.

### Why This Came Up on a Podcast in 2026

- AI is getting good at finding algorithms. That pushes toward the left side of the map.
- Quantum computers break some of the padlocks we use today, but not the idea of padlocks. New ones are built on different math.
- Roughgarden's hopeful angle from the episode: in practice we may get both ends. Computers that solve the problems we bring them, and locks that hold.
- TODO (Sean): relisten to the last ten minutes and write this section from your own notes.

### If You Want to Keep Going

- The paper. The first few pages are readable. Tell them where it gets steep.
- The podcast episode.
- Quanta's interview with Impagliazzo.
- One suggested project: write the brute-force lock cracker and time it as the lock gets longer.
