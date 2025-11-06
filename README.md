# largest-number
class Solution(object):     def largestNumber(self, nums):        def cmp(a,b):return (a+b&lt;b+a)-(a+b>b+a)        nums=sorted(map(str,nums),key=cmp_to_key(cmp))        r=''.join(nums)        return '0'if r[0]=='0'else r  
