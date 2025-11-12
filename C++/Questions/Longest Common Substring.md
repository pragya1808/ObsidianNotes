

## *Problem statement*
https://www.geeksforgeeks.org/problems/longest-common-substring1452/1?itm_source=geeksforgeeks&itm_medium=article&itm_campaign=practice_card
## *Approach*
same as[[Longest Common Subsequence]] except since the characters must be consecutive so if 
```
s1[i-1]!=s2[j-1]
```
we initialise
```
dp[i][j]=0;
```
dp stores the length of the longest common substring


![[Pasted image 20250406232244.png]]

## *Code*
![[Pasted image 20250406232506.png]]


