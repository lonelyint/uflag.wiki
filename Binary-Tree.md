### Summary
Usually there are two approaches to solve binary tree problems - `top-down` and `bottom-up`.
### Max Sum
###### Find the sub-tree with max sum
```java
//max should be passed by reference
//max[0] here is to hack
public int sol(TreeNdoe tn){
    int[] max = new int[1];
    helper(tn, max);
    return max[0]; 
}

private int helper(TreeNode tn, int[] max){
    int left = helper(tn.left, max);
    int right = helper(tn.right, max);
    int total = left + right;
    max[0] = Math.max(max[0], total);
    return total;
}
```

* Find the path from root to leaf with max sum
* Find any path with max sum  
### Others
* Lowest Common Ancestor with parent pointer