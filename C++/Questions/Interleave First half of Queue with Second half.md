

## *Problem statement*
https://www.geeksforgeeks.org/problems/interleave-the-first-half-of-the-queue-with-second-half/1
## *Approach*
if we want to use stack:
https://chatgpt.com/share/685a588a-2bc4-8011-9f14-33e611648135
## *Code*
```c++
class Solution {
  public:
    queue<int> rearrangeQueue(queue<int> q) {
        // code here
        int halfsize=q.size()/2;
        queue<int>temp;
        queue<int>res;
        for(int i=0;i<halfsize;i++){
            int f=q.front();
            temp.push(f);
            q.pop();
        }
        while(!q.empty() && !temp.empty() ){
            if(!temp.empty()){
                int n=temp.front();
                res.push(n);
                temp.pop();
            }
            if(!q.empty()){
                int m=q.front();
                res.push(m);
                q.pop();
            }
        }
        return res;
    }
};
```


