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