

## *Problem statement*
Given two strings s and t of lengths m and n respectively, find the edit distance between the strings.
**Edit Distance**
```
Edit Distance of two strings is minimum number of operations required to make one string equal to other. In order to do so you can perform any of the following three operations only :
1. Delete a character
2. Replace a character with another one
3. Insert a character
```
**Note**
```
Strings don't contain spaces
You need to find the edit distance from input string1 to input string2.
```
## *Approach* 
https://chatgpt.com/share/682988f3-4d0c-8011-a424-0ce15dbb9188
Before going to a solution, let us consider the possible operations for converting string A into B.
- If m > n, we need to remove some characters of A
- If m == n, we may need to convert some characters of A
- If m < n, we need to remove some characters from A
So the operations we need are the insertion of a character, the replacement of a character and the deletion of a character, and their corresponding cost codes are defined below.

Based on the above discussion we have the following cases.

```
If we delete ith character from A, then we have to convert remaining i – 1 characters of A to j characters of B

If we insert ith character in A, then convert these i characters of A to j – 1 characters of B

If A[i] == B[j], then we have to convert the remaining i – 1 characters of A to j – 1 characters of B

If A[i] ≠ B[j], then we have to replace ith character of A to jth character of B and convert remaining i – 1 characters of A to j – 1 characters of B
```
## *Code*
```c++
int editDistance(string s1, string s2){
if(s1.size()==0&&s2.size()==0)
    return 0;
if(s1.size()==0)
    return s2.size()+editDistance(s1,s2.substr(0,0));
if(s2.size()==0)
    return s1.size()+editDistance(s1.substr(0,0),s2);
if(s1[0]==s2[0])
    return editDistance(s1.substr(1),s2.substr(1));
    
return 1+min(editDistance(s1.substr(1),s2)//delete from s1
    ,min(editDistance(s1,s2.substr(1)),//insert from s2
        editDistance(s1.substr(1),s2.substr(1))));//replce
}
```

### top down
```c++
#include <iostream>
#include <vector>
#include <string>
using namespace std;

int editDistance(string s1, string s2) {
    int m = s1.size();
    int n = s2.size();
    vector<vector<int>> dp(m+1, vector<int>(n+1, 0));

    for(int i=0; i<=m; i++) {
        for(int j=0; j<=n; j++) {
            if(i == 0)
                dp[i][j] = j; // insert all j characters
            else if(j == 0)
                dp[i][j] = i; // remove all i characters
            else if(s1[i-1] == s2[j-1])
                dp[i][j] = dp[i-1][j-1]; // no operation
            else
                dp[i][j] = 1 + min({dp[i-1][j],    // delete
                                    dp[i][j-1],    // insert
                                    dp[i-1][j-1]}); // replace
        }
    }

    return dp[m][n];
}

```
