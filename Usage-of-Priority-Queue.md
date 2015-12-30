###### Merge K sorted list into one sorted list
###### Meeting Room II
```java
public int minMeetingRooms(Interval[] intervals) {
    Arrays.sort(intervals, new Comparator<Interval>(){
       public int compare(Interval v1, Interval v2){
           return v1.start!=v2.start?v1.start-v2.start:v1.end-v2.end;
       } 
    });
    
    PriorityQueue<Integer> pq = new PriorityQueue<>();
    for(int i=0;i<intervals.length;i++){
        pq.offer(intervals[i].end);
    }
    
    int rms=0;
    for(Interval v : intervals){
        if(v.start < pq.peek()) rms++;
        else pq.poll();
    }
    
    return rms;
}
```