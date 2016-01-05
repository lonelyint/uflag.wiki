1. Combine two sorted arrays and remove duplicates
1. Check whether a given graph is Bipartite or not  
http://www.geeksforgeeks.org/bipartite-graph/
1. Maximum Product Subarray
1. [LC] Search for a range
1. Find the size of longest palindrome **subset** of an array
1. [LC] Combination Sum
1. Check if two Binary Tree identical  
```c
bool tree_compare (const node* t1, const node* t2)
{
  // Same node check - also handles both NULL case
  if (t1 == t2)  return true;

  // Gone past leaf on one side check
  if ((t1 == NULL) || (t2 == NULL))  return false;

  // Do data checks and recursion of tree
  return ((t1->data == t2->data) && tree_compare (t1->left,  t2->left )
                                 && tree_compare (t1->right, t2->right));
}
```  
1. Isomorphic String
1. [LC 254] 整数分解全部解。n=12, return 12*1, 6*2, 4*3, 3*2*2  
Pass upper bound during the recursion
1. Nested integer weighted sum. `{1,{4,5},{3,{8,9}}}` return `1*3+4*2+5*2+3*2+8*1+9*1`
1. Design data structure, with `add(e), remove(e), removeRandom(e)` in o(1) time  
Hashmap + ArrayList
1. Design a stack with find middle operation (GfG)  
http://www.geeksforgeeks.org/design-a-stack-with-find-middle-operation/  
Use double linked list for stack implementation, while maintain a pointer pointing to the mid node.
1. Given a tournament tree, find the 2nd smallest element
1. File class iterator
1. Shuffle cards in place
1. Return the smallest char. that is strictly larger than the search character,  e.g. `[c,f,h,j,p], a => c`
1. [LC] Max. number of points in a line
1. Undirected graph, two nodes s and t, determine if the distance between s and t <= 3. (distance = shortest path between s and t)
1. Java blocking queue
1. Mirror a Tree
1. [LC] K nearest points
1. [LC] Text Justification
1. [LC] Pow(x, n)
1. BST with parent pointer, find lowest common ancestor
1. Flatten the linked list (the node could have up/down arrows)
1. [LC] Array product without itself
1. Rolling hashing
1. Tree level order traversal
1. Web-based hangman design
1. Roman to Integer
1. Count and Say
1. Integer to English
1. Write through and write back cache
1. Sorted array, find the number of duplicate elements (given element)
1. Word Distance I II III
1. Binary Tree serialization and de-serialization