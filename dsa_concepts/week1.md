Time & Space Complexity — Explained From First Principles
Before attaching O(n) or O(1) to anything, you need to ask two questions every single time:

## Time: 
How many operations does this code do as input size grows?

## Space: 
How much extra memory does this code use as input size grows?

The "as input grows" part is key. Complexity is about growth rate, not exact count.


# Pattern 1 — Linear Scan

``` 
arr = [3, 1, 4, 1, 5, 9]

max_val = arr[0]
for i in range(1, len(arr)):
    if arr[i] > max_val:
        max_val = arr[i]
```


Why Time is O(n):
* If the array has 6 elements → loop runs 5 times.
* If the array has 1000 elements → loop runs 999 times.
* If the array has n elements → loop runs n-1 times.
* The work grows linearly with input size. That's O(n).
There's no nested loop. No repeated work. You touch each element exactly once and move on.
Why Space is O(1):
Look at what variables you created:

max_val = one variable

i =
one loop counter

That's it. Two variables regardless of whether the array has 6 elements or 6 million. The extra memory you use does not grow with input. That's O(1) — constant space.
You're not creating any new array, no list, no dictionary. Just two plain variables.


## 📌 Rule of Thumb to Internalize

### ⏱️ Time Complexity

| What you see in code              | Time Complexity | Why                                   |
|----------------------------------|-----------------|---------------------------------------|
| Single loop over `n` elements     | O(n)            | Touches each element once             |
| Loop inside a loop               | O(n²)           | For each element, visits all others   |
| No loop, just arithmetic         | O(1)            | Fixed number of operations            |

---

### 💾 Space Complexity

| What you see in code              | Space Complexity | Why                                |
|----------------------------------|------------------|------------------------------------|
| Building a new array of size `n` | O(n)             | Memory grows with input size       |
| Only fixed variables             | O(1)             | Memory stays constant              |