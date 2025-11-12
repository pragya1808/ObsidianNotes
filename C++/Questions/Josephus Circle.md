

## *Problem statement*
https://leetcode.com/problems/find-the-winner-of-the-circular-game/solutions/1601186/c-3-approach-easy-understanding/
There are `n` friends that are playing a game. The friends are sitting in a circle and are numbered from `1` to `n` in **clockwise order**. More formally, moving clockwise from the `ith` friend brings you to the `(i+1)th` friend for `1 <= i < n`, and moving clockwise from the `nth` friend brings you to the `1st` friend.

The rules of the game are as follows:

1. **Start** at the `1st` friend.
2. Count the next `k` friends in the clockwise direction **including** the friend you started at. The counting wraps around the circle and may count some friends more than once.
3. The last friend you counted leaves the circle and loses the game.
4. If there is still more than one friend in the circle, go back to step `2` **starting** from the friend **immediately clockwise** of the friend who just lost and repeat.
5. Else, the last friend in the circle wins the game.

Given the number of friends, `n`, and an integer `k`, return _the winner of the game_.
## *Approach*
can also be seen as dequeue
![[Pasted image 20250618180435.png]]
recursion also possible
![[Pasted image 20250618180521.png]]
![[Pasted image 20250618180651.png]]
![[Pasted image 20250618181417.png]]


## *Code*

### brute method
```cpp
#include<deque>
class Solution {
public:
    int findTheWinner(int n, int k) {
        deque<int> dq;
        dq.push_front(1);
        for(int i=2;i<=n;i++){
            dq.push_back(i);
        }
        while(dq.size()!=1){
            int key=1;
            while(key<k){
                int f=dq.front();
                dq.pop_front();
                dq.push_back(f);
                key++;
            }
            dq.pop_front();
        }
        return dq.front();
    }
};
```
### time optimised
```cpp
class Solution {
public:

    int helper(int n,int k){//tells the index of the person who wins
        if (n==1){// 1,2,3,.. are indexed at 0,1,2 resp.
            return 0;
        }
        return (helper(n-1,k)+k)%n;
    } 
                      
    int findTheWinner(int n, int k) {
        return helper(n,k)+1;
        //+1 is for converting 0-based indexing to 1-based indexing
    }
};
```
### space+time optimised
```cpp
class Solution {
public:

    int helper(int n,int k){
        int ans=0;
        for(int i=1;i<=n;i++){
            ans= (ans+k)%i;
        }
        return ans;
    } 
                      
    int findTheWinner(int n, int k) {
        return helper(n,k)+1;
        //+1 is for converting 0-based indexing to 1-based indexing
    }
};
```


