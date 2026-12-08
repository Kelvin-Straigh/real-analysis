# Lecture 1: Sets and induction

 Result 1: De Morgan's law

Statement.** (A ∪ B)ᶜ = Aᶜ ∩ Bᶜ.

Strategy.** Double inclusion: show each side is a subset of the other.

**Proof.**

(⊆) Let x ∈ (A ∪ B)ᶜ. Then x ∉ A ∪ B.
This means x ∉ A and x ∉ B.
So x ∈ Aᶜ and x ∈ Bᶜ, which means x ∈ Aᶜ ∩ Bᶜ by the definition of intersection.
Since x was arbitrary, (A ∪ B)ᶜ ⊆ Aᶜ ∩ Bᶜ.

(⊇) Let x ∈ Aᶜ ∩ Bᶜ. Then x ∈ Aᶜ and x ∈ Bᶜ.
This means x ∉ A and x ∉ B.
To be in A ∪ B, x must be in A or in B. Since x is in neither, x ∉ A ∪ B.
So x ∈ (A ∪ B)ᶜ.
Since x was arbitrary, Aᶜ ∩ Bᶜ ⊆ (A ∪ B)ᶜ.

Since each side is a subset of the other, (A ∪ B)ᶜ = Aᶜ ∩ Bᶜ. 


## Result 2: Distributive law

 A ∩ (B ∪ C) = (A ∩ B) ∪ (A ∩ C).

**Strategy.** Double inclusion, splitting into cases.

**Proof.**

(⊆) Let x ∈ A ∩ (B ∪ C). Then x ∈ A and x ∈ B ∪ C, so x ∈ B or x ∈ C.
Case 1: x ∈ B. Since x ∈ A too, x ∈ A ∩ B, so x ∈ (A ∩ B) ∪ (A ∩ C).
Case 2: x ∈ C. Since x ∈ A too, x ∈ A ∩ C, so x ∈ (A ∩ B) ∪ (A ∩ C).
In both cases, x ∈ (A ∩ B) ∪ (A ∩ C). Since x was arbitrary, A ∩ (B ∪ C) ⊆ (A ∩ B) ∪ (A ∩ C).

(⊇) Let x ∈ (A ∩ B) ∪ (A ∩ C). Then x ∈ A ∩ B or x ∈ A ∩ C.
Case 1: x ∈ A ∩ B. Then x ∈ A and x ∈ B, so x ∈ B ∪ C.
Case 2: x ∈ A ∩ C. Then x ∈ A and x ∈ C, so x ∈ B ∪ C.
In both cases, x ∈ A and x ∈ B ∪ C, so x ∈ A ∩ (B ∪ C). Since x was arbitrary, (A ∩ B) ∪ (A ∩ C) ⊆ A ∩ (B ∪ C).

Since each side is a subset of the other, A ∩ (B ∪ C) = (A ∩ B) ∪ (A ∩ C). 

## Result 3: Bernoulli's inequality

**Statement.** If c ≥ −1, then for every natural number n, (1 + c)ⁿ ≥ 1 + nc.

**Strategy.** Induction on n.

**Proof.**

Base case (n = 1): (1 + c)¹ = 1 + c = 1 + 1·c, so (1 + c)¹ ≥ 1 + 1·c holds, with equality.

Inductive step: assume (1 + c)ᵐ ≥ 1 + mc for some natural number m.
Since c ≥ −1, we have 1 + c ≥ 0, so multiplying both sides by (1 + c) keeps the direction of the inequality:
(1 + c)ᵐ⁺¹ = (1 + c)(1 + c)ᵐ ≥ (1 + c)(1 + mc).
Expanding the right side:
(1 + c)(1 + mc) = 1 + mc + c + mc² = 1 + (m + 1)c + mc².
Since m ≥ 1 and c² ≥ 0, we have mc² ≥ 0, so
1 + (m + 1)c + mc² ≥ 1 + (m + 1)c.
Therefore (1 + c)ᵐ⁺¹ ≥ 1 + (m + 1)c, so the statement holds for m + 1.

By induction, (1 + c)ⁿ ≥ 1 + nc for every natural number n. 
