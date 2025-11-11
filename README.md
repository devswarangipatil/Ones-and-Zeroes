# Ones-and-Zeroes

You are given an array of binary strings strs and two integers m and n.

Return the size of the largest subset of strs such that there are at most m 0's and n 1's in the subset.

A set x is a subset of a set y if all elements of x are also elements of y.

 from collections import defaultdict

class Solution(object):
    def findMaxForm(self, strs, m, n):
        dp = {(0, 0): 0}  
        for s in strs:
            zeros = s.count('0')
            ones = s.count('1')

            new_dp = dict(dp)

            for (z, o), size in dp.items():
                new_z, new_o = z + zeros, o + ones

                if new_z <= m and new_o <= n:
                    new_dp[(new_z, new_o)] = max(new_dp.get((new_z, new_o), 0), size + 1)

            dp = new_dp 

        return max(dp.values())
