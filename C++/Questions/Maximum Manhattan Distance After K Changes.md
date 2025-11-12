

## *Problem statement*
https://leetcode.com/problems/maximum-manhattan-distance-after-k-changes/description/?envType=daily-question&envId=2025-06-20
## *Approach*
https://www.youtube.com/watch?v=sFGX26pBhLY

![[Pasted image 20250620162341.png]]
![[Pasted image 20250620162314.png]]
![[Pasted image 20250620162349.png]]

## *Code*
```cpp
class Solution {
public:
    int maxDistance(string s, int k) {
        int max_dist=0;
        int countN=0,countS=0,countW=0,countE=0;
        for(int i=0;s[i]!='\0';i++){
            switch(s[i]){
                case 'N':
                countN+=1;
                break;
                case 'S':
                countS+=1;
                break;
                case 'W':
                countW+=1;
                break;
                case 'E':
                countE+=1;
                break;

            }
            int total=i+1;
            int min_pairs= min(countN,countS)+min(countE,countW);
            int curr=0;
            if(k>=min_pairs){
                curr=total;
            }else{
                int base=total - 2*min_pairs;
                curr=base+2*k;
            }
            max_dist=max(curr,max_dist);
        }
        return max_dist;
    }
};
```


