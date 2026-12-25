设：$f_S$ 表示选取独立集为 $S$ 的概率（乱序）。

我们先将不是独立集的集合判断出来，并顺便求出每个独立集还可以选多少点，因为不能加进来的总是不影响概率。

考虑在集合 $S$ 中加入一个点 $x$ 得到 $T$，$T=S\cup{x}$。记 $S$ 还可以加入 $n$ 个点。显然，$x$ 恰好在此刻被加入的概率为 $\frac{1}{n}$。

```cpp
#include<bits/stdc++.h>
#define bcp(x) __builtin_popcount(x)
using namespace std;
using ll=long long;
const int N=20,P=998244353;
inline int add(int x,int y){return x+y>=P?x+y-P:x+y;}
inline int dlt(int x,int y){return x-y<0?x-y+P:x-y;}
ll fp(ll a,ll b=P-2){ll ans=1;for(;b;b>>=1,a=a*a%P)if(b&1)ans=ans*a%P;return ans;}
int g[N],lim[1<<N],cnt[1<<N];
ll f[1<<N];
int n,m,mx;
int main(){
    int u,v,w,x,y,z;
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0);
    cin>>n>>m;
    for(int i=1;i<=m;++i)cin>>u>>v,--u,--v,g[u]|=1<<v,g[v]|=1<<u;
    for(int s=0;s<1<<n;++s)
        for(int i=0;i<n;++i)
            if(s&(1<<i))
                if(g[i]&s)lim[s]=-1;
                else if(g[i]!=-1)lim[s]|=g[i];
    for(int s=0;s<1<<n;++s)
        if(lim[s]!=-1){
            mx=max(mx,bcp(s));
            for(int i=0;i<n;++i)
                if(!(s&(1<<i))&&!(s&g[i]))++cnt[s];
            cnt[s]=fp(cnt[s]);
        }
    f[0]=1;
    for(int s=1;s<1<<n;++s)if(lim[s]!=-1)
        for(int i=0;i<n;++i)if(s&(1<<i)){
            int t=s^(1<<i);
            f[s]=add(f[s],f[t]*cnt[t]%P);
        }
    int ans=0;
    for(int s=0;s<1<<n;++s)
        if(bcp(s)==mx&&lim[s]!=-1)
            ans=add(ans,f[s]);
    printf("%d\n",ans);
    return 0;
}
```
