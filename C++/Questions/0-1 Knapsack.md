###### Recursive
```c++
int knapsack(int *weights, int *values, int n, int maxWeight)
{
    if(n==0||maxWeight==0){
    return 0;
     }
    if(weights[n-1]<=maxWeight){
    
    return max(values[n-1]+knapsack(weights,values,n-1,maxWeight-weights[n-1]),knapsack(weights,values,n-1,maxWeight));

}else{
    return knapsack(weights,values,n-1,maxWeight);
    }

}
```
 ![[Pasted image 20250405171627.png]]

### Memoisation code
```c++
int t[n+1][w+1]
int knapsack(int wt[], int val[],int w,int n){
    if(n==0||w==0){
        return 0;
    }
    if(t[n][w]!=-1){
        return t[n][w];
    }
    if(wt[n-1]<=w){
        return t[n][w]=max(val[n-1]+knapsack(wt,val,w-wt[n-1],n-1));
    }else if(wt[n-1]>w){
        return t[n][w]=knapsack(wt,val,w,n-1);
    }
}
```

![[Pasted image 20250511141450.png]]
this element tells that if we are given the first 0,1,2 elements of val and the wt is 3 then what is the maximum profit
this is why for j=0 and i =0 we initialise 0 in the matrix 

![[Pasted image 20250405171710.png]]
