

## *Problem statement*
Building Bridges in India: Consider a very long, straight river which moves from north to south. 

Assume there are n cities on both sides of the river: n cities on the left of the river and n cities on the right side of the river. 

Also, assume that these cities are numbered from 1 to n but the order is not known.

Now we want to connect as many left-right pairs of cities as possible with bridges such that no two bridges cross. 
When connecting cities, we can only connect city i on the left side to city i on the right side.
## *Approach*
[[Longest Increasing Subsequence]]
![[Pasted image 20250816150203.png]]
If we observe carefully, since the cities on the left side are already sorted, the problem can be simplified to finding the maximum increasing sequence. That means we have to use the LIS solution for finding the maximum increasing sequence on the right side cities of the river.
## *Code*

https://www.geeksforgeeks.org/dsa/dynamic-programming-building-bridges/

