

## *Problem statement*
 You are given a string caption representing the caption for a video.
  The following actions must be performed in order to generate a valid tag for the video: 
  -  Combine all words in the string into a single *camelCase* string prefixed with `'#'`
  
   A camelCase string is one where the first letter of all words except the first one is capitalized.
  All characters after the first character in each word must be lowercase. 
  
  Remove all characters that are not an English letter, except the first '#'. 
  
  Truncate the result to a maximum of 100 characters. Return the tag after performing the actions on caption.
## *Approach*
![[Pasted image 20250615123456.png]]
## *Code*
```c++
#include<cctype>
class Solution {
public:
    string generateTag(string caption) {
        string tag="#";
        int n=caption.size();
        int i=0;
        bool first=true;
        while(i<n){
            while(i<n && caption[i]==' '){
                i++;
            }
            if(i>=n){
                break;
            }

            string word="";
            while(i<n && caption[i]!=' '){
                if(isalpha(caption[i])){
                    word+=caption[i];
                }
                i++;
            }
            if(word.empty()){
                continue;
            }
            if(first){
                for(int i=0;i<word.size();i++){
                    word[i]=tolower(word[i]);
                }
                tag+=word;
                first=!first;
            }else{
                word[0]=toupper(word[0]);
                for(int j=1;j<word.size();j++){
                    word[j]=tolower(word[j]);
                }
                tag+=word;
            }
        }
        int counter=1;
        string finalres="#";
        for(int i=1;i<tag.size();i++){
            finalres+=tag[i];
            counter++;
            if(counter==100){
                break;
            }
        }
        return finalres;
    }
};
```


