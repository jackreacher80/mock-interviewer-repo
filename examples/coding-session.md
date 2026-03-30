# Example: Coding Interview Session

**Candidate Level:** Junior (1 year experience)
**Round:** Coding / DSA
**Topic:** Arrays — Two Pointers

---

## Interviewer

Let's get started. Here's your question:

### Problem: Container With Most Water

You are given an integer array `height` of length `n`. There are `n` vertical lines drawn such that the two endpoints of the `i`th line are `(i, 0)` and `(i, height[i])`.

Find two lines that together with the x-axis form a container that holds the most water. Return the maximum amount of water the container can store.

**Constraints:**
- 2 <= n <= 10^5
- 0 <= height[i] <= 10^4

**Example 1:**
Input: height = [1,8,6,2,5,4,8,3,7]
Output: 49
Explanation: Lines at index 1 (height=8) and index 8 (height=7) form the container with area = min(8,7) × (8-1) = 49

**Example 2:**
Input: height = [1,1]
Output: 1

Take a moment to think about your approach before coding.

---

## Candidate

I think we can use a brute force approach — check every pair of lines and compute the area, keeping track of the maximum.

---

## Interviewer

That would work. What's the time complexity of the brute force approach?

---

## Candidate

O(n²) because we'd check every pair.

---

## Interviewer

Right. For n = 10^5, that's 10^10 operations — too slow. Can you think of a way to do this in O(n)?

*[Note: This is Hint Level 1 — conceptual nudge. The interviewer confirms brute force works but signals it's not good enough, without giving the approach.]*

---

## Candidate

What if I use two pointers — one at the start and one at the end? The width starts at maximum. I calculate the area, then move the pointer that has the shorter height inward, because moving the taller one could never improve the result.

---

## Interviewer

Good thinking. Why can't moving the taller pointer help?

*[Note: Follow-up probe — testing whether the candidate understands WHY the approach works, not just the mechanics.]*

---

## Candidate

Because the area is limited by the shorter line. If I move the taller one inward, the width decreases but the height can't increase beyond the shorter line — so the area can only decrease or stay the same. Moving the shorter one inward might find a taller line that increases the area.

---

## Interviewer

That's a solid explanation. Go ahead and code it.

---

## Candidate

```python
def maxArea(height):
    left, right = 0, len(height) - 1
    max_water = 0
    
    while left < right:
        width = right - left
        h = min(height[left], height[right])
        max_water = max(max_water, width * h)
        
        if height[left] < height[right]:
            left += 1
        else:
            right -= 1
    
    return max_water
```

---

## Interviewer

Let's trace through this with the first example: [1,8,6,2,5,4,8,3,7].

Also — what happens when height[left] == height[right]? Does it matter which pointer you move?

*[Note: Edge case probe — testing attention to detail.]*

---

## Candidate

When they're equal, it doesn't matter — we can move either one. Both sides are equally limiting, so we need to explore both directions. Moving either is fine because the algorithm will still check all potentially optimal pairs.

---

## Interviewer

Good. Time and space complexity?

---

## Candidate

Time: O(n) — each pointer moves at most n times. Space: O(1) — just a few variables.

---

## Interview Feedback

**Question:** Container With Most Water
**Difficulty:** Medium
**Your Rating:** Hire

### What You Did Well
- Correctly identified brute force first, showing awareness of the naive approach
- Articulated the two-pointer intuition clearly, especially WHY moving the shorter pointer works
- Clean, readable code with meaningful variable names
- Correct complexity analysis

### Areas for Improvement
- Could have asked clarifying questions before starting (e.g., "Can heights be zero? Can the array be empty?")
- Didn't proactively discuss edge cases (single pair, all equal heights, ascending/descending order)
- Could have traced through the example before I asked

### Optimal Solution
Your solution IS optimal — O(n) time, O(1) space. Well done.

### Key Takeaway
Always trace through your code with an example before declaring it done. This catches bugs and shows the interviewer you verify your work.
