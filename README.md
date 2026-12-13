# Find-the-Winner-of-an-Array-Game
class Solution:
    def getWinner(self, arr: list[int], k: int) -> int:
        n=len(arr)
        if k>=n:
            return max(arr)
        x=arr[0]
        c=0
        for i in range(1,n):
            y=arr[i]
            if x>y:
                c+=1
            else:
                x=y
                c=1
            if c==k:
                return x
        return x
