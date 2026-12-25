> 给定两张带正整数边权的 $n$ 个点的无向图 $G_1,G_2$，点的编号均为 $1\sim n$，边数分别 $A,B$ 条。另给定常数 $k$，现在你需要确定两个非负整数 $l_1,l_2$，使得在只保留 $G_1$ 中边权 $\le l_1$ 和 $G_2$ 中边权 $\le l_2$ 的边的情况下，至少有 $k$ 个无序点对 $(u,v)$ 满足 $u\ne v$ 且 $u,v$ 在至少一张图中连通。在此基础上最小化 $l_1+l_2$，求出最小值。
>
> $n,A,B\le 2\times 10^5$，$k\le \frac{n(n-1)}{2}$。

考虑两张图里只有最小生成树（森林）上的边是有用的，于是可以只保留这些边把 $G_1,G_2$ 都变成树（森林）。由于本质不同的 $l_1,l_2$ 至多有 $O(n)$ 个所以考虑枚举 $l_1$，然后发现当 $l_1$ 减小时 $l_2$ 单调不减，于是 $l_2$ 就可以对应着从小到大移动，现在问题就变成了：每次在 $G_1$ 中删边或在一张图中加边，求至少在一张图中连通的点对数量。

不妨先考虑加边怎么做。设要合并 $G_2$ 中 $S,T$ 两个连通块（编号分别为 $s,t$），考虑启发式合并，令 $|S|\le |T|$ 否则交换，那么对于 $u\in S$，它和 $v\in T$ 形成的 $(u,v)$ 有贡献当且仅当在 $G_1$ 中 $u,v$ 不在一个连通块中；而枚举 $u$ 时我们知道 $u$ 所在 $G_1$ 的连通块的编号（设为 $b^1_u$）。那么我们对每个 $G_2$ 的连通块（设其编号为 $i$）维护 $g(i,j)$ 表示 $i$ 连通块里一共有 $g(i,j)$ 个属于 $G_1$ 里编号为 $j$ 的连通块，则枚举 $u\in S$ 时它的贡献就是 $|T|-g(t,b_u^1)$。在算完贡献 **后** 由于 $u$ 在 $G_2$ 中的连通块编号从 $s$ 变成了 $t$，所以对于更新 $g(t,b_u^1)\gets g(t,b_u^1)+1$，再把 $u$ 丢进 $T$ 里即可。

对于在 $G_1$ 中删边，由于删边的顺序、每次分裂的两个连通块是谁都可以通过反向加一次边知道。设要从连通块  $T$ 中把 $S$ 分出去，$T$ 的编号是 $t$，仍然使用启发式合并的思想，设 $|S|\le |T|-|S|$（具体的 $S$ 会在正向加边的启发式合并过程中，被自然保留在 $S$ 原来编号 $s$ 对应的那个 vector 里），那删除时枚举 $u\in S$，类似地定义 $f(i,j)$ 表示在 $G_1$ 中编号为 $i$ 的连通块里有多少个属于 $G_2$ 中编号为 $j$ 的连通块的点。删除时 **先更新 $\bold{f}$**，然后对于 $u\in S$ 它删掉的贡献就是 $(|T|-|S|)-f(t,b_u^2)$。而 $u$ 的连通块编号发生了改变，所以更新 $g(b_u^2,t)\gets g(b_u^2,t)-1$，$g(b_u^2,s)\gets g(b_u^2,s)+1$，类似地在 $G_2$ 中加边时也要更新 $f$。

