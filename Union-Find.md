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