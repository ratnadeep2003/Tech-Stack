# Time and Space Complexity

## Definitions

- **Time Complexity (T.C):** how an algorithm's runtime grows with respect to its input.
- **Space Complexity (S.C):** how the RAM used by an algorithm grows with respect to its input (running programs reside in RAM).

| Complexity | Measured using |
|---|---|
| Time | Number of operations the code performs |
| Space | Memory taken by data and variables |

Both are expressed in **Big O** notation.

## Big O Notation

| Big O | Name | Meaning |
|---|---|---|
| `O(1)` | Constant | Same number of operations for any input |
| `O(log N)` | Logarithmic | Grows very slowly, e.g. input halves at every step |
| `O(N)` | Linear | Runtime is proportional to N |
| `O(N²)` | Quadratic | Runtime is proportional to the square of N |

**Best to worst:** `O(1)` → `O(log N)` → `O(N)` → `O(N²)`

## Example: N = 100 million (10⁸)

| Complexity | Approx. operations |
|---|---|
| `O(1)` | Fixed (e.g. 1) |
| `O(log₂ N)` | 27 |
| `O(N)` | 10⁸ (100 million) |
| `O(N²)` | 10¹⁶ |

## Calculating Time Complexity

```cpp
for (int i = 0; i < n; i++) {
    cout << i;
}
```

| Operation | Times executed |
|---|---|
| `i = 0` (initialization) | 1 |
| `i < n` (condition check) | N + 1 |
| `cout << i` (body) | N |
| `i++` (increment) | N |
| **Total** | **3N + 2** |

### Why N + 1 checks?

For `n = 3`:

| i | `i < 3` | Print | `i++` |
|---|---|---|---|
| 0 | true | yes | yes |
| 1 | true | yes | yes |
| 2 | true | yes | yes |
| 3 | **false** (loop exits) | no | no |

That is 1 initialization + 4 checks + 3 prints + 3 increments = **11 = 3(3) + 2**.

> **Note:** `3N + 1` comes from counting the condition only N times and skipping the final false check. The exact count is `3N + 2`. The Big O is the same.

`T.C = O(3N + 2) = O(N)`

## Rules for Big O

1. Ignore constant factors: `O(3N)` → `O(N)`
2. Ignore constant terms: `O(N + 2)` → `O(N)`
3. Ignore lower-order terms: `O(N² + N)` → `O(N²)`

## Acceptable Range of Solutions

A common rule of thumb for a time limit of about 1 second:

| Operations | Verdict |
|---|---|
| Less than 10⁷ | Always acceptable |
| 10⁷ to 10⁸ | Mostly acceptable |
| Greater than 10⁸ | Generally not acceptable |

**Example:** `0 <= N <= 10⁵`

| T.C of your code | Operations at N = 10⁵ | Verdict |
|---|---|---|
| `O(N²)` | (10⁵)² = 10¹⁰ | Not acceptable |
| `O(N log N)` | 10⁵ × log₂(10⁵) ≈ 1.7 × 10⁶ | Acceptable |

## Example: Logarithmic Loop

```cpp
int i = 1;
while (i < n) {
    cout << i;
    i = i * 2;
}
```

### Track the value of i

| Iterations completed (k) | Value of i |
|---|---|
| 0 | 1 = 2⁰ |
| 1 | 2 = 2¹ |
| 2 | 4 = 2² |
| 3 | 8 = 2³ |
| k | **2ᵏ** |

`i` is **doubled** each time, so after k iterations it is `2ᵏ`, not `2k`.

### Solve for k

The loop keeps running while `i < n`:

```
2^k < n
log₂(2^k) < log₂(n)
k * log₂(2) < log₂(n)
k < log₂(n)            (since log₂(2) = 1)
```

So the loop runs `k = ⌈log₂ n⌉` times (for n > 1).

**Check:** for `n = 10`, i = 1, 2, 4, 8 → 4 iterations, and ⌈log₂ 10⌉ = ⌈3.32⌉ = 4.

### Total operations

| Operation | Times executed |
|---|---|
| `i = 1` | 1 |
| `i < n` | k + 1 |
| `cout << i` | k |
| `i = i * 2` | k |
| **Total** | **3k + 2** |

`T.C = O(3 log₂ n + 2) = O(log N)`# Time and Space Complexity

## Definitions

