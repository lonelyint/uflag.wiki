## 2-Sum
Hashmap
```java
public int[] twoSum(int[] nums, int target) {
    HashMap<Integer, Integer> hm = new HashMap<>();
    int[] rlt = new int[2];
    for(int i=0;i<nums.length;i++){
        int left = target-nums[i];
        if(!hm.containsKey(left)){
            hm.put(nums[i], i+1);
        } else {
            rlt[0] = hm.get(left);
            rlt[1] = i+1;
            return rlt;
        }
    }
    return rlt;
}
```
_**Variation 1**_: The same element could be used twice
```java
public int[] twoSum_v1(int[] nums, int target) {
    HashMap<Integer, Integer> hm = new HashMap<>();
    int[] rlt = new int[2];
    for(int i=0;i<nums.length;i++){
        hm.put(nums[i], i+1); //add to hashmap first
        int left = target-nums[i];
        if(hm.containsKey(left)){
            rlt[0] = hm.get(left);
            rlt[1] = i+1;
            return rlt;
        }
    }
    return rlt;
}
```
_**Variation 2**_: Input array is sorted
```java
public int[] twoSum(int[] numbers, int target) {
    int[] rlt = new int[2];
    int start = 0, end = numbers.length-1;
    while(start < end){
        int trial = numbers[start] + numbers[end];
        if(trial < target) start++;
        else if(trial > target) end--;
        else {
            rlt[0] = start+1;
            rlt[1] = end+1;
            return rlt;
        }
    }
    return rlt;
}
```
## 3-Sum
######two pointers

How to handle the duplicate element like `...,1,1,1,...`?
+ Let i/head/tail be the first element encountered, perform check, then move to the next different element. 
+ It is not right to move the last one of the dup. elements
```java
public List<List<Integer>> threeSum(int[] nums) {
    List<List<Integer>> rlt = new ArrayList<>();
    if(nums.length < 3) return rlt;
    Arrays.sort(nums);
    for(int i=0;i<nums.length-2;i++){
        if(i==0 || nums[i]!=nums[i-1]){
            int target = -nums[i];
            int head = i+1, tail = nums.length-1;
            while(head < tail){
                if(nums[head]+nums[tail] < target) {
                    while(head<tail && nums[head+1] == nums[head]) head++;
                    head++;
                } else if(nums[head]+nums[tail] > target) {
                    while(head<tail && nums[tail-1] == nums[tail]) tail--;
                    tail--;
                } else {
                    List<Integer> ar = new ArrayList<>();
                    ar.add(nums[i]);
                    ar.add(nums[head]);
                    ar.add(nums[tail]);
                    rlt.add(ar);
                    while(head<tail && nums[head+1] == nums[head]) head++;
                    head++;
                    while(head<tail && nums[tail-1] == nums[tail]) tail--;
                    tail--;
                }
            }
        }
    }
    return rlt;
}
```