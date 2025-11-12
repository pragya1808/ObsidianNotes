

## *Problem statement*

## *Approach*

## *Code*
brute force:
```c++
int GCD(int n1,int n2) {
    int no = min(n1,n2);
    int maxno = 0;
    for(int j = 1; j <= no; j++){
        if(n1 % j == 0 && n2 % j == 0){
            maxno = max(maxno, j);
        }
    }
    return maxno;
}
```
**Time complexity:** O(min(n1, n2))  
**Space complexity:** O(1)

optimal code:
```c++
int GCD(int n1, int n2) {
    while (n2 != 0) {
        int temp = n2;
        n2 = n1 % n2;
        n1 = temp;
    }
    return n1;
}
```
**Time complexity:** O(log(min(n1, n2)))  
**Space complexity:** O(1)

