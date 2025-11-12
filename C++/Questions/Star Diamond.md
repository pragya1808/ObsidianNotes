

## *Problem statement*
https://www.naukri.com/code360/problems/star-diamond_6573686?utm_source=youtube&utm_medium=affiliate&utm_campaign=striver_patternproblems&leftPanelTabValue=SUBMISSION
## *Approach*

## *Code*
```c++
void erect_pyr(int n){

for(int i=0;i<n;i++){

for(int j=0;j<n-i-1;j++){

cout<<" ";

}

for(int j=0;j<2*i+1;j++){

cout<<"*";

}

cout<<endl;

}

}

void inverted_pyr(int n) {

// code here

for(int i=0;i<n;i++){

for(int j=0;j<i;j++){

cout<<" ";

}

for(int j=0;j<2*(n-i-1)+1;j++){

cout<<"*";

}

cout<<endl;

}

}

void nStarDiamond(int n) {

erect_pyr(n);

inverted_pyr(n);

}
```