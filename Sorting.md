###### Find kth element in an unsorted array
```java
public int findKthLargest(int[] nums, int k) {
    return helper(nums, k, 0, nums.length-1);
}

private int helper(int[] nums, int k, int s, int e){
    int j=s, v=nums[s];
    swap(nums, s, e);
    for(int i=s;i<e;i++){
        if(nums[i]>v) {
            swap(nums, j, i);
            j++;
        }
    }

    if(j-s+1==k) return nums[e]; 
    else if(j-s+1>k) return helper(nums, k, s, j-1);
    else return helper(nums, k-(j-s+1), j, e-1);
}
```