- **Time Complexity (T.C):** how an algorithm's runtime grows with respect to its input.
- **Space Complexity (S.C):** how the RAM used by an algorithm grows with respect to its input (running programs reside in RAM).

| Complexity | Measured using |
|---|---|
| Time | Number of operations the code performs |
| Space | Memory taken by data and variables |

Both are expressed in **Big O** notation.

## Big O Notation

| Big O | Name | Meaning |
|---|---|---|
| `O(1)` | Constant | Same number of operations for any input |
| `O(log N)` | Logarithmic | Grows very slowly, e.g. input halves at every step |
| `O(N)` | Linear | Runtime is proportional to N |
| `O(N²)` | Quadratic | Runtime is proportional to the square of N |

**Best to worst:** `O(1)` → `O(log N)` → `O(N)` → `O(N²)`

## Example: N = 100 million (10⁸)

| Complexity | Approx. operations |
|---|---|
| `O(1)` | Fixed (e.g. 1) |
| `O(log₂ N)` | 27 |
| `O(N)` | 10⁸ (100 million) |
| `O(N²)` | 10¹⁶ |

## Calculating Time Complexity

```cpp
for (int i = 0; i < n; i++) {
    cout << i;
}
```

| Operation | Times executed |
|---|---|
| `i = 0` (initialization) | 1 |
| `i < n` (condition check) | N + 1 |
| `cout << i` (body) | N |
| `i++` (increment) | N |
| **Total** | **3N + 2** |

### Why N + 1 checks?

For `n = 3`:

| i | `i < 3` | Print | `i++` |
|---|---|---|---|
| 0 | true | yes | yes |
| 1 | true | yes | yes |
| 2 | true | yes | yes |
| 3 | **false** (loop exits) | no | no |

That is 1 initialization + 4 checks + 3 prints + 3 increments = **11 = 3(3) + 2**.

> **Note:** `3N + 1` comes from counting the condition only N times and skipping the final false check. The exact count is `3N + 2`. The Big O is the same.

`T.C = O(3N + 2) = O(N)`

## Rules for Big O

1. Ignore constant factors: `O(3N)` → `O(N)`
2. Ignore constant terms: `O(N + 2)` → `O(N)`
3. Ignore lower-order terms: `O(N² + N)` → `O(N²)`

## Acceptable Range of Solutions

A common rule of thumb for a time limit of about 1 second:

| Operations | Verdict |
|---|---|
| Less than 10⁷ | Always acceptable |
| 10⁷ to 10⁸ | Mostly acceptable |
| Greater than 10⁸ | Generally not acceptable |

**Example:** `0 <= N <= 10⁵`

| T.C of your code | Operations at N = 10⁵ | Verdict |
|---|---|---|
| `O(N²)` | (10⁵)² = 10¹⁰ | Not acceptable |
| `O(N log N)` | 10⁵ × log₂(10⁵) ≈ 1.7 × 10⁶ | Acceptable |

## Example: Logarithmic Loop

```cpp
int i = 1;
while (i < n) {
    cout << i;
    i = i * 2;
}
```

### Track the value of i

| Iterations completed (k) | Value of i |
|---|---|
| 0 | 1 = 2⁰ |
| 1 | 2 = 2¹ |
| 2 | 4 = 2² |
| 3 | 8 = 2³ |
| k | **2ᵏ** |

`i` is **doubled** each time, so after k iterations it is `2ᵏ`, not `2k`.

### Solve for k

The loop keeps running while `i < n`:

```
2ᵏ < n
log₂(2ᵏ2ᵏ) < log₂(n)
k * log₂(2) < log₂(n)
k < log₂(n)            (since log₂(2) = 1)
```

So the loop runs `k = ⌈log₂ n⌉` times (for n > 1).

**Check:** for `n = 10`, i = 1, 2, 4, 8 → 4 iterations, and ⌈log₂ 10⌉ = ⌈3.32⌉ = 4.

### Total operations

| Operation | Times executed |
|---|---|
| `i = 1` | 1 |
| `i < n` | k + 1 |
| `cout << i` | k |
| `i = i * 2` | k |
| **Total** | **3k + 2** |

`T.C = O(3 log₂ n + 2) = O(log N)`


--------------------------------------------------------------------------------------------

Rate of growth comparison: 
Decreasing < Constant < Logarithmic < Ploynomial < Expo <  Function 
1/n < 10 < logN < square root(n) < n < n^2 < n^3 < .........2^n < 3^n < n! < n^n 