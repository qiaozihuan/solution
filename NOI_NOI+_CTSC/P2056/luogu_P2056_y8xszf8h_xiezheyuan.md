## 简要题意

给出一个 $n$ 个点的树，每个点有黑白两种颜色。初始时每个点都是黑色的。$q$ 次操作，支持：

- `C x` 将第 $x$ 个点的颜色反转。
- `G` 询问树上两个黑色点的最远距离。特别地，若不存在黑色点，输出 $-1$。

允许离线，$1 \leq n \leq 10^5,1 \leq q \leq 5 \times 10^5$

## 思路

没有人写线段树分治吗？线段树分治会伤心的。

首先考虑如何维护树上点集的直径，有下面的推论：

> 对于一个集合 $S$ 和只有一个点的集合 $\{P\}$。若集合 $S$ 的直径为 $(U,V)$。则点集 $S\cap\{P\}$ 的直径只可能为 $(U,V),(U,P)$ 或 $(V,P)$。


证明的话可以参照其他题解。这个结论实际上是其他题解中点集直径合并定理的一个弱化版。

然后考虑解决原问题。我们可以考虑维护黑色点集，维护每一个点在黑色点集中的若干个时间段（具体你开一个桶记录一下上一次进入黑色点集的时刻即可）。

然后就自然地想到离线，将所有时间刻插入到线段树中。然后在线段树上分治，每次线段树上的点会记录当前时间段点集新增的点，新增点可以使用上面的推论，找到新点集直径的两个端点。

撤销是平凡的，开一个栈记录一下直径端点的变化即可。

时间复杂度 $O(n\log^2 n)$。如果使用 ST 表的方法，借助欧拉序或 DFS 序来求 LCA，可以做到 $O(n\log n)$。这里我写的是重链剖分。

## 代码

```cpp
#include <bits/stdc++.h>
#define ls (i<<1)
#define rs (i<<1|1)
#define mid ((l+r)>>1)
using namespace std;

const int N = 5e5+5, M = 5e5+5;

int siz[N],dep[N],father[N],top[N],son[N];
int n,q;

struct edge{
    int nxt,to;
} g[N<<1];
int head[N],ec;

void add(int u,int v){
    g[++ec].nxt=head[u];
    g[ec].to=v;
    head[u]=ec;
}

void dfs1(int u,int fa){
    dep[u] = dep[fa] + 1;
    siz[u] = 1;
    father[u] = fa;
    for(int i = head[u];i;i=g[i].nxt){
        int v = g[i].to;
        if(v == fa) continue;
        dfs1(v, u);
        siz[u] += siz[v];
        if(siz[son[u]] < siz[v]) son[u] = v;
    }
}

void dfs2(int u,int fa){
    if(son[u]){
        top[son[u]] = top[u];
        dfs2(son[u], u);
    }
    for(int i=head[u];i;i=g[i].nxt){
        int v = g[i].to;
        if(v == fa || v == son[u]) continue;
        top[v] = v;
        dfs2(v, u);
    }
}

inline int lca(int x,int y){
    while(top[x] != top[y]){
        if(dep[top[x]] < dep[top[y]]) swap(x, y);
        x = father[top[x]];
    }
    return dep[x] < dep[y] ? x : y;
}

inline int dis(int x,int y){
    return dep[x] + dep[y] - (dep[lca(x, y)]<<1);
}

vector<int> t[N<<2];

void update(int ql,int qr,int v,int i,int l,int r){
    if(ql <= l && r <= qr){
        t[i].push_back(v);
        return;
    }
    if(ql <= mid) update(ql, qr, v, ls, l, mid);
    if(qr > mid) update(ql, qr, v, rs, mid + 1, r);
}

stack<pair<int,int> > stk;
int u, v;
int ans[M];

void solve(int i,int l,int r){
    auto lvl = stk.size();
    for(int x : t[i]){
        stk.push(make_pair(u, v));
        if(!u && !v) u = x, v = x;
        else{
            vector<int> vct = {dis(u, v), dis(u, x), dis(v, x)};
            sort(vct.begin(), vct.end(), greater<int>());
            if(vct[0] == dis(u, x)) v = x;
            else if(vct[0] == dis(x, v)) u = x;
        }
    }
    if(l == r) ans[l] = (!u || !v) ? -1 : dis(u, v);
    else solve(ls, l, mid), solve(rs, mid + 1, r);
    while(stk.size() != lvl){
        auto top = stk.top();
        u = top.first, v = top.second;
        stk.pop();
    }
}

int lst[N];
bitset<N> col;
bitset<M> haveq;

signed main(){
    ios::sync_with_stdio(false);
    cin.tie(0);cout.tie(0);
    cin>>n;
    for(int i=1;i<n;i++){
        int u,v;
        cin>>u>>v;
        add(u, v);add(v, u);
    }
    top[1] = 1;
    dfs1(1, 0);dfs2(1, 0);
    for(int i=1;i<=n;i++) lst[i] = 1;
    cin>>q;
    for(int i=2;i<=(q + 1);i++){
        char c;int x;
        cin>>c;
        if(c == 'C'){
            cin>>x;
            if(!col[x]){
                col[x] = 1;
                update(lst[x], i, x, 1, 1, q + 2);
            }
            else col[x] = 0, lst[x] = i;
        }
        else haveq[i] = 1;
    }
    for(int i=1;i<=n;i++){
        if(!col[i]) update(lst[i], q + 2, i, 1, 1, q + 2);
    }
    solve(1, 1, q + 2);
    for(int i=1;i<=(q + 2);i++){
        if(haveq[i]) cout<<ans[i]<<'\n';
    }
    return 0;
}

```
