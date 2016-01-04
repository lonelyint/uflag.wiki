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