###### Trick to access the distinct element from sorted array with duplicates
`1,1,2,2,3,3,4,4,4,4,4,6,6,6 ...`
`for(int i=0;i<arr.length;i++) { if(i==0 || arr[i]!=arr[i-1]) ...`