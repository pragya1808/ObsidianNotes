

## *Problem statement*
https://www.naukri.com/code360/problems/rotated-triangle_6573688?utm_source=youtube&utm_medium=affiliate&utm_campaign=striver_patternproblems&leftPanelTabValue=SUBMISSION
## *Approach*
## *Code*
```c++
void nStarTriangle(int N) {

for(int i=1;i<=2*N-1;i++){

// stars would be equal to the row no. uptill first half

int stars = i;

// for the second half of the rotated triangle.

if(i>N) stars = 2*N-i;

// for printing the stars in each row.

for(int j=1;j<=stars;j++){

cout<<"*";

}

// As soon as the stars for each iteration are printed, we move to the

// next row and give a line break otherwise all stars

// would get printed in 1 line.

cout<<endl;

}

}
```

