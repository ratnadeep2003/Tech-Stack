# Analysis of Algorithms

## 1. Dominance Relation (growth rate)

`decreasing < constant < logarithmic < polynomial < exponential`

Example: `1/n < 1 < log n < √n < n < n log n < n² < n³ < 2ⁿ < n!`

## 2. Types of Analysis

For a fixed input size `n`:

| Case | Meaning |
|---|---|
| Best | Minimum operations (most favourable input) |
| Worst | Maximum operations (least favourable input) |
| Average | Expected operations over an assumed input distribution |

> Cases and bounds are independent. Any case can be described with O, Ω or Θ.

## 3. Types of Bounds

Number line analogy, with reference to **70**:

`... 67, 68, 69, [70], 71, 72, 73, 74 ...`

| Bound | Values | Notation |
|---|---|---|
| Upper (tight or loose) | 70, 71, 72, ... | O |
| Lower (tight or loose) | ..., 68, 69, 70 | Ω |
| Tight (both upper and lower) | 70 | Θ |
| Loose upper (strictly above) | 71, 72, ... | o |
| Loose lower (strictly below) | ..., 68, 69 | ω |

## 4. Asymptotic Notations

Let `f(n)` and `g(n)` be non-negative functions of `n`, and `n₀ > 0`.

| Notation | Definition (for all n ≥ n₀) | Quantifier on c | lim f(n)/g(n)* | Like |
|---|---|---|---|---|
| f = O(g) | f(n) ≤ c·g(n) | some c > 0 | < ∞ | ≤ |
| f = Ω(g) | f(n) ≥ c·g(n) | some c > 0 | > 0 | ≥ |
| f = Θ(g) | c₁·g(n) ≤ f(n) ≤ c₂·g(n) | some c₁, c₂ > 0 | finite, non-zero | = |
| f = o(g) | f(n) < c·g(n) | **every** c > 0 | 0 | < |
| f = ω(g) | f(n) > c·g(n) | **every** c > 0 | ∞ | > |

\* The limit test applies when the limit exists. For o and ω, `n₀` may depend on `c`.

## 5. Example: f(n) = 2n² + 3n + 9

- **O(n²)**: true, since f(n) ≤ 14n² for n ≥ 1
- **Ω(n²)**: true, since f(n) ≥ 2n² for n ≥ 1
- **Θ(n²)**: true, since both hold
- **o(n²)**: false. It must hold for every c, but with c = 1, `f(n) < n²` never holds. The ratio tends to 2, not 0.
- **o(n³), o(n⁴)**: true, since the ratio tends to 0

## 6. Example: f(n) = n

| Statement | Answer | Reason |
|---|---|---|
| Ω(n) | True | Tight lower bound |
| Ω(√n) | True | Loose lower bound, n ≥ √n for n ≥ 1 |
| Ω(n²) | False | n² grows faster than n |
| ω(n) | False | n > c·n fails for c ≥ 1 |
| ω(√n) | True | n/√n = √n → ∞ |
| ω(1) | True | n/1 → ∞ |

## 7. Counting Operations

Assume each basic operation (assign, compare, arithmetic) costs 1.

**Single loop**

```
sum = 0                    // 1
for (i = 0; i < n; i++)    // 1 init, n+1 compares, n increments
    sum = sum + i          // 2n (add, assign)
```

f(n) = 1 + 1 + (n+1) + n + 2n = 4n + 3 → **Θ(n)**

**Nested loop**

```
for (i = 0; i < n; i++)
    for (j = 0; j < n; j++)
        count++            // runs n² times
```

Dominant term is n² → **Θ(n²)**

## 8. Math Basics

| Formula | Growth |
|---|---|
| log(ab) = log a + log b | - |
| log(aᵏ) = k·log a | - |
| 1 + 2 + ... + n = n(n+1)/2 | Θ(n²) |
| 1 + 2 + 4 + ... + n = 2n − 1 (n a power of 2) | Θ(n) |
| 1 + 1/2 + ... + 1/n | Θ(log n) |

## 9. Properties of Notations

| Property | Meaning | Holds for |
|---|---|---|
| Reflexive | f = X(f) | O, Ω, Θ |
| Symmetric | f = Θ(g) ⇔ g = Θ(f) | Θ |
| Transpose symmetric | f = O(g) ⇔ g = Ω(f) | O/Ω, o/ω |
| Transitive | f = X(g), g = X(h) ⇒ f = X(h) | O, Ω, Θ, o, ω |

## Quick Rule

For a polynomial with highest degree `k` (positive leading coefficient):

- Θ(nᵏ)
- O(nᵐ) for m ≥ k, o(nᵐ) for m > k
- Ω(nᵐ) for m ≤ k, ω(nᵐ) for m < k