

## *Problem statement*
Whis and Beerus are playing a new game today. They form a tower of N coins and make a move in alternate turns. Beerus plays first. In one step, the player can remove either 1, X, or Y coins from the tower. The person to make the last move wins the game. Can you find out who wins the game?
## *Approach*
![[Screencast from 2025-05-30 18-02-53.webm]]
## *Code*

```c++
string findWinner(int n, int x, int y)
{
    if (y < x) swap(x, y);
    
    bool *dp = new bool[n + 1]();
    dp[0] = false; // 0 coins => losing state
    
    for (int i = 1; i <= n; i++) {
        if (i == 1 || i == x || i == y) {
            dp[i] = true;
        } else if (i < x) {
            dp[i] = !dp[i - 1];
        } else if (i < y) {
            dp[i] = !(dp[i - 1] && dp[i - x]);
        } else {
            dp[i] = !(dp[i - 1] && dp[i - x] && dp[i - y]);
        }
    }

    return dp[n]==true ? "Beerus" : "whis";
}
```
OR
```c++
string findWinner(int n, int x, int y)
{
    if (y < x) swap(x, y);
    
    int *dp = new bool[n + 1]();
    dp[0] = 0; // 0 coins => losing state
    
    for (int i = 1; i <= n; i++) {
        if (i == 1 || i == x || i == y) {
            dp[i] = 1;
        } else if (i < x) {
            dp[i] = !dp[i - 1];
        } else if (i < y) {
            dp[i] = max(dp[i - 1]^1,dp[i - x]^1);
        } else {
            dp[i] = max(max(dp[i - 1]^1,dp[i - y]),dp[i - x]^1);
        }
    }

    return dp[n]==1 ? "Beerus" : "whis";
}

```