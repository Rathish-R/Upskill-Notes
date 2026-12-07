# Sliding Window — Complete Notes

## 1. What Problem Does It Solve?
Any problem asking for a **contiguous subarray/substring** that satisfies some condition, where brute force would be O(n²) or O(n³) checking every subarray. Sliding window gets you to O(n) by reusing work from the previous window instead of recomputing from scratch.

**Recognize it when you see:**
- "contiguous subarray/substring"
- "longest / shortest / count of subarrays that..."
- "at most K", "exactly K", "no more than K distinct"
- Constraint that can be checked incrementally (sum, count, frequency, distinct elements)

---

## 2. The Two Window Types

### Type A — Fixed Size Window (size `k` given)
Simplest form. One loop. Add the new element entering, remove the element leaving, update answer.
```c#
for i in range(len(arr)):
add arr[i] to window
if i >= k - 1:
update answer using current window
remove arr[i - k + 1] from window
```
### Type B — Variable Size Window (size not given, depends on condition)
Two pointers `s` (start) and `e` (end). Outer loop expands `e`. Inner `while` shrinks `s`.
```python
s = 0
for e in range(len(arr)):
add arr[e] to window
while window is INVALID:
remove arr[s] from window
s += 1
update answer using window [s, e]
```
**This is your internalized template — good.** The medium/hard difficulty almost never comes from this skeleton. It comes from the three forks below.

---

## 3. Fork 1 — Inner While Condition (the part that changes per problem)

| Condition type | While loop shrinks... | Example |
|---|---|---|
| At most K distinct | while distinct count > K | Longest Substring with At Most K Distinct Characters |
| No duplicate allowed | while current char count > 1 | Longest Substring Without Repeating Characters |
| Sum constraint | while sum > target | Minimum Size Subarray Sum |
| Exactly K distinct | atMost(K) − atMost(K−1) trick | Subarrays with K Different Integers |
| Frequency/anagram match | while window doesn't match target freq | Permutation in String, Minimum Window Substring |

**Key insight:** the while loop shrinks while the window is **invalid** (making it valid again) — EXCEPT in "minimum length" problems, where you shrink while it's **still valid**, to find the tightest valid window before it breaks.

**"Longest with constraint"** → shrink while INVALID

while window_invalid:
remove arr[s]; s += 1
update answer = max(answer, e - s + 1)

**"Shortest with constraint"** → shrink while STILL VALID

while window_valid:
update answer = min(answer, e - s + 1)
remove arr[s]; s += 1

This single distinction trips people up constantly — check which one your problem needs before coding.

---

## 4. Fork 2 — What Data Structure Tracks Window State

| Situation | Structure | Why |
|---|---|---|
| Bounded alphabet (26 lowercase, digits, ASCII) | Fixed-size array `int[26]` | O(1) space, faster than hashmap, no hashing overhead |
| Unbounded/arbitrary values (any integers, objects) | HashMap<value, count> | Can't predict the key space |
| Just need a running total, not per-element breakdown | Single int (sum/counter) | No need for a map at all — e.g. Minimum Size Subarray Sum only needs `sum` |
| Need to know "how many distinct elements are currently violating a constraint" | Extra variable `invalidCount` alongside the map | Avoids re-scanning the whole map on every step to check validity — this is what makes the window O(n) instead of O(n·26) |

**Common bug:** using a hashmap when a fixed array would do (fine, just slower) — or worse, forgetting the `invalidCount`/`distinctCount` variable and re-iterating the map inside the while loop to check "is it still invalid," which quietly turns your O(n) solution into O(n·k).

---

## 5. Fork 3 — What You Update When Adding/Removing

For every element entering or leaving the window, ask: **what exactly needs to change?**

- Frequency map: `map[x]++` / `map[x]--`, and delete key if count hits 0 (matters for "distinct count" checks)
- Distinct count: increment when a new key enters the map with count 1; decrement when a key's count hits 0
- Sum: `sum += arr[e]` / `sum -= arr[s]`
- Match count (for anagram/permutation problems): only increment/decrement a "matches" counter when a frequency **crosses exactly into or out of** the target count — not every time you touch that key

That last one is the subtlety in Minimum Window Substring — track `formed` (how many unique required chars currently have the *exact* required frequency), not just "is it in the window."

---

## 6. The Master Template (combine all forks)

```python
def sliding_window(s, condition):
    window = {}  # or array, or counter — per Fork 2
    s_ptr = 0
    answer = 0  # or infinity for "minimum" problems
    extra_state = 0  # distinctCount / invalidCount / matches — per Fork 3

    for e in range(len(s)):
        # 1. ADD s[e] to window, update extra_state
        window[s[e]] = window.get(s[e], 0) + 1

        # 2. SHRINK — pick ONE of these based on Fork 1:
        while window_is_invalid(window, extra_state):   # "longest" style
            window[s[s_ptr]] -= 1
            if window[s[s_ptr]] == 0:
                del window[s[s_ptr]]
            s_ptr += 1

        # 3. UPDATE ANSWER — position depends on problem:
        #    - after shrink loop, for "longest valid window" problems
        #    - inside a second while (still valid) for "shortest" problems
        answer = max(answer, e - s_ptr + 1)

    return answer
```

---

## 7. Pre-Coding Checklist (do this BEFORE writing any code)

For every new sliding window problem, answer these three questions on paper/mentally first:

1. **Fixed or variable window?**
2. **What structure tracks state?** (array vs map vs plain counter) — is the alphabet bounded?
3. **What's the exact shrink condition, and is this a "shrink while invalid" or "shrink while still valid" problem?**

If you can answer all three before touching code, the implementation becomes close to mechanical. If you get the problem wrong, you'll now know *which fork* you misjudged — much more useful for debugging than "I didn't get it."

---

## 8. Common Bugs (add to your running bug list)

- Forgetting to decrement/delete map entries when they hit 0 → distinct count stays wrong forever
- Confusing "shrink while invalid" vs "shrink while still valid" → completely wrong answer or infinite loop
- Recomputing validity by scanning the whole map inside the while loop → O(n·k) instead of O(n)
- Off-by-one on window length: it's `e - s + 1`, not `e - s`
- Using `List.Add`/`Append` incorrectly when tracking result lists (your known bug pattern) — same care applies here as in Arrays & Hashing
- Not resetting `extra_state` correctly when the map re-enters/re-exits a "meets target frequency" state (Minimum Window Substring class of bugs)

---

## 9. Problem Ladder (practice in this order to hit every fork)

| # | Problem | Fork it teaches |
|---|---|---|
| 1 | Longest Substring Without Repeating Characters | Basic variable window, "shrink while invalid" |
| 2 | Minimum Size Subarray Sum | Sum-based, "shrink while still valid" (shortest-window variant) |
| 3 | Longest Substring with At Most K Distinct Characters | Map + distinctCount tracking |
| 4 | Permutation in String | Fixed-size array (bounded alphabet) + exact match tracking |
| 5 | Minimum Window Substring | Hardest — combines map, `formed` counter, shortest-window shrink |
| 6 | Subarrays with K Different Integers | atMost(K) − atMost(K−1) trick — Fork 1's trickiest case |
| 7 | Sliding Window Maximum | Different beast — monotonic deque, not condition-based shrink (good to see the limits of this template) |