以上就可以实现加边删边同时维护合法点对数量。对于 $f,g$ 的维护，由于 $f(i,\#)$ 和 $g(i,\#)$ 中有值的位置数量不超过其连通块大小，所以分别开 $O(n)$ 个 unordered_map 维护即可。若认为 $n,A,B$ 同阶则总时间复杂度 $O(n\log n)$。

```cpp
#include<bits/stdc++.h>
bool MemoryST;using namespace std;
typedef long long ll;
#define mk make_pair
#define open(x) freopen(#x".in","r",stdin),freopen(#x".out","w",stdout)
#define lowbit(x) ((x)&(-(x)))
#define lson l,mid,rt<<1
#define rson mid+1,r,rt<<1|1
#define BCNT __builtin_popcount
#define cost_time (1e3*clock()/CLOCKS_PER_SEC)<<"ms"
#define cost_space (abs(&MemoryST-&MemoryED)/1024.0/1024.0)<<"MB"
const int inf=0x3f3f3f3f;
const ll linf=1e18;
mt19937 rnd(random_device{}());
template<typename T>void chkmax(T&x,T y){x=max(x,y);}
template<typename T>void chkmin(T&x,T y){x=min(x,y);}
template<typename T>T abs(T x){return(x<0)?-x:x;}
const int maxn=2e5+5;
int n,m1,m2;ll lim;pair<int,pair<int,int>>e1[maxn],e2[maxn];
int fa[maxn];int find(int x){return x==fa[x]?x:fa[x]=find(fa[x]);}
inline void work(pair<int,pair<int,int>>*e,int&m){
    sort(e+1,e+m+1);for(int i=1;i<=n;i++)fa[i]=i;
    int cnt=0;for(int i=1;i<=m&&cnt<n-1;i++){
        auto[u,v]=e[i].second;u=find(u),v=find(v);
        if(u!=v)fa[u]=v,e[++cnt]=e[i];
    }m=cnt;
}unordered_map<int,int>f[maxn],g[maxn];int belf[maxn],belg[maxn];
vector<int>fs[maxn],gs[maxn];
inline ll calc(int k){return 1ll*k*(k-1)>>1;}int rec[maxn];
bool MemoryED;int main(){
    scanf("%d%d%d%lld",&n,&m1,&m2,&lim);
    for(int i=1;i<=m1;i++)scanf("%d%d%d",&e1[i].second.first,&e1[i].second.second,&e1[i].first);
    for(int i=1;i<=m2;i++)scanf("%d%d%d",&e2[i].second.first,&e2[i].second.second,&e2[i].first);
    work(e1,m1),work(e2,m2);ll cur=0ll;
    for(int i=1;i<=n;i++)belf[i]=belg[i]=i,fs[i].push_back(i),gs[i].push_back(i),f[i][i]=g[i][i]=1;
    for(int i=1;i<=m1;i++){
        auto[u,v]=e1[i].second;u=belf[u],v=belf[v];if(fs[u].size()>fs[v].size())swap(u,v),swap(e1[i].second.first,e1[i].second.second);
        rec[i]=u,cur+=fs[u].size()*fs[v].size();for(int p:fs[u])
            g[belg[p]][u]--,g[belg[p]][belf[p]=v]++,fs[v].push_back(p);
        for(int p:fs[u])f[v][belg[p]]++,f[u][belg[p]]--;
    }int ans=(inf<<1);
    for(int i=m1,j=0;(~i)&&j<=m2;i--){
        while(j<=m2&&cur<lim){
            j++;if(j>m2)break;
            auto[u,v]=e2[j].second;u=belg[u],v=belg[v];if(gs[u].size()>gs[v].size())swap(u,v);
			ll tmp=gs[v].size();for(int p:gs[u])
                f[belf[p]][u]--,f[belf[p]][belg[p]=v]++,gs[v].push_back(p),cur+=tmp-g[v][belf[p]];
            for(int p:gs[u])g[v][belf[p]]++;
        }if(j>m2)break;
        chkmin(ans,e1[i].first+e2[j].first);if(!i)break;
        auto[u,v]=e1[i].second;u=rec[i],v=belf[v];
        for(int p:fs[u])f[v][belg[p]]--,f[u][belg[p]]++;
        ll tmp=fs[v].size()-fs[u].size();for(int p:fs[u])cur-=(tmp-f[v][belg[p]]),fs[v].pop_back(),g[belg[p]][v]--,g[belg[p]][belf[p]=u]++;
    }printf("%d\n",(ans>=(inf<<1))?-1:ans);
    return 0;
}
```

**无穷大一定要大 \o/\o/\o/**
