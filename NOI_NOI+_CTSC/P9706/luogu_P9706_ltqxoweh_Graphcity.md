非常好题目，使我的 Bitaro 旋转。

假设环上有 $m$ 个点，人为地规定一个起点。设从起点开始环上的点依次为 $h_{1\cdots m}$。分三类情况讨论：

- **$x,y$ 在删除环后的同一个树中**

尝试枚举 $LCA(x,y)=a$，此时要求 $a\to y$ 之间的边数 $\ge k$。

我们设 $f_{x,i},g_{x,i}$ 为 $x$ 的子树中到 $x$ 的最短路径边数 $=i$ 时的点数 / 长度之和。（如果边数 $>k$，则统计到 $f_{x,k}/g_{x,k}$ 中）如果 $x$ 在 $a$ 的儿子 $i$ 的子树中，那么 $a$ 的另一个儿子 $j$ 造成的贡献就是
$$
(dep_x-dep_a)(g_{j,k}+g_{j,k-1}\times val_j)
$$
其中 $val_x$ 为边 $x\to fa_x$ 的边权。注意到贡献式可以拆成 $k\times dep_x+b$ 的形式，对于每个 $x$ 可以维护对应的 $k_x$ 和 $b_x$，需要支持 $k,b$ 的子树加，树上前缀和即可。

时间复杂度 $O(n)$。

- **$x\to y$ 的最短路径不经过边 $h_m\to h_1$**

假设 $x$ 在 $h_i$ 的子树中，考虑 $h_j\ (j>i)$ 对 $x$ 的贡献。设 $sum_i$ 为 $h_1\to h_i$ 的路径长度，此时的贡献式为：
$$
(dep_x-sum_i+sum_j)g_{j,k}
$$
同样的，还是维护成 $k\times (dep_x-sum_i)+b$ 的形式。对于 $j$，能够贡献的点是环上的一段前缀。差分一下就可以解决了。

时间复杂度 $O(n)$。

- **$x\to y$ 的最短路径经过边 $h_m\to h_1$**

设 $num_i$ 为 $h_i\to h_1$ 的路径长度，考虑 $h_j(j<i)$ 对 $x$ 的贡献：
$$
(dep_x+num_i+sum_j)g_{j,k}
$$
跟之前两类情况一样，简单维护一下即可。时间复杂度 $O(n)$。

```cpp
#include<bits/stdc++.h>
#define ll long long
#define For(i,a,b) for(int i=(a);i<=(b);++i)
#define Rof(i,a,b) for(int i=(a);i>=(b);--i)
using namespace std;
const int Maxn=1e6;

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

int n,K,chk[Maxn+5],h[Maxn+5],s;
int f[Maxn+5][11],siz[Maxn+5];
ll g[Maxn+5][11],ans[Maxn+5],val[Maxn+5];
ll K1[Maxn+5],B1[Maxn+5],dis[Maxn+5],num[Maxn+5];
ll K2[Maxn+5],B2[Maxn+5];
vector<pair<int,int>> v[Maxn+5],w[Maxn+5];

inline void Topo()
{
    static int deg[Maxn+5]; queue<int> q;
    For(i,1,n) deg[i]=w[i].size();
    For(i,1,n) if(!deg[i]) q.push(i);
    while(!q.empty())
    {
        int x=q.front(); q.pop();
        for(auto [y,z]:v[x]) if(--deg[y]==0) q.push(y);
    }
    For(i,1,n) if(deg[i])
    {
        for(int j=i;!chk[j];j=v[j].front().first) h[++s]=j,chk[j]=1;
        break;
    }
}
inline void dfs(int x)
{
    f[x][0]=siz[x]=1; ll s1=0,s2=0;
    for(auto [y,z]:w[x]) if(!chk[y])
    {
        dis[y]=dis[x]+z,dfs(y),siz[x]+=siz[y];
        For(i,0,K) f[x][min(K,i+1)]+=f[y][i];
        For(i,0,K) g[x][min(K,i+1)]+=g[y][i]+1ll*f[y][i]*z;
    }
    for(auto [y,z]:w[x]) if(!chk[y])
    {
        ll res=g[x][K]-((g[y][K]+g[y][K-1])+1ll*(f[y][K]+f[y][K-1])*z);
        K1[y]+=res,B1[y]-=res*dis[x];
    }
}
inline void dfs1(int x)
{
    ans[x]=1ll*dis[x]*K1[x]+B1[x];
    for(auto [y,z]:w[x]) if(!chk[y]) K1[y]+=K1[x],B1[y]+=B1[x],dfs1(y);
}
inline void dfs2(int x)
{
    ans[x]+=1ll*(dis[x]-val[x])*K1[x]+B1[x];
    for(auto [y,z]:w[x]) if(!chk[y])
        K1[y]=K1[x],B1[y]=B1[x],val[y]=val[x],dfs2(y);
}
inline void dfs3(int x)
{
    ans[x]+=1ll*(dis[x]+num[x])*K2[x]+B2[x];
    for(auto [y,z]:w[x]) if(!chk[y])
        K2[y]=K2[x],B2[y]=B2[x],num[y]=num[x],dfs3(y);
}
inline void Work1()
{
    memset(K1,0,sizeof(K1)),memset(B1,0,sizeof(B1));
    For(id,1,s-1) {int x=h[id]; val[h[id+1]]=v[x].front().second;}
    For(id,1,s) val[h[id]]+=val[h[id-1]];
    For(id,1,s-1)
    {
        int x=h[id],y=h[id+1];
        K1[x]=g[y][K],B1[x]=1ll*val[y]*g[y][K];
    }
    Rof(id,s,1) {int x=h[id],y=h[id+1]; K1[x]+=K1[y],B1[x]+=B1[y];}
    For(id,1,s) dfs2(h[id]);
}
inline void Work2()
{
    memset(K1,0,sizeof(K1)),memset(B1,0,sizeof(B1));
    Rof(id,s,1) {int x=h[id]; num[x]=v[x].front().second;}
    Rof(id,s,1) num[h[id]]+=num[h[id+1]];
    For(id,1,s) {int x=h[id]; K1[x]=g[x][K],B1[x]=1ll*g[x][K]*val[x];}
    For(id,1,s) {int x=h[id],y=h[id-1]; K1[x]+=K1[y],B1[x]+=B1[y];}
    For(id,2,s) {int x=h[id],y=h[id-1]; K2[x]=K1[y],B2[x]=B1[y];}
    For(id,1,s) dfs3(h[id]);
}

int main()
{
    n=read(),K=read();
    For(i,1,n)
    {
        int a=read(),b=read(),c=read();
        v[a].emplace_back(b,c),w[b].emplace_back(a,c);
    }
    Topo(); For(i,1,s) dfs(h[i]),dfs1(h[i]);
    Work1(),Work2();
    For(i,1,n) printf("%lld\n",ans[i]);
    return 0;
}
```
