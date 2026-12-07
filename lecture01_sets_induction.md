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

Since each side is a subset of the other, (A ∪ B)ᶜ = Aᶜ ∩ Bᶜ. ∎
