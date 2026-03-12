# Bloom Filter

A **Bloom Filter** is a space-efficient probabilistic data structure used to test whether an element is a member of a set. It can return **false positives but never false negatives**, making it extremely useful for high-performance systems where memory efficiency matters.

This project implements a **Bloom Filter with configurable size and number of hash functions.**

---

## Features

- Fast membership checks **O(k)** where `k` = number of hash functions  
- Memory-efficient probabilistic structure  
- Configurable filter size  
- Configurable number of hash functions  
- Simple API for adding and checking elements  

---

## How Bloom Filters Work

A Bloom Filter consists of:

- A **bit array** of size `m`
- `k` **independent hash functions**

---

## Adding an Element

1. The element is passed through `k` hash functions.
2. Each hash function produces an index in the bit array.
3. The bits at those indices are set to `1`.

---

## Checking an Element

1. Hash the element with the same `k` hash functions.
2. Check the corresponding bit positions.

- If **any bit is 0** → element is **definitely NOT in the set**
- If **all bits are 1** → element is **probably in the set**
