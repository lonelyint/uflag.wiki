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
_Variation_: if the same element could be used twice