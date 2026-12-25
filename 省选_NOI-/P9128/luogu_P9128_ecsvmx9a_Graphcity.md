根据经典结论，$T=0$ 时答案就是 dfs 一遍，$T=1$ 时 dfs 经过的最后一条链可以不用遍历。所以第一问的答案为 $2(n-1)-[T=1]\times \max_i dep_i$。

设 $f_x,g_x$ 分别为第一问 / 第二问中，零时刻刚好在 $x$，遍历完 $x$ 的整棵子树的最小代价。对于 $f_x$，设 $x$ 的儿子分别为 $p_{1\cdots k}$，我们需要确定一个儿子的遍历顺序使得代价最小化。

代价等于 $\sum_{i=1}^kf_{p_i}+sum_{p_i}+\sum_{i=1}^k 2\times sum_{p_i}\sum_{j=1}^{i-1}siz_{p_j}$。前面一个和式是定值，可以直接计算。后面一个和式中，发现是 $siz$ 的前缀和乘上单点 $sum$ 的形式。根据经典贪心结论，只需要将 $\dfrac{sum_i}{siz_i}$ 从大往小排序即可。

接下来是第二问。在原有贡献的基础上，我们需要将一个有着最长链的儿子推到最后一处。这个很简单，只需要考虑变化量即可。时间复杂度 $O(n\log n)$。

```cpp
#include<bits/stdc++.h>
#define ll long long
#define For(i,a,b) for(int i=(a);i<=(b);++i)
#define Rof(i,a,b) for(int i=(a);i>=(b);--i)
using namespace std;
const int Maxn=2e5;
const ll inf=LONG_LONG_MAX;

inline int read()
{
    int x=0,f=1;
    char ch=getchar();
    while(ch<'0' || ch>'9')
    {
        if(ch=='-') f=-1;
        ch=getchar();
    }
    while(ch>='0' && ch<='9')
    {
        x=x*10+ch-'0';
        ch=getchar();
    }
    return x*f;
}

int n,OP,siz[Maxn+5],maxd[Maxn+5];
ll f[Maxn+5],g[Maxn+5],val[Maxn+5],sum[Maxn+5];
vector<int> v[Maxn+5];

inline void dfs0(int x)
{
    siz[x]=1,sum[x]=val[x],maxd[x]=1;
    for(auto y:v[x])
    {
        dfs0(y),siz[x]+=siz[y],sum[x]+=sum[y];
        maxd[x]=max(maxd[x],maxd[y]+1);
    }
}
inline void dfs1(int x)
{
    sort(v[x].begin(),v[x].end(),[&](int a,int b){return sum[a]*siz[b]>sum[b]*siz[a];});
    for(auto y:v[x]) dfs1(y),f[x]+=f[y]+sum[y];
    ll s=0; for(auto y:v[x]) f[x]+=sum[y]*s,s+=(siz[y]*2);
}
inline void dfs2(int x)
{
    if(!v[x].empty()) g[x]=inf; else g[x]=0;
    reverse(v[x].begin(),v[x].end()); ll s=0,all=0;
    for(auto y:v[x]) dfs2(y);
    for(auto y:v[x])
    {
        if(maxd[y]+1==maxd[x])
            g[x]=min(g[x],f[x]-f[y]+g[y]-s*(siz[y]*2)+all*2*sum[y]);
        s+=sum[y],all+=siz[y];
    }
}

int main()
{
    n=read(),OP=read();
    For(i,2,n) v[read()].push_back(i),val[i]=read();
    dfs0(1),dfs1(1),dfs2(1);
    if(OP==0) cout<<(n-1)*2<<' '<<f[1]<<endl;
    else cout<<(n-1)*2-(maxd[1]-1)<<' '<<g[1]<<endl;
    return 0;
}
```
