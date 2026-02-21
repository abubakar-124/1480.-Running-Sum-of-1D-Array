# 1480.-Running-Sum-of-1D-Array
🚀 LeetCode Journey

This repository documents my LeetCode problem-solving journey, where I solve problems consistently to strengthen my understanding of Data Structures, Algorithms, and problem-solving techniques.

The goal is to focus on clarity, efficiency, and continuous improvement, one problem at a time.

📌 Progress Tracker
Day	Problem	Difficulty	Topic
Day 1	1480. Running Sum of 1D Array	Easy 🟢	Arrays / Prefix Sum
🧠 Approach & Learning Strategy

Solve 1 problem daily

Focus on fundamentals first

Write clean and readable code

Analyze time & space complexity

Group problems by DSA topics

🛠️ Tech Stack

Language: Python

Platform: LeetCode

class Solution:
    def runningSum(self, nums: List[int]) -> List[int]:
        for i in range(1, len(nums)):
            nums[i] = nums[i] + nums[i-1]

        return nums

# Problem: 1480. Running Sum of 1D Array
# Difficulty: Easy
# Approach: Prefix Sum
# Time Complexity: O(n)
# Space Complexity: O(1)
🎯 Commitment

📅 Consistency over speed

🧩 Learn patterns, not just solutions

🚀 Long-term growth in DSA & problem-solving

⭐ Feel free to explore, suggest improvements, or follow my journey.
Let’s grow one problem at a time.
