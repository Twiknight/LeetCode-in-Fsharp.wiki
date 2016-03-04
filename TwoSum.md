LeetCode Problem Link: https://leetcode.com/problems/two-sum/

Solution Source Link: https://github.com/Twiknight/LeetCode-in-Fsharp/blob/master/src/TwoSum.fs

Problem:
>Given an array of integers, return indices of the two numbers such that they add up to a specific target.

>You may assume that each input would have exactly one solution.

So first, Let's do some translation:
 1. We have an array of several integers, assume it is `arr`
 2. We have an integer, assume it is `target`
 3. Our target is, find two integers `num1` and `num2` in  the array and `num1+num2 == target`
 4. We are sure we can find `num1` and `num2`

It's easy, right?
We can just iterate the array and try to confirm that:
for each integer `i` whether we have an integer equals `target-i`

here comes the code:
```fsharp
let twoSum (nums:int[]) target =
    let length = nums.Length
    [for x in 0..length-2 do
        for y in x+1..length-1 do
            if nums.[x]+nums.[y] = target then
                yield (x,y)].Head
```

The time complexity is O(n^2)