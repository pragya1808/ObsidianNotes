

## *Problem statement*
https://leetcode.com/problems/convert-sorted-array-to-binary-search-tree/submissions/1695613864/
## *Approach*
A naive way is to apply the [[Sorted Array to BST]] solution directly. In each recursive call, we
would have to traverse half of the list’s length to find the middle element. The run time complexity is clearly O(nlogn), where n is the total number of elements in the list. This is because each level of recursive call requires a total of n/2 traversal steps in the list, and there are a total of logn number of levels (ie, the height of the balanced tree).

**Solution: Hint:** How about inserting nodes following the list order? If we can achieve this, we no longer need to find the middle element as we are able to traverse the list while inserting nodes to the tree

> **Best Solution:** As usual, the best solution requires us to think from another perspective. In other words, we no longer create nodes in the tree using the top-down approach. Create nodes bottom-up, and assign them to their parents. The bottom-up approach enables us to access the list in its order while creating nodes.

Isn’t the bottom-up approach precise? Any time we are stuck with the top-down approach, we can give bottom-up a try. Although the bottom-up approach is not the most natural way we think, it is helpful in some cases. However, we should prefer top-down instead of bottom-up in general,since the latter is more difficult to verify.
## *Code*
time complexity O(n)
```cpp
class Solution {
public:
    
    TreeNode* createBST(int start,int end,vector<int> &nums){
        
        if(start > end)return NULL;

        int mid = start + (end - start)/2;
        
        TreeNode* root = new TreeNode(nums[mid]);
        
        root->left = createBST(start,mid-1,nums);
        root->right = createBST(mid+1,end,nums);
        
        return root;
    }
    
    TreeNode* sortedArrayToBST(vector<int>& nums) {
        
        int i = 0 , n = nums.size()-1;
        
        return createBST(i,n,nums);
    }
};
```


