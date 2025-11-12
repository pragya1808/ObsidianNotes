

## *Problem statement*
https://www.geeksforgeeks.org/palindrome-partitioning-dp-17/
## *Approach*
https://claude.ai/share/2dd9cfed-db3d-4119-9129-6107661ebd04 better

https://chatgpt.com/share/689786dc-007c-8011-b41c-a28f1a7ac074
## *Code*
dp approach
```c++

// User function Template for C++
#include<climits>
class Solution {
  public:
  bool ispalindrome(string &s,int start,int end){
      while(start<end){
          if(s[start]!=s[end]){
              return false;
          }
          start++;
          end--;
      }
      return true;
  }
  int dp[1001][1001];
  int solve(string &s, int i,int j){
      if(i>=j){
          return 0;
      }
      if(dp[i][j]!=-1){
          return dp[i][j];
      }
      if(ispalindrome(s,i,j)){
          dp[i][j]=0;
          return 0;//already a palindrome so no partition needed
      }
    int res=INT_MAX;
    for(int k=i;k<=j-1;k++){
        int left,right;
        if(dp[i][k]!=-1){
            left=dp[i][k];
        }else{
            left=solve(s,i,k);
        }
        if(dp[k+1][j]!=-1){
            right=dp[k+1][j];
        }else{
            right=solve(s,k+1,j);
        }
        int temp=left+right+1;
        res=min(res,temp);
    }
      dp[i][j]=res;
      return dp[i][j];
  }
    int palPartition(string &s) {
        for(int i=0;i<s.size();i++){
            for(int j=0;j<s.size();j++){
                dp[i][j]=-1;
            }
        }
        return solve(s,0,s.size()-1);
        
    }
};
```
recursive backtracking approach
```c++
class Solution {
public:
    bool ispalindrome(const string &s) {
        int start = 0, end = s.size() - 1;
        while (start < end) {
            if (s[start] != s[end]) return false;
            start++;
            end--;
        }
        return true;
    }

    void helper(int index, string &s, vector<string> &path, vector<vector<string>> &res) {
        if (index == s.size()) {
            res.push_back(path);
            return;
        }

        for (int i = index; i < s.size(); i++) {
            string sub = s.substr(index, i - index + 1);
            if (ispalindrome(sub)) {
                path.push_back(sub);
                helper(i + 1, s, path, res);
                path.pop_back(); // backtrack
            }
        }
    }

    vector<vector<string>> partition(string s) {
        vector<vector<string>> res;
        vector<string> path;
        helper(0, s, path, res);
        return res;
    }
};

```

