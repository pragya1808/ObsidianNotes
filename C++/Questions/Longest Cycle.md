

## *Problem statement*
https://leetcode.com/problems/longest-cycle-in-a-graph/description/
## *Approach*
![[Pasted image 20250606214358.png]]
![[Pasted image 20250606214748.png]]

![[Pasted image 20250606214941.png]]

## *Code*

## Wrong Code-scroll for right code
here i'm using cyclelen in the code and ++ing it at each call which leads to memory limit exceeded
```c++
class Solution {

public:

int longestlen=-1;

void dfslongestcycle(int cyclelen,int node,vector<int>visited,vector<int>&currentpath,vector<int>&edges){

cyclelen++;

visited[node]=1;

currentpath[node]=cyclelen;

int nbr=edges[node];

if(nbr!=-1){

if(!visited[nbr]){

dfslongestcycle(cyclelen,nbr,visited,currentpath,edges);

}else if(currentpath[nbr]!=0){

int currlen= currentpath[node]-currentpath[nbr]+1;

longestlen=max(longestlen,currlen);

}

}

currentpath[node]=0;

}

int longestCycle(vector<int>& edges) {

int V=edges.size();

vector<int>visited(V,0);//having only 1 or 0 outgoing edge

//i is connected to edges[i];

//so we need not make another list

vector<int>currentpath(V,0);

for(int i=0;i<V;i++){

if(!visited[i]){

dfslongestcycle(0,i,visited,currentpath,edges);

}

}

return longestlen;

}

};
```

## Right code
```c++
class Solution {
public:
    int longest = -1;

    void dfs(int step, int node, vector<int>& visited, vector<int>& currentPath, vector<int>& edges) {
        visited[node] = 1;
        currentPath[node] = step;

        int nbr = edges[node];
        if (nbr != -1) {
            if (!visited[nbr]) {
                dfs(step + 1, nbr, visited, currentPath, edges);
            } else if (currentPath[nbr] != 0) {
                // Found a cycle
                longest = max(longest, step - currentPath[nbr] + 1);
            }
        }

        currentPath[node] = 0; // 🧠 Backtrack
    }

    int longestCycle(vector<int>& edges) {
        int n = edges.size();
        vector<int> visited(n, 0);
        vector<int> currentPath(n, 0);

        for (int i = 0; i < n; ++i) {
            if (!visited[i]) {
                dfs(1, i, visited, currentPath, edges);
            }
        }

        return longest;
    }
};

```