# Zero Knowledge Proofs

## Contents:
1. What is a ZKP
2. Why use them/examples of uses
3. Abstract examples explained
4. ZKP Definition
5. Quick explanation of modular arithmetic
6. Explination of the Discrete Log and it's power for our situation
7. Discrete Log ZKP


## What is a ZKP?
A ZKP or Zero Knowledge Proof is a system for proving a statement without revealing anything about it other than the fact that its true. For example proving that you are a member of a club without giving any information about who you are.

## Why use ZKP over typical RSA?
Voting system where everyone can vote safely, prevent any false votes or double votes, while still keeping full privacy on who everyone is and what they voted for.
Commonly used in systems like blockchains where anyone from outside can come and verify on their own that a transaction happened between two people without knowing any information about who either of them are.

## Abstract Examples:
### Where's Waldo
The simplest example:

I want to prove to you that I know where Waldo is on a page of Where's Waldo WITHOUT giving you any information that could reveal where he is.

We take the page of Where's Waldo and you turn around, I take a big piece of cardboard that covers up the whole page, with extra space on the sides. In this piece of cardboard, there is a hole the size of Waldo.

I can prove to you that I know where he is by moving the hole to only show Waldo, proving that I know he's here while giving you no information about where he is on the page (the whole page is covered).

### Two balls and the color-blind friend
Lets take two people, we can call them Peggy and Victor, Victor is fully colorblind, he has no way to see color at all. Peggy has two balls, one of them is red while the other one is green. To Victor, the balls look identical, he has no way of telling them apart.

In this situation, Peggy wants to prove to Victor that the two balls are different colors, without revealing what the two colors are and which one is which.

The setup goes as follows, Victor holds out one of the two balls in front. Peggy is allowed to look at it. Peggy then turns around, and Victor is given the option to either swap the balls or not. He then shows the new (or old) ball and Peggy must state if they have swapped or not. From the perspective of Victor, if the balls are really different colors, it should be trivial for Peggy to tell if he did or did not swap every time. If not, Peggy is forced to make a guess, sporting $50\%$ odds of getting it right.

One trial alone doesn't prove it but the odds can get low after stacking trials.

$$\left(\frac{1}{2}\right) = 0.5 = 50\% $$

$$\left(\frac{1}{2}\right)^4 = 0.0625 = 6.25\% $$

$$\left(\frac{1}{2}\right)^{10} = 0.0009765 \approx 0.09765\% $$

$$\left(\frac{1}{2}\right)^{20} \approx 9.5367 \cdot 10^{-7} \approx 0.00009536743\%$$

That means that after 20 repetitions, we can pretty much guarantee that Peggy is telling the truth and that the balls are different colors.

## *Definition of Zero Knowledge Proofs (Per Wiki)*
It must satisfy 3 things:
1. **Completeness**:
    - if the statement is true, then an honest verifier (that is, one following the protocol properly) will be convinced of this fact by an honest prover.
2. **Soundness**:
    - if the statement is false, then no cheating prover can convince an honest verifier that it is true, except with some small probability.
3. **Zero-knowledge**:
    - if the statement is true, then no verifier learns anything other than the fact that the statement is true. In other words, just knowing the statement (not the secret) is sufficient to imagine a scenario showing that the prover knows the secret.

## Math Example:
### Discrete Log of a Given Value:
Uses modular arithmetic

#### Modular Arithmetic is like a clock, it wraps around

$$14 \;\pmod{12} = 2$$

Given a value $y$, a large prime $p$, and a generator $g$, Peggy wants to prove to Victor that she knows a value of $x$ such that:

$$g^x \equiv y \;\pmod{p}$$

This is useful because from a public value of $y$, only someone who knows $x$ can quickly compute that modulus.

Note for this, the modulus only comes after the discrete log, that's why we use equivalent $\equiv$ instead of equals $=$.

A simple discrete log example first:

$$g = 3 $$

$$p = 7 $$

$$x = 5 $$

We generate our public $y$ with the following:

$$y \equiv g^x \;\pmod{p} $$

$$y = 3^5 \;\pmod{7} $$

$$y = 243 \;\pmod{7} $$

$$y = 5$$

We can now share this public key, for anyone dishonest to authenticate as me, they need to compute the value of $x$ that supports our statement:

