

## *Problem statement*
https://www.geeksforgeeks.org/problems/construct-tree-from-preorder-traversal/1
## *Approach*
First, we should see how preorder traversal is arranged. Pre-order traversal means
first put root node, then pre-order traversal of left subtree and then pre-order traversal of right subtree. In a normal scenario, it’s not possible to detect where left subtree ends and right subtree starts using only pre-order traversal. Since every node has either 2 children or no child, we can surely say that if a node exists then its sibling also exists. So every time when we are computing a subtree, we need to compute its sibling subtree as well.
## *Code*
```c++
struct Node *helper(int n, int pre[],char order[],int *i){
    
    struct Node *newnode=new Node(pre[*i]);;
    newnode->left=newnode->right=NULL;
    
    if(newnode==NULL){
        delete newnode;
        return NULL;
    }
    if(order[*i]=='L'){
        return newnode;
    }
    *i+=1;
    newnode->left=helper(n,pre,order,i);
    *i+=1;
    newnode->right=helper(n,pre,order,i);
    return newnode;
}
struct Node *constructTree(int n, int pre[], char preLN[]) {
    // Code here
    int index = 0;
    return helper(n,pre,preLN,&index);
    
}
```


