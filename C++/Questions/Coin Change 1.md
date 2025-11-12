

## *Problem statement*
All possible ways to perform a coin change for a given sum.
## *Approach*
for 0 sum, possible way = 1
for rest, simple [[Unbounded Knapsack]] logic is applied.
-> paste the photo
## *Code*
#### j iteration starts from 0;
```c++
public long count(int coins[], int N, int sum) {
    vector<vector<int>>dp(N+1,vector<int>(N+1,0));
	dp[0][0] = 1;
	for(int i=1; i<=N; i++){
		for(int j=0; j<=sum; j++){
			if(coins[i-1]<=j){
				dp[i][j] = dp[i][j-coins[i-1]]+dp[i-1][j];
			}else{
			dp[i][j] = dp[i-1][j];
			}
		}
	}
	return dp[N][sum];
}
```

