

## *Problem statement*
https://leetcode.com/problems/balance-a-binary-search-tree/description/
## *Approach*
https://chatgpt.com/share/6873ede3-97c4-8011-a208-7ad056ea121b
## *Code*
```cpp
class Solution {
    
public:
    
    void rightrot(TreeNode*par,TreeNode*node){
        TreeNode*tmp=node->left;
        node->left=tmp->right;
        tmp->right=node;
        par->right=tmp;
    }

    void leftrot(TreeNode*par,TreeNode*node){
        TreeNode*tmp=node->right;
        node->right=tmp->left;
        tmp->left=node;
        par->right=tmp;
    }

    void rotate(TreeNode*head,int count){

        TreeNode *cur=head;
        for(int i=0;i<count;i++){
            TreeNode*tmp=cur->right;
            leftrot(cur,tmp);
            cur=cur->right;
        }
    }

    
    TreeNode* balanceBST(TreeNode* root) {

        if(!root) return NULL;

        TreeNode* head=new TreeNode(0);

        head->right=root;

        TreeNode*cur=head;

        while(cur->right){
            if(cur->right->left) rightrot(cur,cur->right);
            else{
                cur=cur->right;
            }
        }

        int count=0;

        cur=head->right;

        while(cur){
            count++;
            cur=cur->right;
        }

        int m=pow(2,floor(log2(count+1)))-1;

        rotate(head,count-m);

        while(m>1){
            m/=2;
            rotate(head,m);
        }

        cur=head->right;

        delete(head);

        return cur;

        

        
    }
};
```

