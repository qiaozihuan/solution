一个不需要缓存栈的做法。

首先如果存在串不是主串的子串显然无解。然后就是要将所有给定模式串分成两条子串关系偏序链。

显然首先按串长排序。考虑子串判定应该只能 $O(n)$，没有优化空间。

一个暴力就是 $f(i,j)$ 表示两序列结尾为 $i,j$ 是否可行，转移只需要考虑下一个串放哪个序列即可，$O(n^3)$。

钦定 $i>j$，那么若存在 $s_{k}\not\sub s_i$，则 $f(i,j<k)=0$。同时，若 $f(i,j)=1$，则 $[j+1,i]$ 成链。

所以你发现真正有用的只有最小的满足 $f(i,j)=1$ 的 $j$ 以及首个包含 $j$ 的 $k$（若存在），对每个 $i$ 维护 $g(i)=j,h(i)=k$ 即可，若 $s_i\sub s_{i+1}$ 则 $g(i+1)\gets g(i)$，否则合法仅当 $s_{g(i)}\sub s_{i+1}\lor s_{h(i)-1}\sub s_{i+1}$ 此时 $g(i+1)\gets i$，否则不合法。

输出方案是简单的，每次从 $f(i)+1$ 到 $i$ 一起放入一段，若某一步使用了 $h(i)-1$ 就 $f(i)\gets h(i)-1$ 即可。

```cpp
const int N=4005;

int n;
string t,s[N];

il bool pd(string &s,string &t){
    for(int i=0,j=0;i<s.size();++i,++j){
        while(j<t.size()&&t[j]!=s[i])++j;
        if(j==t.size())return 0;
    }return 1;
}
int f[N],h[N];

void INIT(){}
void MAIN(){
	read(n,t);
    rep(i,1,n)read(s[i]);
    rep(i,1,n)if(!pd(s[i],t))return put("impossible");
    sort(s+1,s+1+n,[&](string a,string b){return a.size()<b.size();});
    f[1]=h[1]=0;
    rep(i,2,n)
        if(pd(s[i-1],s[i]))f[i]=f[i-1],h[i]=h[i-1],!h[i]&&pd(s[f[i]],s[i])&&(h[i]=i);
        else if(pd(s[f[i-1]],s[i]))f[i]=i-1,h[i]=0;
        else if(h[i-1]&&pd(s[h[i-1]-1],s[i]))f[i]=i-1,f[i-1]=h[i-1]-1,h[i]=0;
        else return put("impossible");
    vec<int> ans[2];
    for(int i=n,dt=0;i;i=f[i],dt^=1)per(j,i,f[i]+1)ans[dt].pub(j);
    println(ans[0].size(),ans[1].size());
    per(i,ans[0].size()-1,0)put(s[ans[0][i]]);
    per(i,ans[1].size()-1,0)put(s[ans[1][i]]);
}
```
