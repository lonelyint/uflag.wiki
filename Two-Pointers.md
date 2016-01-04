###### Types of two pointers
`fast & slow` and `head & tail`

`one` for each array
###### Min. Size of Subarray
```java
public int minSubArrayLen(int s, int[] nums) {
    //two pointers - slow and fast
    int p1=0,p2=0,t=0;
    int rlt=Integer.MAX_VALUE;
    while(p2<nums.length){
        t+=nums[p2];
        if(t>=s){
            while(t>=s){ t -= nums[p1++]; }
            rlt = Math.min(rlt, p2-p1+2);
        }
        p2++;
    }
    return p1==0? 0:rlt;
}
```
###### Merge Sorted Array
```java
public void merge(int[] nums1, int m, int[] nums2, int n) {
    int curr = m+n-1;
    int i=m-1;
    int j=n-1;
    while(i>=0 && j>=0){
        if(nums1[i]>nums2[j]){ nums1[curr--] = nums1[i--]; }
        else { nums1[curr--] = nums2[j--]; }
    }
    if(i<0) while(j>=0) { nums1[curr--] = nums2[j--]; }
}
```