

## *Problem statement*

## *Approach*

## *Code*

###### Recursive
```c++
int minCostPath(int **input, int m, int n, int i, int j) {
	// Base case
	if(i == m- 1 && j == n- 1) {
		return input[i][j];
	}
	if(i >= m || j >= n) {
		return INT_MAX;
	}
	// Recursive calls
	int x = minCostPath(input, m, n, i, j+1);
	int y = minCostPath(input, m, n, i+1, j+1);
	int z = minCostPath(input, m, n, i+1, j);
	// Small Calculation
	int ans = min(x, min(y, z)) + input[i][j];
	return ans;
}

int minCostPath(int **input, int m, int n) {
	return minCostPath(input, m, n, 0, 0);
}

int main() {
	int m, n;
	cin >> m >> n;
	int **input = new int*[m];
	for(int i = 0; i < m; i++) {
		input[i] = new int[n];
		for(int j = 0; j < n; j++) {
			cin >> input[i][j];
		}	
	}
	cout << minCostPath(input, m, n) << endl;
}
```



###### Top-down:
```c++
int minCostPath(int **input, int m, int n)
{
vector<vector<int>>dp(m,vector<int>(n,0));
dp[0][0]=input[0][0];
for(int i=1;i<n;i++){
    dp[0][i]=dp[0][i-1]+input[0][i];
}
for(int i=1;i<m;i++){
    dp[i][0]=dp[i-1][0]+input[i][0];
}
for(int i=1;i<m;i++){
    for(int j=1;j<n;j++){
        dp[i][j]=input[i][j]+min(dp[i-1][j-1],min(dp[i-1][j],dp[i][j-1]));
        }
    }
return dp[m-1][n-1];
}
```


