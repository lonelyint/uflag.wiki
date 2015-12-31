###### Graph Valid Tree
```java
public boolean validTree(int n, int[][] edges) {
    int[] wk = new int[n];
    for(int i=0;i<n;i++){ wk[i] = i; }
    for(int[] edge : edges){
        int a = edge[0], b=edge[1];
        int aa = find(wk, a), bb = find(wk, b);
        if(aa==bb) return false;
        wk[aa] = bb;
    }
    
    //check if there is more than one root
    int cnt=0;
    for(int i=0;i<n;i++){
        if(wk[i]==i) cnt++;
    }
    return cnt==1;
} 

private int find(int[] wk, int k){
    int kk = k;
    while(kk!=wk[kk]) { kk = wk[kk]; }
    return kk;
}
```
###### Group Contacts
```java
class Contact {
    String name;
    List<String> emails;
    Contact(String name, List<String> emails) { this.name = name; this.emails = emails; }
    public String toString(){
        return name;
    }
}

public class GroupContacts {
    //group by each email, union all contacts having the same contact
    public List<List<Contact>> group(Contact[] contacts) {
        List<List<Contact>> rlt = new ArrayList<>();
        int n = contacts.length;
        int[] wk = new int[n];
        for(int i=0;i<n;i++){ wk[i] = i; }
        HashMap<String, List<Integer>> hm = new HashMap<>();
        for(int i=0;i<n;i++){
            Contact c = contacts[i];
            List<String> e = c.emails;
            for(String s : e){
                if(hm.containsKey(s)){ hm.get(s).add(i); } 
                else{
                    List<Integer> ls = new ArrayList<>();
                    ls.add(i);
                    hm.put(s, ls);
                }
            }
        }
        
        for(String s : hm.keySet()){
            List<Integer> ln = hm.get(s);
            if(ln.size()>1){
                for(int i=1;i<ln.size();i++){
                    int a = find(wk, ln.get(i-1)), b = find(wk, ln.get(i));
                    wk[a] = b;
                }
            }
        }
        
        HashMap<Integer, List<Contact>> gp = new HashMap<>();
        for(int i=0;i<n;i++){
            int ii = find(wk, i);
            if(gp.containsKey(ii)){ gp.get(ii).add(contacts[i]);} 
            else{
                List<Contact> ls = new ArrayList<>();
                ls.add(contacts[i]);
                gp.put(ii, ls);
            }
        }
        
        for(int i : gp.keySet()){
            rlt.add(gp.get(i));
        }
        return rlt;
    } 
    
    private int find(int[] wk, int k){
        int kk = k;
        while(kk!=wk[kk]) { kk = wk[kk]; }
        return kk;
    }
}
```