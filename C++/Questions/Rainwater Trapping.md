

## *Problem statement*

## *Approach*
![[Pasted image 20250629171032.png]]
![[Pasted image 20250629173029.png]]

## *Code*
```cpp
class Solution {
public:
    int trap(vector<int>& height) {
        int n=height.size();
        vector<int> mxr(n);
        vector<int> mxl(n);
        mxl[0]=height[0];
        for(int i=1;i<n;i++){
            mxl[i]=max(height[i],mxl[i-1]);
        }
        mxr[n-1]=height[n-1];
        for(int i=n-2;i>=0;i--){
            mxr[i]=max(height[i],mxr[i+1]);
        }
        vector<int>water(n);
        for(int i=0;i<n;i++){
            water[i]=min(mxr[i],mxl[i])-height[i];
        }
        int sum=0;
        for(int i=0;i<n;i++){
            sum+=water[i];
        }
        return sum;
    }
};
```




