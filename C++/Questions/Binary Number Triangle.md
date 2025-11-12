

## *Problem statement*
https://www.naukri.com/code360/problems/binary-number-triangle_6581890?utm_source=youtube&utm_medium=affiliate&utm_campaign=striver_patternproblems&leftPanelTabValue=SUBMISSION
## *Approach*

## *Code*
```c++
void nBinaryTriangle(int n) {

int start = 1; // variable to keep track of starting number for each row

for (int i = 1; i <= n; i++) {

// Set start for the current row: odd rows start with 1, even rows with 0

if (i % 2 == 0) {

start = 0;

} else {

start = 1;

}

  

for (int j = 1; j <= i; j++) {

cout << start<<" ";

start = 1 - start; // flip 1->0 or 0->1

}

cout << endl;

}

}
```


