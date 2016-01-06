###### Some Tricks
`while(start < end)` or `while(start <= end)`

`start=mid` or `start=mid+1` (lower bound)

`end=mid` or `end=mid-1` (upper bound)

`mid=s+(e-s)/2` or `mid=s+(e-s)/2+1` or `mid=s+(e-s+1)/2`
###### Square Root
```java
public int mySqrt(int x) {
    int s = 0, e = x;
    while(s<e){
        int mid = s+(e-s)/2+1;
        if(mid < x/mid) s= mid;
        else if(mid > x/mid) e = mid-1;
        else return mid;
    }
    return s;
}
```
###### Search in Rotated Array
```java
 public int search(int[] nums, int target) {
    int s = 0, e = nums.length-1;
    while(s <= e){
        int mid = (s+e)/2;
        if(target == nums[mid]) return mid;
        if(nums[mid] > nums[e]){
            if(target<nums[mid] && target >= nums[s]) {
                e = mid-1;
            } else{
                s = mid+1;
            }
        } else {
            if (target>nums[mid] && target <= nums[e]){
                s = mid+1;    
            } else {
                e = mid-1;
            }
        }
    }
    return -1;
}
```
###### Search in Rotated Array (Dup. elements)
```java
public boolean search(int[] nums, int target) {
    int s = 0, e = nums.length-1;
    while(s <= e){
        while(s<=e && nums[s]==nums[e]) s++; //remove the dup.
        int mid = (s+e)/2;
        if(target == nums[mid]) return true;
        if(nums[mid] > nums[e]){
            if(target<nums[mid] && target >= nums[s]) {
                e = mid-1;
            } else{
                s = mid+1;
            }
        } else {
            if (target>nums[mid] && target <= nums[e]){
                s = mid+1;    
            } else {
                e = mid-1;
            }
        }
    }
    return false;
}
```
###### Find min. in Roated Array
```java
public int findMin(int[] nums) {
    int s = 0, e = nums.length-1;
    while(s<e){
        int mid = s+(e-s)/2;
        if(nums[mid] > nums[e]) s= mid+1;
        else e = mid;
    }
    return nums[e];
}
```
###### Search for Range
```java
public int[] searchRange(int[] nums, int target) {
    int upper=0, lower=0;
    int s=0,e=nums.length-1;
    while(s<e){
        int mid = s+(e-s)/2;
        if(nums[mid] < target) s=mid+1;
        else e = mid;
    }
    if(nums[s] != target) return new int[]{-1, -1};
    lower = s;
    
    s=0;
    e=nums.length-1;
    while(s<e){
        int mid = s+(e-s+1)/2;
        if(nums[mid] > target) e=mid-1;
        else s = mid;
    }
    if(nums[s] != target) return new int[]{-1, -1};
    upper = s;
    
    return new int[]{lower, upper};
}
```