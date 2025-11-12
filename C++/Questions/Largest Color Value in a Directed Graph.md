

## *Problem statement*
https://leetcode.com/problems/largest-color-value-in-a-directed-graph/
## *Approach*
https://youtu.be/uJJOFZZ_Bhc?si=Xe68Nn6rgtBu1POE
![[Pasted image 20250609222206.png]]
![[Pasted image 20250611125556.png]]
![[Pasted image 20250611125623.png]]
![[Pasted image 20250611130141.png]]
![[Pasted image 20250611141540.png]]


## *Code*
```cpp
#include<queue>
class Solution {
public:
    int largestPathValue(string colors, vector<vector<int>>& edges) {
        int V=colors.size();
        vector<vector<int>> graph(V);
        vector<vector<int>>nodecolor(V,vector<int>(26,0));
        //`nodecolor[i][c]` stores the **maximum number of times color `c` (0 = 'a', ..., 25 = 'z') has appeared** on **any path ending at node `i`**.
        vector<int>indegree(V,0);
        int maxcolour=0;
        for(int i=0;i<edges.size();i++){
            int a=edges[i][0];
            int b=edges[i][1];
            graph[a].push_back(b);
        }
        for(int i=0;i<V;i++){
            for(int &x:graph[i]){
                indegree[x]+=1;
            }
        }
        queue<int> q;
        for(int i=0;i<V;i++){
            if(indegree[i]==0){
                q.push(i);
            }
        }
        int count=0;
        while(!q.empty()){
            int f=q.front();
            q.pop();
            count+=1;
            nodecolor[f][colors[f]-'a']++;
            maxcolour=max(maxcolour,nodecolor[f][colors[f]-'a']);
            //`nodecolor[i][c]` stores the **maximum number of times color `c` (0 = 'a', ..., 25 = 'z') has appeared** on **any path ending at node `i`**.
            for(int nbr:graph[f]){
                indegree[nbr]--;
                if(indegree[nbr]==0){
                    q.push(nbr);
                }

                //passing colours to the nbr,updating max
                for(int j=0;j<26;j++){
                    nodecolor[nbr][j]=max(nodecolor[nbr][j],nodecolor[f][j]);
                }

            }
        }
        return count==V?maxcolour:-1;
    }
};
``````


