

## *Problem statement*
https://www.naukri.com/code360/problems/number-crown_6581894?utm_source=youtube&utm_medium=affiliate&utm_campaign=striver_patternproblems&leftPanelTabValue=PROBLEM
## *Approach*

## *Code*
```cpp
void numberCrown(int n) {

// Write your code here.

for(int i=0;i<n;i++){

for(int j=0;j<=i;j++){

cout<<j+1<<" ";

}

for(int j=0;j<2*(n-i)+1;j++){

cout<<" ";

}

int num=i+1;

for(int j=0;j<=i;j++){

cout<<num--<<" ";

}

cout<<endl;

}

}
```


