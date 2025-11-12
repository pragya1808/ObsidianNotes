

## *Problem statement*
https://www.geeksforgeeks.org/problems/counting-sort/1
## *Approach*
https://chatgpt.com/share/68a9fae5-d624-8011-a759-e7f5c7020994

https://www.geeksforgeeks.org/dsa/counting-sort/
## *Code*
```c++
class Solution {
  public:
    string countSort(string s) {
        // code here
        char maxval;
        int count[26]={0};
        for(int i=0;i<s.size();i++){
            count[s[i]-'a']++;
            // maxval=max(maxval,s[i]);
        }
        //count has size 26 so i should loop upto 25
        //if it would have been an integer array input
        //then would've looped till the maxval
        //but here since range is fixed i don't need maxval
        for(int i=1;i<=25;i++){
            count[i]+=count[i-1];
        }
        char output[s.size()];
        for(int i=s.size()-1;i>=0;i--){
            output[count[s[i]-'a']-1]=s[i];
            count[s[i]-'a']--;
        }
        string res;
        for(int i=0;i<s.size();i++){
            res+=output[i];
        }
        return res;
    }
};
```


