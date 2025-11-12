```c++
#include<unordered_set>
class Solution {
  public:
    void solve(string &s,int start,vector<string>&v){
        unordered_set<char>map;
        if(start==s.size()-1){
            v.push_back(s);
            return;
        }
        for(int i=start;i<s.size();i++){
            if(map.find(s[i])==map.end()){
                map.insert(s[i]);
                swap(s[start],s[i]);
                solve(s,start+1,v);
                swap(s[start],s[i]);
            }
            
        }
    }
    vector<string> findPermutation(string &s) {
        // Code here there
        vector<string>v;
        solve(s,0,v);
        return v;
        
    }
};

```