

## *Problem statement*
https://www.geeksforgeeks.org/problems/n-digit-numbers-with-digits-in-increasing-order5903/1
## *Approach*

## *Code*
code 1
```c++
// User function Template for C++
class Solution {
  public:
    void solve(vector<int>&v,vector<int>&res,int n){
        if(n==0){
            int ans=0;
            for(int i=0;i<v.size();i++){
                ans=ans*10+v[i];
            }
            res.push_back(ans);
            return;
        }
        for(int i=1;i<=9;i++){
            if(v.empty() || i>v[v.size()-1]){
               v.push_back(i);
               solve(v,res,n-1);
               v.pop_back();
            }
        } 
    }
    vector<int> increasingNumbers(int n) {
        // Write Your Code here
        vector<int>result;
        if(n==1){
            for(int i=0;i<10;i++){
                result.push_back(i);
            }
            return result;
        }else{
            vector<int>v;
            solve(v,result,n);
            return result;
        }
    }
};
```
code 2:
```c++
class Solution {
public:
    void solve(vector<int>& v, vector<int>& res, int n) {
        if (n == 0) {
            int ans = 0;
            for (int digit : v) {
                ans = ans * 10 + digit;
            }
            res.push_back(ans);
            return;
        }
        int start = v.empty() ? 1 : v.back() + 1;
        for (int i = start; i <= 9; i++) {
            v.push_back(i);
            solve(v, res, n - 1);
            v.pop_back();
        }
    }
    vector<int> increasingNumbers(int n) {
        vector<int> result;
        if (n == 1) {
            for (int i = 0; i < 10; i++) result.push_back(i);
            return result;
        }
        vector<int> v;
        solve(v, result, n);
        return result;
    }
};

```