$$g^x \equiv y \;\pmod{7} $$

$$3^x = 5 \;\pmod{7} $$

$$3^1 = 3 \;\pmod{7} \equiv 3 $$

$$3^2 = 9 \;\pmod{7} \equiv 2 $$

$$3^3 = 27 \;\pmod{7} \equiv 6 $$

$$3^4 = 81 \;\pmod{7} \equiv 4 $$

$$3^5 = 243 \;\pmod{7} \equiv 5 $$

And there we go, we were able to compute that $x = 5$

This gets MUCH harder when our $p$ prime and $g$ generator are many digits long.

**We can use this as an assumption that for our situation, computing the public $y$ value is easy but reversing the process to find $x$ is so computationally intensive that we consider it impossible**

That means that proving you know the $x$ used to generate $y$ is the same thing as proving you are the person who you say you are.

### The Actual Thing
Victor and Peggy have established the circumstances:

$$g^x \equiv y \;\pmod{p}$$

Where both people know $g$, $p$, and $y$, but only Peggy knows $x$.

They go in rounds doing the following:
Peggy generates a random number $r$. This is a temporary secret for this round. She then computes $C$ such that

$$C = g^r \;\pmod{p}$$

and sends the value of $C$ over to Victor. Victor then chooses one of two responses:
1. Asking for $r$
2. Asking for $(x + r) \bmod{\;(p - 1)}$

This uses Fermat's little theorem, can be simplified to $(x + r)$, for our purposes.

#### In the first scenario:
He can verify that Peggy is telling the truth by checking on his end that

$$C = g^r \;\pmod{p}$$

#### In the second scenario:

$$s = (x + r) \bmod{\;(p - 1)}$$

Victor can check that this was a real value of $x$ and $r$ by checking that:

$$C \cdot y = g^s$$

This works because:

$$Cy = g^s$$

$$= g^{(x + r) \bmod{\;(p - 1)}}$$

$$= g^{x + r}$$

$$= g^x \cdot g^r \;\pmod{p} $$

When you have

$$C = g^r \;\pmod{p}$$

And

$$y = g^x \;\pmod{p}$$

Therefore if

$$Cy = g^s \;\pmod{p}$$

Peggy has successfully passed for this scenario.

#### Important thing
Peggy could cheat if she knew which question Victor was going to ask by giving him a specifically setup value of $C$ but importantly, she would have to go through a discrete log which we deem impossible for this scenario.

Because a dishonest Peggy would have to guess with a $50\%$ of being correct, every round Victor can be more sure that she is telling the truth.

This goes back to the odds earlier. Thus completes our ZKP of the discrete log, Peggy can prove that she knows the value of $x$ that was used to create $y$ without revealing any information that wasn't already known.

#### Example:
Previously, Peggy and Victor agreed on the setup of:

$$g = 3$$

$$p = 7$$

With private secret:

$$x = 5$$

Peggy gave Victor her public secret:

$$y \equiv g^x \;\pmod{p}$$

$$y \equiv 3^5 \;\pmod{7}$$

$$y \equiv 243 \;\pmod{7}$$

$$y = 5$$

Later on, Peggy is trying to prove to Victor that she knows $x$ without revealing it.

##### Each Round
Peggy generates a random number $r$, lets say

$$r = 11$$

She computes $C$,

$$C = g^r \;\pmod{p}$$

$$C = 3^{11} \;\pmod{7}$$

$$C = 177147 \;\pmod{7}$$

$$C = 5$$

and gives it to Victor.

If he asks for $r$, she gives it to him and he computes:

$$C = g^{11} \;\pmod{p} $$

$$C = 5$$

If he asks for $(x + r) \bmod\;(p - 1)$ she gives:

$$(x + r) \bmod\;(p - 1) $$

$$(5 + 11) \bmod\;(6) $$

$$(16) \bmod 6 $$

$$4$$

He calculates $C \cdot y$ and sees if it matches:

$$C \cdot y \equiv g^s \;\pmod{p} $$

$$5 \cdot 5 \equiv 3^4 \;\pmod{7} $$

$$25 \equiv 81 \;\pmod{7} $$

$$4 = 4 $$

Therefore, it has been proven true. They can repeat these rounds over and over and have a high likelihood that Peggy does truly know $x$.
