题意：有 $m$ 个集合 $A_i$ 满足 $A_i\sube[1,n]\cap\Z$。构造序列 $\{a_i\}_{i=1}^m$ 使：

- 对任意 $k=1,2,\dots,m$，$a_k\in A_k$；
- 对任意 $k=1,2,\dots,n$，

$$
\sum_{i=1}^m[a_i=k]\le P_k=\lceil\sum_{i=1}^m\frac{[k\in A_i]}{|A_i|}\rceil
$$

或报告无解。$n\le 10^3$，$m\le 100$，$|A_i|\le 19$。

网络流基础练习题。考虑建立网络，其中每个 $1$ 到 $n$ 的数对应一个点，每个集合 $A_i$ 对应一个点，还有一个超级源点和一个超级汇点。

按如下方式连边：

- 超级源点向每个集合连边，边权 $1$。
- 每个集合向集合中的数连边，边权 $1$。
- 每个数向超级汇点连边，边权 $P_k$。

考虑一条增广路的含义：从源点到集合 $A_i$ 到数 $j$ 再到汇点，代表选择 $a_i=j$。源点到集合的边权为 $1$，保证了每个集合只能选一个数；数到汇点的边权为 $P_k$，保证了一个数不会超过限制的出现次数。

因此这图的最大流就刻画了 $\{a_i\}$：如果最大流的值 $<m$ 则无解，否则所有最终被增广的边 $A_i\to j$ 就表示了所有 $a_i=j$。

这图的点数是 $|V|=n+m+2$，边数是 $|E|=n+m+\sum_{i=1}^m|A_i|$，使用 Dinic 算法，时间复杂度不超过 $O(|V|^2|E|)$。由于 $n\le 10^3$，$m\le 100$，$|A_i|\le 19$，因此 $(n+m+2)^2(n+m+\sum|A_i|)\le 3.65\times 10^9$，实际根本跑不满，可以通过。

不过这个时间复杂度可以分析得更优——我们有结论：在**单位容量**（即所有边权为 $1$）的网络上，Dinic 算法的时间复杂度为 $O(|E|\min\{|E|^{1/2},|V|^{2/3}\})$。证明参见 [OI-wiki](https://oi-wiki.org/graph/flow/max-flow/#%E7%89%B9%E6%AE%8A%E6%83%85%E5%BD%A2%E4%B8%8B%E7%9A%84%E6%97%B6%E9%97%B4%E5%A4%8D%E6%9D%82%E5%BA%A6%E5%88%86%E6%9E%90)。

考虑将边权为 $w$ 的边拆成 $w$ 条边权为 $1$ 的边。现在 $|V|=n+m+2$，$|E|$ 是所有原图中的边的边权和，即

$$
\begin{aligned}
|E|&=m+\sum_{i=1}^m|A_i|+\sum_{k=1}^n P_k \\
&=m+\sum_{i=1}^m|A_i|+\sum_{k=1}^n \lceil\sum_{i=1}^m\frac{[k\in A_i]}{|A_i|}\rceil \\
&\le m+\sum_{i=1}^m|A_i|+\sum_{k=1}^n(1+\sum_{i=1}^m\frac{[k\in A_i]}{|A_i|}) \\
&=m+n+\sum_{i=1}^m|A_i|+\sum_{i=1}^m\sum_{k=1}^n\frac{[k\in A_i]}{|A_i|} \\
&=m+n+\sum_{i=1}^m|A_i|+\sum_{i=1}^m 1 \\
&=2m+n+\sum_{i=1}^m|A_i|\le 3100
\end{aligned}
$$

发现 $|E|\min\{|E|^{1/2},|V|^{2/3}\}\le 4\times 10^5$，看来 Dinic 跑的飞快。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define N 20004
#define M 100004
namespace maxflow{
    int head[N],nxt[M],to[M];ll w[M];int cnt;
    inline void addedge(int u,int v,ll W){
        ++cnt;
        nxt[cnt]=head[u];to[cnt]=v;w[cnt]=W;
        head[u]=cnt;
    }
    int n,m,s,t,dep[N],cur[N];
    inline void init(int _n,int _m,int _s,int _t){
        n=_n,m=_m,s=_s,t=_t,cnt=1;
        for(int i=1;i<=n;++i)head[i]=0;
    }
    int q[N],ql,qr;
    bool vis[N];
    bool bfs(){
        int f;
        for(int i=1;i<=n;++i)vis[i]=dep[i]=0;
        ql=1,qr=0;
        q[++qr]=s,vis[s]=1;
        while(ql<=qr){
            f=q[ql++];
            if(f==t)return 1;
            for(int i=head[f];i;i=nxt[i])if(w[i]>0&&!vis[to[i]]){
                vis[to[i]]=1;
                q[++qr]=to[i];
                dep[to[i]]=dep[f]+1;
            }
        }
        return 0;
    }
    ll dfs(int p,ll flow){
        if(p==t)return flow;
        ll res=0,k;
        for(int i=cur[p];i;i=nxt[i])if(w[i]>0&&dep[to[i]]==dep[p]+1){
            cur[p]=i;
            k=dfs(to[i],min(flow,w[i]));
            if(k)flow-=k,res+=k,w[i]-=k,w[i^1]+=k;
            if(flow==0)break;
        }
        return res;
    }
    inline ll clinic(){
        ll max_flow=0;
        while(bfs()){
            for(int i=1;i<=n;++i)cur[i]=head[i];
            max_flow+=dfs(s,0x3f3f3f3f3f3f3f3fLL);
        }
        return max_flow;
    }
    inline void addflow(int u,int v,ll w){addedge(u,v,w),addedge(v,u,0);}
}
using maxflow::init;
using maxflow::clinic;
using maxflow::addflow;
int n,m,cnt,u[1909],v[1909],c[1009],t,ans[109];
double s[1009];
int main(){
    scanf("%d%d",&n,&m);
    init(n+m+2,0,n+1,n+2);
    cnt=n+2;
    for(int i=1,k;i<=m;++i){
        scanf("%d",&k);
        for(int j=1,x;j<=k;++j){
            scanf("%d",&x);
            ++t;u[t]=i,v[t]=x,c[t]=maxflow::cnt+1;
            addflow(n+2+i,x,1),s[x]+=1./k;
        }
    }
    for(int i=1;i<=m;++i)addflow(n+1,n+2+i,1);
    for(int i=1;i<=n;++i)addflow(i,n+2,ceil(s[i]-1e-9));
    if(clinic()<m)return puts("-1"),0;
    for(int i=1;i<=t;++i)if(maxflow::w[c[i]]==0)ans[u[i]]=v[i];
    for(int i=1;i<=m;++i)printf("%d\n",ans[i]);
    return 0;
}
```
