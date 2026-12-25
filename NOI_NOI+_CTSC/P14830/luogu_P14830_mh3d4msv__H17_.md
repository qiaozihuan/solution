## 题目分析

考虑把询问分别考虑。问题变成对于一个串，求位置对称的且相等的串的数量。

根据神秘 Trick：两个串位置对称，那反过来也是在同样位置的；由于他们还一样，那么再这一段位置是恰好相反的。于是把串正反交错的拼起来找回文串就行。需要保证长度是偶数，开头是奇数，前面的和后面的重复串只算一次。

Manacher 可以做到 $O(nq)$。

还有另一种做法，但是我没写。直接扩展比较困难（就是再两个端点统计 border），不妨从两个 border 的中间统计。然后需要求 LCP 和 LCS，可以写后缀数组。

## 代码

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
constexpr int N(1e6+3);
int len,q,f[N<<2];
string t;
int manacher(string&s){
    int n(s.size()),ans(0);
    s+=s;
    for(int i(n),j(1);i<s.size();i++,j+=2)
        s[j]=s[i],s[j-1]='#';
    s+='#';
    for(int i(0),mid(-1),r(0);i<=(n<<1);i++){
        if(mid!=-1&&(mid<<1)-i>=0)
            f[i]=min(f[(mid<<1)-i],r-i);
        else
            f[i]=0;
        while(f[i]+1<=min(i,(n<<1)-i)&&s[i-f[i]-1]==s[i+f[i]+1])
            f[i]++;
        if(i+f[i]>r)
            r=i+f[i],mid=i;
    }
    for(int i(0),val;i<=n;i+=2){
        val=f[i]/2;
        if(i%4==2)
            ans+=(val+1)/2;
        else
            ans+=(val)/2;
    }
    return ans;
}
int calc(string s_base){
    static string s;
    int n(s_base.size());
    s.clear();
    s_base='@'+s_base;
    for(int i(1),j(n);i<=n;i++,j--)
        s+=s_base[i],s+=s_base[j];
    return manacher(s);
}
string program(){
    cin.tie(nullptr)->ios::sync_with_stdio(0);
    cin>>len>>q>>t;
    t='@'+t;
    for(int k;q;q--){
        cin>>k;
        println("{}",calc(k<=len+1?t.substr(1,k-1):t.substr(k-len,len)));
    }
    return"H17";
}
string H17(program());
signed main(){
    return 0;
}
```
