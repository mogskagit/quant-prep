# Counting

## Introduction
- Mosteller used probability to determine who drafted the Federalist Papers
- Fermont & Pascal wrote letters analyzing gambling games and developed probability through it
- Statistics is the logic of uncertainty while Maths is the logic of certainty
- Sets created a huge breakthrough to compartmentalize problems and solve them structurally

## Key ideas
- **Naive Definition:** $P(A) = \frac{no. favourable outcomes}{no. possible outcomes}$
- **Sample Space:** Set of all possible outcomes of an experiment
- **Event:** A subset of a sample space
- **Set:** Elements of a set are possible outcomes of the experiment
- **Sampling table:** Choosing k objects out of n  

|           | *order matters*   | *order dosen't matter* |
|-----------|-----|-------|
| *replace*     | $n^k$  | $\binom{n-k-1}{k}$    |
| *don't replace* | $n.(n-1)...(n-k-1)$  | $\binom{n}{k}$    |

## Assumptions
- All outcomes are equally likely
- There is a finite sample space

## Formulas
- **Multiplication Rule:** If we have experiments with $n_1$ possible outcomes, and for each outcome of $1^{st}$ experiment, there are $n_2$ outcomes, then there are $n_1.n_2..$ overall possible outcomes
- **Binomial Coefficient:** $\binom{n}{k} = \frac{n!}{(n-k!)k!};\ 0\ if\ k>n$ where subsets are of size k out of a group of n people

## Worked example
- You want ice cream. You have a choice between which 2 flavour cones and 3 flavour ice creams. Total number of choices are 3.2 or 2.3 which is 6. Visualize as a tree diagram.
- Probability of a full house in poker, 5 cards in hand would be as follows, out of 13 possible card choices you want a group of 3 out of total 4 possible ones, and then out of remaining 12, you want a pair out of 4 possible. All over, 5 cards out of total 52 possible ones. $$\frac{13.\binom{4}{3}.12.\binom{4}{2}}{\binom{52}{5}}$$



# Problem Set

## 1 Naive Definition of Probability

For each part, decide whether the blank should be filled in with $=$, $<$, or $>$, and give a short but clear explanation.

### Problem 1

**(a)** (probability that the total after rolling 4 fair dice is 21) ____ (probability that the total after rolling 4 fair dice is 22)

**Answer:** 21 is greater than 22 because there are more possibilities to achieve it.



**(b)** (probability that a random 2 letter word is a palindrome) ____ (probability that a random 3 letter word is a palindrome)

**Answer:** equal to, because for both, it means the first and last letters should be same



### Problem 2

A random 5 card poker hand is dealt from a standard deck of cards. Find the probability of each of the following (in terms of binomial coefficients).

**(a)** A flush (all 5 cards being of the same suit; do not count a royal flush, which is a flush with an Ace, King, Queen, Jack, and 10)

**Answer:** Total possible outcomes - $\binom{52}{5}$; No. of favourable outcomes - $4.(\binom{13}{5}-1)$



**(b)** Two pair (e.g., two 3's, two 7's, and an Ace)

**Answer:** Total possible outcomes - $\binom{52}{5}$; No. of favourable outcomes - $\binom{13}{2}.\binom{4}{2}.\binom{4}{2}.44$



### Problem 3

**(a)** How many paths are there from the point $(0,0)$ to the point $(110,111)$ in the plane such that each step either consists of going one unit up or one unit to the right?

**Answer:** Total rows is 110 and total columns is 111 to move, thus total moves is 221. We need to find unique set of 110 moves. $\binom{221}{110}$



**(b)** How many paths are there from $(0,0)$ to $(210,211)$, where each step consists of going one unit up or one unit to the right, and the path has to go through $(110,111)$?

**Answer:** Same as above, to add we need to add a 100 more paths thus $\binom{221}{110}.\binom{200}{100}$



### Problem 4

A *norepeatword* is a sequence of at least one (and possibly all) of the usual 26 letters $a,b,c,\dots,z$, with repetitions not allowed. For example, "course" is a norepeatword, but "statistics" is not. Order matters, e.g., "course" is not the same as "source".

A norepeatword is chosen randomly, with all norepeatwords equally likely. Show that the probability that it uses all 26 letters is very close to $1/e$.

**Answer:**



## 2 Story Proofs

### Problem 5

Give a story proof that $\sum_{k=0}^{n} \binom{n}{k} = 2^n$.

**Answer:**



### Problem 6

Give a story proof that

$$\frac{(2n)!}{2^n \cdot n!} = (2n-1)(2n-3)\cdots 3 \cdot 1.$$

**Answer:**



### Problem 7

Show that for all positive integers $n$ and $k$ with $n \ge k$,

$$\binom{n}{k} + \binom{n}{k-1} = \binom{n+1}{k},$$

doing this in two ways: (a) algebraically and (b) with a "story", giving an interpretation for why both sides count the same thing.

*Hint for the "story" proof:* imagine $n+1$ people, with one of them pre-designated as "president".

**(a) Algebraic proof:**



**(b) Story proof:**



[^1]: A palindrome is a string that reads the same forwards and backwards, e.g., "eye".