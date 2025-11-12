

## *Problem statement*
https://www.geeksforgeeks.org/problems/generate-all-binary-strings/1
## *Approach*
![[Pasted image 20250615171758.png]]
![[Pasted image 20250615171809.png]]

![[Pasted image 20250615171829.png]]

## *Code*
```c++
class Solution {
  public:
    void helper(int n, string res, char last, vector<string>& output) {
        if (n == 0) {
            output.push_back(res);
            return;
        }
        // Always allowed to add '0'
        helper(n - 1, res + '0', '0', output);
        // Add '1' only if last char was '0'
        if (last == '0') {
            helper(n - 1, res + '1', '1', output); // ✅ fixed
        }
    }
    vector<string> generateBinaryStrings(int num) {
        vector<string> res;
        helper(num, "", '0', res);
        return res;
    }
};

```


