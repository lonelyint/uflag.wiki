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