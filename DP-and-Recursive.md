**[Very good blog about DP](http://www.cppblog.com/menjitianya/archive/2015/10/23/212084.html)**
##### Regular Expression Matching
```java
//recursive
public boolean isMatch(String s, String p) {
    if(p.equals("")) return s.equals("") ? true : false;
    
    if(p.length() > 1 && p.charAt(1)=='*') return 
        isMatch(s, p.substring(2)) ||
        s.length()>0 && ((p.charAt(0)=='.'||s.charAt(0)==p.charAt(0)) && isMatch(s.substring(1), p));
    else
        return s.length()>0 && (p.charAt(0)=='.'||s.charAt(0)==p.charAt(0)) && isMatch(s.substring(1), p.substring(1));
}
```
```java
//DP
//Same logic, but use array to store intermediate results.
```