

## *Problem statement*
https://leetcode.com/problems/convert-sorted-array-to-binary-search-tree/submissions/1695613864/
## *Approach*
If we have to choose an array element to be the root of a balanced BST, which element
should we pick? The root of a balanced BST should be the middle element from the sorted array.We would pick the middle element from the sorted array in each iteration. We then create a node in the tree initialized with this element. After the element is chosen, what is left? Could you identify the sub-problems within the problem?

There are two arrays left – the one on its left and the one on its right. These two arrays are the sub-problems of the original problem, since both of them are sorted. Furthermore, they are subtrees of the current node’s left and right child. The code below creates a balanced BST from the sorted array in O(n) time (n is the number of elements in the array). Compare how similar the code is to a binary search algorithm. Both are
using the divide and conquer methodology.
## *Code*
time complexity O(nlogn)
```cpp
class Solution {
public:
    TreeNode* helper(vector<int>&nums , int left, int right){
        TreeNode* newnode;
        int mid;
        if(left>right){
            return NULL;
        }
        if(left==right){
            newnode=new TreeNode();
            newnode->val=nums[left];
            newnode->left=newnode->right=NULL;
        }else{
            mid=left +(right-left)/2;
            newnode=new TreeNode(nums[mid]);
            newnode->left=helper(nums,left,mid-1);
            newnode->right=helper(nums,mid+1,right);
        }
        return newnode;
    }
    TreeNode* sortedArrayToBST(vector<int>& nums) {
        int n=nums.size();
        return helper(nums,0,n-1);
    }
};
```

