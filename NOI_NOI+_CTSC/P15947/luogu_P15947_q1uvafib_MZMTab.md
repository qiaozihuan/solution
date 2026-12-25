$\gdef \dist{\operatorname{dist}}\gdef \rt{\mathrm{rt}} \gdef\dep{\mathrm{dep}}$

$4 \times 10 ^5$ 真的是给 $\mathcal O(n \log ^2 n)$ 的过的吗？

这是一篇 $\mathcal O (n \log n)$ 的题解。

前置知识：[点分治](https://www.luogu.com.cn/problem/P3806)

先转化一下题意：给定一棵无根树，每个点有一个权值 $T_i$。对于每个点 $x$ 求满足以下条件的简单路径路径 $x \to t$ 的数量：

1. $x \to t$ 的距离小于等于 $D$；
2. 路径上存在一点 $u$ 满足 $\dist(u,x) \ge T_u$，其中 $\dist$ 表示树上两点之间的距离，即两点之间的简单路径的边的数量。

看到树上距离，还是路径统计，不难想到点分治。现在我们记分治中心为 $\rt$。令 $\dep_{u}$ 为 $u$ 到 $\rt$ 的距离。

特判掉 $\dep_u>D$ 的情况。考虑路径上第一个可以盖章的点 $x$ 的位置，分类讨论一下：

1. 如果在 $u \to \rt$（含 $\rt$）有可以盖章的点，则跨越 $\rt$ 且 $\dist(u,v) \le D \Rightarrow \dep _v \le D - \dep _u$ 的点 $v$ 一定可行；
2. 如果在 $u \to \rt$（含 $\rt$）上没有可以盖章的点，则我们来考虑哪些 $v$。我们已知 $u \to \rt$ 时的时刻，而接下来的从 $\rt$ 自某个时刻出发能够到达的点且路径上盖章的 $v$。如果不考虑 $D$ 的限制，则如果 $t$ 时刻从 $\rt$ 出发可以盖章，那么 $t+1$ 时刻出发也一定可达。

故设 $f_v$ 表示从 $\rt$ 出发，到达 $v$ 能够获得盖章的最早出发时刻，转移：

$$
f_v \gets \min \{ f_{\mathrm{fa}} ,\max\{0,T_v-\dep _v\}\}
$$

统计一下其它子树（不含 $\rt$）$\dep _u \ge f_v \land \dep _v \le D - \dep_u$ 的点就是答案，这是个二维数点问题，直接做带个 $\log$，总复杂的为 $\mathcal O (n \log ^2 n)$。

如何优化？

将条件变形可以得到 $f_v \le \dep _u \le D - \dep _u$，变成了一个先区间加，后单点查询的问题。差分即可。注意累加回 $u$ 的答案时需要特判是否满足第一个条件。这个特判也可以用 dp 简单的解决，如果 $x$ 为 $u$ 的祖先，到达 $x$ 时的时刻为 $\dep_u - \dep _x$，则 $T_x \le \dep_u - \dep_x \Rightarrow T_x + \dep _x \le \dep _u$。

故记录

$$
g_u \gets \min \{ g_{\mathrm{fa}},T_u + \dep _u \}
$$

最后按照点分治的一般套路容斥掉子树内部多余的贡献即可。

:::success[代码]
```cpp
#include <bits/stdc++.h>
using namespace std;
const int N=4e5+10;
int n,D;
struct edge{int v,nxt;}es[N*2];
int head[N],gcnt;
void add_edge(int u,int v){es[++gcnt]={v,head[u]};head[u]=gcnt;}
int ans[N],T[N];
namespace CD{
    bool isrt[N];
    int siz[N],mxs[N],cen,dep[N],f[N],g[N];
    void get_siz(int u,int fa){
        if(isrt[u]) return;
        dep[u]=dep[fa]+1;
        siz[u]=1;
        mxs[u]=0;
        for(int i=head[u];i;i=es[i].nxt){
            int v=es[i].v;
            if(v==fa||isrt[v]) continue;
            get_siz(v,u);
            siz[u]+=siz[v];
            if(siz[v]>siz[mxs[u]]) mxs[u]=v;
        }
    }
    void get_cen(int u,int fa,int tot){
        if(isrt[u]) return;
        if(max(tot-siz[u],siz[mxs[u]])<=max(tot-siz[cen],siz[mxs[cen]]))cen=u;
        for(int i=head[u];i;i=es[i].nxt){
            int v=es[i].v;
            if(v==fa||isrt[v]) continue;
            get_cen(v,u,tot);
        }
    }
    vector<int> deps1,deps2;//deps1[dep[u]] 的第二类贡献 deps2[x]：深度为 x 的点的个数 
    vector<pair<int,int> > ss;
    inline void adds1(int l,int r,int t){
        deps1[l]+=t;
        deps1[min<int>(r+1,deps1.size()-1)]-=t;
    }
    void dfs(int u,int fa){
        if(isrt[u]) return;
        if(dep[u]>D) return;// 特判掉 dep[u] > D 的情况
        ss.emplace_back(u,dep[u]);
        f[u]=min(f[fa],max(0,T[u]-dep[u]));
        g[u]=min(g[fa],T[u]+dep[u]);
        if(f[u]<=D-dep[u]) adds1(f[u],D-dep[u],1);
        deps2[dep[u]]++;
        for(int i=head[u];i;i=es[i].nxt){
            int v=es[i].v;
            if(isrt[v]||v==fa) continue;
            dfs(v,u);
        }
    }
    void dfs2(int u,int fa){
        if(isrt[u]) return;
        if(dep[u]>D) return;// 特判掉 dep[u] > D 的情况
        ss.emplace_back(u,dep[u]);
        if(f[u]<=D-dep[u]) adds1(f[u],D-dep[u],1);
        deps2[dep[u]]++;
        for(int i=head[u];i;i=es[i].nxt){
            int v=es[i].v;
            if(isrt[v]||v==fa) continue;
            dfs2(v,u);
        }
    }
    void calc(int u){
        deps1.resize(siz[u]+2);
        fill(deps1.begin(),deps1.end(),0);
        deps2.resize(siz[u]+2);
        fill(deps2.begin(),deps2.end(),0);
        ss.clear();
        dfs(u,0);
        for(int i=1;i<=siz[u]+1;i++){
            deps1[i]+=deps1[i-1];
            deps2[i]+=deps2[i-1];
        }
        for(auto y:ss){
            int x=y.first,d=y.second;
            if(g[x]<=d){
                ans[x]+=deps2[min(D-d,siz[u]+1)];
            }else{
                ans[x]+=deps1[d];
            }
        }
        for(int _=head[u];_;_=es[_].nxt){
            int v=es[_].v;
            if(isrt[v]) continue;//容斥减去多余的贡献
            deps1.resize(siz[v]+2);//注意初始化的大小，如果仍然写 siz[u] 可能会被菊花卡
            fill(deps1.begin(),deps1.end(),0);
            deps2.resize(siz[v]+2);
            fill(deps2.begin(),deps2.end(),0);
            ss.clear();
            dfs2(v,u);
            for(int i=1;i<=siz[v]+1;i++){
                deps1[i]+=deps1[i-1];
                deps2[i]+=deps2[i-1];
            }
            for(auto y:ss){
                int x=y.first,d=y.second;
                if(g[x]<=d){
                    ans[x]-=deps2[min(D-d,siz[v]+1)];
                }else{
                    ans[x]-=deps1[d];
                }
            }
        }
    }
    void solve(int u){
        get_siz(u,0);
        calc(u);
        isrt[u]=true;
        for(int i=head[u];i;i=es[i].nxt){
            int v=es[i].v;
            if(isrt[v]) continue;
            cen=0;
            get_cen(v,u,siz[v]);
            solve(cen);
        }
    }
    void mian(){
        deps1.reserve(n+2);//预分配空间，减小常数因子
        deps2.reserve(n+2);
        ss.reserve(n);
        dep[0]=-1;//以确保 dep[rt] =0
        f[0]=0x3f3f3f3f;//初始化为无穷大
        g[0]=0x3f3f3f3f;
        get_siz(1,0);
        get_cen(1,0,n);
        solve(cen);
    }
};
int main(){
    cin.tie(0)->sync_with_stdio(0);
    cin>>n>>D;
    for(int i=1;i<=n;i++) cin>>T[i];
    for(int i=1;i<n;i++){
        int u,v;
        cin>>u>>v;
        add_edge(u,v);
        add_edge(v,u);
    }
    CD::mian();
    for(int i=1;i<=n;i++) printf("%d\n",ans[i]);
    return 0;
}
```
:::
