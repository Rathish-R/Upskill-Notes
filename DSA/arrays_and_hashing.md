# DSA Notes — Arrays & Hashing (Session: Jul 11-12, 2026)

## Problems Completed

### 1. Contains Duplicate
- Approach: HashSet, check-then-add per element
- Time: O(n) | Space: O(n)
- API tip: `set.Add(num)` returns `false` if already present — can combine check+add into `if (!set.Add(num)) return true;`
- Follow-up asked: O(1) space version → sort array, check adjacent elements (O(n log n) time)

### 2. Valid Anagram
- Approach: two frequency dictionaries, compare counts
- Bug I made: checked `sDict.ContainsKey(c)` instead of `tDict.ContainsKey(c)` in the second loop (copy-paste error) → threw `KeyNotFoundException`
- Time: O(n) | Space: O(n)
- Shortcut: `sDict[c] = sDict.GetValueOrDefault(c, 0) + 1;` replaces if/else increment logic
- Follow-up: O(1) space version using fixed `int[26]` array (only valid for lowercase English letters, not Unicode)

### 3. Two Sum
- Approach: one-pass hashmap, store `value → index`, check complement before inserting
- Correctly handles duplicate-value pairing (e.g. `[3,3], target=6`) since check happens before insert
- Time: O(n) | Space: O(n)
- Note: LeetCode guarantees a solution exists — in an interview, clarify what to do if no solution exists (exception vs empty array) instead of a sentinel like `{-1,-1}`

### 4. Group Anagrams
- Approach: canonical key (sorted string) → `Dictionary<string, List<string>>` → group → return values
- Bugs I made (first attempt, O(n²) approach):
  - Used `.Append()` instead of `.Add()` — `Append` is a LINQ method that returns a **new** sequence, doesn't mutate. Nothing was actually being added anywhere.
  - Only added a group `if(iList.Count>0)` — silently dropped strings with no anagram partner (singletons)
- Rewrote using sorted-string key approach — correct
- Time: O(n · k log k) | Space: O(n · k)
- Known optimization (not coded, but understood): replace sorted-string key with a 26-length character-count signature → O(n · k), avoids the sort

### 5. Top K Frequent Elements
- Approach: frequency dictionary → sort by value descending → take k
- Red flag caught: piping `OrderByDescending` results into a `Dictionary` via `.ToDictionary()` relies on enumeration order, which **`Dictionary` does not guarantee** as part of its contract (works today as an implementation detail, not a promise)
- Cleaner version: `dict.OrderByDescending(d => d.Value).Take(k).Select(d => d.Key).ToArray();`
- Time (sort-based): O(n log n)
- **Optimal approach — Bucket Sort:**
  - Frequency is bounded by array length `n`, so use frequency as an array index
  - `buckets[freq]` = list of numbers with that exact frequency
  - Walk buckets from highest index to lowest, collecting until you have k
  - Time: O(n) — no sorting needed
  - Not yet coded — flagged to revisit if time allows

## Recurring Bug Patterns (watch for these)
- Checking the wrong dictionary/variable after copy-pasting similar loop logic
- `Append()` vs `Add()` confusion — `Append` (LINQ) is non-mutating, `Add` (List<T>) mutates in place
- Relying on `Dictionary` enumeration order (not guaranteed) instead of explicitly sorting when order matters

## Remaining Arrays & Hashing Problems (not yet attempted)
- Product of Array Except Self
- Longest Consecutive Sequence
- Valid Sudoku
- Subarray Sum Equals K
- Majority Element
- Encode and Decode Strings
- (Good-to-have) First Missing Positive, Sort Colors

## Next Session
- Continue remaining Arrays & Hashing problems
- Then: System Design fundamentals
- Then: Two Pointers (expected fast refresh — already known)
# DSA — Arrays & Hashing: Solved Solutions (Jul 11-12, 2026)

## 1. Contains Duplicate
**Time:** O(n) | **Space:** O(n)

```csharp
public bool ContainsDuplicate(int[] nums) {
    HashSet<int> set = new HashSet<int>();
    foreach(var num in nums) {
        if(set.Contains(num)) {
            return true;
        }
        set.Add(num);
    }
    return false;
}
```

---

## 2. Valid Anagram
**Time:** O(n) | **Space:** O(n)

```csharp
public bool IsAnagram(string s, string t) {
    if(s.Length != t.Length) return false;

    Dictionary<char,int> sDict = new Dictionary<char,int>();
    Dictionary<char,int> tDict = new Dictionary<char,int>();

    foreach(char c in s) {
        if(sDict.ContainsKey(c)) {
            sDict[c] += 1;
        } else {
            sDict.Add(c, 1);
        }
    }

    foreach(char c in t) {
        if(tDict.ContainsKey(c)) {
            tDict[c] += 1;
        } else {
            tDict.Add(c, 1);
        }
    }

    foreach(var c in sDict.Keys) {
        if(!tDict.ContainsKey(c)) return false;
        if(sDict[c] != tDict[c]) return false;
    }
    return true;
}
```

---

## 3. Two Sum
**Time:** O(n) | **Space:** O(n)

```csharp
public int[] TwoSum(int[] nums, int target) {
    Dictionary<int,int> dict = new Dictionary<int,int>();
    int x = 0;
    for(int i = 0; i < nums.Length; i++) {
        x = target - nums[i];
        if(dict.ContainsKey(x)) {
            return new int[] { dict[x], i };
        }
        dict[nums[i]] = i;
    }
    return new int[] { -1, -1 };
}
```

---

## 4. Group Anagrams
**Time:** O(n · k log k) | **Space:** O(n · k)

```csharp
public IList<IList<string>> GroupAnagrams(string[] strs) {
    Dictionary<string, List<string>> dict = new Dictionary<string, List<string>>();
    foreach(string s in strs) {
        string sorted = sortString(s);
        if(!dict.ContainsKey(sorted)) {
            dict[sorted] = new List<string>();
        }
        dict[sorted].Add(s);
    }

    IList<IList<string>> ans = dict.Values
        .Select(v => (IList<string>)v)
        .ToList();

    return ans;
}

public string sortString(string str) {
    char[] list = str.ToCharArray();
    Array.Sort(list);
    return string.Join("", list);
}
```

---

## 5. Top K Frequent Elements
**Time:** O(n log n) (sort-based) | **Space:** O(n)

```csharp
public int[] TopKFrequent(int[] nums, int k) {
    Dictionary<int,int> dict = new Dictionary<int,int>();
    foreach(int i in nums) {
        if(dict.ContainsKey(i)) {
            dict[i] += 1;
        } else {
            dict[i] = 1;
        }
    }

    return dict.OrderByDescending(d => d.Value)
                .Take(k)
                .Select(d => d.Key)
                .ToArray();
}
```

**Optimal O(n) alternative (bucket sort — concept known, not yet coded):**
```csharp
public int[] TopKFrequent(int[] nums, int k) {
    Dictionary<int,int> dict = new Dictionary<int,int>();
    foreach(int i in nums) {
        dict[i] = dict.GetValueOrDefault(i, 0) + 1;
    }

    List<int>[] buckets = new List<int>[nums.Length + 1];
    for(int i = 0; i < buckets.Length; i++) buckets[i] = new List<int>();

    foreach(var kvp in dict) {
        buckets[kvp.Value].Add(kvp.Key);
    }

    List<int> result = new List<int>();
    for(int i = buckets.Length - 1; i >= 0 && result.Count < k; i--) {
        foreach(int num in buckets[i]) {
            result.Add(num);
            if(result.Count == k) break;
        }
    }
    return result.ToArray();
}
```