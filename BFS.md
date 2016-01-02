###### Word Ladder
```java
//this class is used to store the number of steps so far
class LadderNode{
    String word;
    int steps;
    public LadderNode(String s, int i) { word = s; steps=i; }
}

public class Solution {
    public int ladderLength(String beginWord, String endWord, Set<String> wordList) {
        Queue<LadderNode> q = new LinkedList<>();
        Set<String> hs = new HashSet<>(wordList);
        hs.add(endWord);

        q.offer(new LadderNode(beginWord, 1));
        while(!q.isEmpty()){
            LadderNode ln = q.poll();
            String s = ln.word;
            if(s.equals(endWord)) return ln.steps;
            char[] sarr = s.toCharArray();
            for(int i=0;i<s.length();i++){
                char ctmp = sarr[i];
                for(char c='a';c<='z';c++){
                    if(c!=ctmp){
                        sarr[i] = c;
                        String ns=new String(sarr);
                        if(hs.contains(ns)) {
                            q.offer(new LadderNode(ns, ln.steps+1));
                            hs.remove(ns); //need to remove after adding to queue
                        }
                    }
                    sarr[i] = ctmp; //remember to set it back
                }
            }
        }
        return 0;
    }
}
```