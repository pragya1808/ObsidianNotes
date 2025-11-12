

## *Problem statement*
https://leetcode.com/problems/online-stck-span/description/
## *Approach*
https://chatgpt.com/c/68583455-b8c4-8011-8cc4-b43ba3a9e377
## *Code*
```cpp
class StockSpanner {
public:
    stack<pair<int,int>>a;//{price,span}
    StockSpanner() {
        
    }
    
    int next(int price) {
        
        int span=1;
        while(!a.empty() && a.top().first<=price){
            span+=a.top().second;
            a.pop();
        }
        a.push({price,span});
        return span;
    }
};
```

