### P14151 题解

#### 前言

本题解将会以命题式书写。

如果不知道什么是命题式，~~不要紧因为这是我创造的词~~，看下面就知道了。

#### 思路

以下命题以笔者思考顺序排列。

建议每个命题独立思考后再展开结论。

如果想彻底了解本题解的做法，每个命题的结论与实现都需要看。

:::info[问题 #1]{open}

哪些边删除后是对答案没有影响的？

:::

:::warning[结论 #1]

这些边不在点 $1$ 到点 $n$ 的最短路上。

:::

:::success[实现 #1]

简单的使用 Dijkstra 跑最短路，过程中记录答案即可。

:::

---

:::info[问题 #2]{open}

若一条边的两个端点都在 $1$ 到 $n$ 的最短路上，这条边什么时候才会走呢？

:::

:::warning[结论 #2]

令 $\operatorname{dis}(a,b)$ 表示 $a$ 到 $b$ 的最短路长度。

对于一条边 $(u \leftrightarrow v,w)$，经过它的最短路肯定是 $\min(\operatorname{dis}(1,u)+\operatorname{dis}(v,n)+w,\operatorname{dis}(1,v)+\operatorname{dis}(1,u)+w)$，证明显然。

我们可以将这个简单的结论，在删除最短路上的边时使用。

具体的，对于一条非树边 $(u \leftrightarrow v,w)$，若 $u,v$ 都在 $1$ 到 $n$ 的最短路上，则删除 $1$ 到 $n$ 的最短路上 $u$ 到 $v$ 这段路径上的边时，这条边就成为了可能会走的一条边，对答案造成的变化为 $w-\operatorname{dis}(u,v)$（注意到这个值是非负的，因为删除了这条边之后答案不可能更优）。

:::

:::success[实现 #2]

我们找到 $1$ 到 $n$ 的最短路之后，对所有两端都在这条最短路上的边判断贡献。

具体的，对于这条路径开一棵线段树即可。

不过先别急着写，后面还有线段树。

:::

---

:::info[问题 #3]{open}

若一条边只有一个端点在 $1$ 到 $n$ 的最短路上，什么时候才可能走？

:::

:::warning[结论 #3]

删除任意一条最短路上的边时，这条边都有可能会走。

设这条边为 $(u \leftrightarrow v,w)$（其中 $u$ 不在最短路上，$v$ 在最短路上），并且设最终不包含这条边的答案为 $k$。

当这条边断在 $1$ 到 $n$ 的最短路中，$1$ 到 $v$ 这个区间上时，总答案为 $\min(k,\operatorname{dis}(1,u)+w+\operatorname{dis}(v,n))$。

否则为 $\min(k,\operatorname{dis}(1,v)+w+\operatorname{dis}(u,n))$。

:::

:::success[实现 #3]

我们对于 $1$ 号节点向其他点建一棵最短路树。

当一条非树边连接最短路树上的任意两个点时，可能会经过这条边，当且仅当最短路树上这两个点间的路径中的某一条边被删除，证明显然。

所以问题转化成了一个路径上取最小值，可以简单的树链剖分解决。

:::

---

:::info[问题 #4]{open}

我们该怎么查询每一条边删除后的答案呢？

:::

:::warning[结论 #4]

我们可以对于每条非树边直接返回。

对于每条树边，答案转移到这条边深度较小的点上存储。

:::

:::success[实现 #4]

我们对于每一条最短路上的边，建最短路树的时候记录下其父亲节点。

直接在树链剖分出来的线段树上单点查询即可。

:::

看完这四个命题的结论和实现方法，整篇题解就结束了。

---

#### 代码

写了 3.5 KB，其实如果理解了上面的命题，可以不看了。

:::info[代码]

```cpp
#include<bits/stdc++.h>
#define fi first
#define se second
#define pb push_back
#define ls(i) ((i)<<1)
#define rs(i) (ls(i)|1)
#define int long long
const int inf=1e18+10;
const int N=6e5+10;
using namespace std;

int n,m;
vector<int> tr[N];
int dis1[N],disn[N];
priority_queue<pair<int,int>,vector<pair<int,int>>,greater<pair<int,int>>> q;
bool vis[N];
int pre[N];

struct node{
    int nxt,to,val,id;
}e[N<<2];
int tot=1;
int he[N<<2];

inline void add(int x,int y,int w,int id){
    e[++tot].nxt=he[x];
    e[tot].to=y;
    e[tot].val=w;
    e[tot].id=id;
    he[x]=tot;
}

inline void dij(int s,int* dis,bool use){
    for(int i=1;i<=n;i++) dis[i]=inf,vis[i]=false;
    dis[s]=0;
    q.push({dis[s],s});
    while(!q.empty()){
        auto x=q.top().second;
        q.pop();
        if(vis[x]) continue;
        vis[x]=1;
        for(int i=he[x];i;i=e[i].nxt){
            auto u=e[i];
            int v=u.to;
            int w=u.val;
            if(dis[v]>dis[x]+w){
                dis[v]=dis[x]+w;
                if(use) pre[v]=i;
                q.push({dis[v],v});
            }
        }
    }
}

int dfn[N],dep[N],siz[N],hson[N],tp[N],fa[N],to[N];

void dfs1(int u){
    siz[u]=1; hson[u]=0;
    for(auto v:tr[u]){
        fa[v]=u; dep[v]=dep[u]+1;
        dfs1(v); 
        siz[u]+=siz[v];
        if(siz[v]>siz[hson[u]]) hson[u]=v;
    }
}

int cnt=0;
void dfs2(int u,int t){
    tp[u]=t;
    dfn[u]=++cnt;
    if(hson[u]) dfs2(hson[u],t);
    for(auto v:tr[u]){
        if(v==hson[u]) continue;
        dfs2(v,v);
    }
}

int s[N<<3],tag[N<<3];

void build(int i,int l,int r){
    s[i]=inf; tag[i]=inf;
    if(l==r) return;
    int m=(l+r)>>1;
    build(ls(i),l,m);
    build(rs(i),m+1,r);
}

inline void pushdown(int i){
    if(tag[i]==inf) return;
    s[ls(i)]=min(s[ls(i)],tag[i]);
    s[rs(i)]=min(s[rs(i)],tag[i]);
    tag[ls(i)]=min(tag[ls(i)],tag[i]);
    tag[rs(i)]=min(tag[rs(i)],tag[i]);
    tag[i]=inf;
}

void update(int i,int l,int r,int L,int R,int x){
    if(L<=l&&r<=R){
        s[i]=min(s[i],x);
        tag[i]=min(tag[i],x);
        return;
    }
    pushdown(i);
    int m=(l+r)>>1;
    if(L<=m) update(ls(i),l,m,L,R,x);
    if(R>m) update(rs(i),m+1,r,L,R,x);
    s[i]=min(s[ls(i)],s[rs(i)]);
}

int query(int i,int l,int r,int pos){
    if(l==r) return s[i];
    pushdown(i);
    int m=(l+r)>>1;
    if(pos<=m) return query(ls(i),l,m,pos);
    else return query(rs(i),m+1,r,pos);
}

inline void cpath(int x,int y,int w){
    while(tp[x]!=tp[y]){
        if(dep[tp[x]]<dep[tp[y]]) swap(x,y);
        update(1,1,n,dfn[tp[x]],dfn[x],w);
        x=fa[tp[x]];
    }
    if(dep[x]>dep[y]) swap(x,y);
    if(x!=y) update(1,1,n,dfn[x]+1,dfn[y],w);
}

bool intr[N<<3],tag1[N<<3];

main(){
    ios::sync_with_stdio(false);
    cin.tie(0); cout.tie(0);
    cin>>n>>m;
    for(int i=1,u,v,w;i<=m;i++){
        cin>>u>>v>>w;
        add(u,v,w,i);
        add(v,u,w,i);
    }
    
    dij(1,dis1,1);
    dij(n,disn,0);
    
    if(dis1[n]>=inf){
        for(int i=1;i<=m;i++) cout<<"T_T"<<'\n';
        return 0;
    }
    
    for(int i=2;i<=n;i++){
        int id=e[pre[i]].id;
        int u=e[pre[i]^1].to;
        tag1[id]=true;
        tr[u].pb(i);
        to[id]=i;  
    }
    
    int now=n;
    while(now!=1){
        intr[e[pre[now]].id]=true;
        now=e[pre[now]^1].to;
    }
    
    dep[1]=1;
    dfs1(1);
    dfs2(1,1);
    build(1,1,n);
    
    for(int u=1;u<=n;u++){
        for(int i=he[u];i;i=e[i].nxt){
            auto x=e[i];
            int v=x.to, w=x.val, id=x.id;
            if(tag1[id]) continue;
            int alt = min(dis1[u]+disn[v]+w, dis1[v]+disn[u]+w);
            cpath(u,v,alt);
        }
    }
    for(int i=1;i<=m;i++){
        if(!intr[i]){
            cout<<dis1[n]<<'\n';
        } else {
            int res = query(1,1,n,dfn[to[i]]);
            if(res>=inf) cout<<"T_T"<<'\n';
            else cout<<res<<'\n';
        }
    }
    
    return 0;
}
```

:::
