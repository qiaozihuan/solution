2.2 修改了证明部分，删掉了错误的证明。
***


前置知识：[P4897 【模板】最小割树（Gomory-Hu Tree）](https://www.luogu.com.cn/problem/P4897)。

最小割树是一种**求解两点之间最小割的算法**。

具体地，我们使用分治法。

我们先在原图 $G$ 中**任意选择两点** $u,v$，得到他们的最小割。


那么我们就得到了两个**点集** $U,V$。

我们再在 $U$ 中选择 $u',v'$，继续跑最小割，再继续分……

这样为什么是对的呢？

设 $C(u,v)$ 表示 $u,v$ 之间的最小割，$F(u,v)$ 表示 $u,v$ 之间的最大流。

我们知道，$\forall u,v\in G,F(u,v)=C(u,v)$。
:::info[引理 1：$\forall x\in U,y\in V,C(x,y)\le C(u,v)$]
反证法，设 $C(x,y)>C(u,v)$，那么 $F(x,y)>F(u,v)$，显然不成立。
:::

我们构造一棵树 $T$，将每次选择的 $u,v$ 连接，边权为 $C(u,v)$。
:::info[为什么能构成树]

首先考虑边数。递归树是一棵二叉树，叶节点（$|S_{now}|=1$）的个数为 $n$，那么非叶节点个数为 $n-1$。

由于只有在 $|S_{now}|>1$ 时分割，所以分割次数为 $n-1$，对应边数为 $n-1$。

连通性显然。
:::

那么 $C(u,v)$ 就转化为 $u,v$ 在 $T$ 上的路径边权最小值。

:::info[证明]

割掉 $w_{\min}$ 显然 $u,v$ 分开，所以这个一个割，由于最小割是割中最小的，所以 $c\le w_{\min}$。


考虑存在一条树边 $(a,b)$，且这条边被割开，即 $a\in U,b\in V$。


由引理 1，如果树边 $(a,b)$ 边权为 $w$，那么 $w\le c$。

所以 $w_{\min}\le w\le c$。

$w_{\min}\le c\le w_{\min},w_{\min}=c$。
:::

使用树剖解决。

:::warning[树剖的注意]

我们需要使用边权转点权。
![](https://cdn.luogu.com.cn/upload/image_hosting/ven7ak4a.png)

![](https://cdn.luogu.com.cn/upload/image_hosting/ju2u1kvu.png)

但是，记得在查询 $u,v$ 时，不要计算 $\operatorname{lca}(u,v)$ 的边权！

![](https://cdn.luogu.com.cn/upload/image_hosting/cue6wi0d.png)
:::


对于本题，枚举统计答案即可。

:::info[这能过？]{open}
网络流跑不满。最小割树的时间复杂度看着很高，但其实就是玄学。

不过能过还是有点惊险。

如果数据开大一点，可能过不了。
:::
```cpp
#include<bits/stdc++.h>
using namespace std;
#define endl '\n'
const int N=3910,M=18514,inf=INT_MAX;
int head[N],cur[N],lvl[N],tot=2;
struct edge{
    int u,v,w,nxt;
}ed[M],ed2[M];
void adde(int u,int v,int w){
    ed[tot]={u,v,w,head[u]};
    head[u]=tot;
    tot++;
}
bool bfs(int s,int t){
    for(int i=0;i<N;i++)lvl[i]=-1;
    lvl[s]=0;
    queue<int> q;
    q.push(s);
    while(q.size()){
        int u=q.front();
        q.pop();
        for(int i=head[u];i;i=ed[i].nxt){
            int v=ed[i].v,flow=ed[i].w;
            if(flow&&lvl[v]==-1){
                lvl[v]=lvl[u]+1;
                q.push(v);
            }
        }
    }
    return lvl[t]!=-1;
}
int dfs(int t,int u,int cap){
    if(u==t)return cap;
    int flow=0;
    for(int i=cur[u];i&&cap;i=ed[i].nxt){
        cur[u]=i;
        int v=ed[i].v,fl=ed[i].w;
        if(lvl[v]==lvl[u]+1&&fl){
            int use=dfs(t,v,min(cap,fl));
            if(use>0){
                ed[i].w-=use;
                ed[i^1].w+=use;
                flow+=use;
                cap-=use;
            }
        }
    }
    return flow;
}
int dinic(int s,int t){
    int flow=0;
    while(bfs(s,t)){
        memcpy(cur,head,sizeof(head));
        flow+=dfs(t,s,inf);
    }
    return flow;
}
int n,m;
struct TreeE{
    int v,w;
};
vector<TreeE> T[N];
bitset<N> ins;
vector<int> pihua;
int dep[N],top[N],fa[N],siz[N],heavy[N],dfn[N],ord=0,td[N],val[N];
void div(vector<int> S){//分治
    if(S.size()<=1)return;
    int s=S[0],t=S[1];
    for(int i=0;i<M;i++)ed[i]=ed2[i];
    int cut=dinic(s,t);
    T[s].push_back({t,cut});
    T[t].push_back({s,cut});
    vector<int> lf,rg;
    for(auto i:S){
        if(lvl[i]!=-1)lf.push_back(i);
        else rg.push_back(i);
    }
    div(lf);
    div(rg);
}
struct segment{
    int l,r,min;
}t[N*4];
#define ls id<<1
#define rs id<<1|1
void up(int id){
    t[id].min=min(t[ls].min,t[rs].min);
}
void build(int id,int l,int r){
    t[id]={l,r,inf};
    if(l==r){
        t[id].min=val[td[l]];
        return;
    }
    int mid=(l+r)>>1;
    build(ls,l,mid);
    build(rs,mid+1,r);
    up(id);
}
int query(int id,int l,int r){
    if(t[id].l>r||l>t[id].r)return inf;
    if(l<=t[id].l&&t[id].r<=r)return t[id].min;
    return min(query(ls,l,r),query(rs,l,r));
}
void dfs1(int u,int f){
    dep[u]=dep[f]+1;
    fa[u]=f;
    siz[u]=1;
    int miz=0;
    for(auto [v,tmp]:T[u]){
        if(v!=f){
            dfs1(v,u);
            siz[u]+=siz[v];
            if(siz[v]>miz)heavy[u]=v,miz=siz[v];
        }
    }
}
void dfs2(int u,int tp){
    top[u]=tp;
    dfn[u]=++ord;
    td[ord]=u;
    if(!heavy[u])return;
    dfs2(heavy[u],tp);
    for(auto [v,tmp]:T[u]){
        if(v==fa[u])continue;
        if(v!=heavy[u])dfs2(v,v);
    }
}
void tov(int u){
    for(auto [v,vv]:T[u]){
        if(v!=fa[u]){
            val[v]=vv;
            tov(v);
        }
    }
}
int get(int u,int v){
    int ans=inf;
    while(top[u]!=top[v]){
        if(dep[top[u]]<dep[top[v]])swap(u,v);
        ans=min(ans,query(1,dfn[top[u]],dfn[u]));
        u=fa[top[u]];
    }
    if(dep[u]>dep[v])swap(u,v);
    if(u!=v)ans=min(ans,query(1,dfn[u]+1,dfn[v]));
    return ans;
}
int root=1;
signed main(){
    ios::sync_with_stdio(0);cin.tie(0);
    top[root]=root;
    cin>>n>>m;
    while(m--){
        int u,v,w=1;
        cin>>u>>v;
        adde(u,v,w);
        adde(v,u,0);
        adde(v,u,w);
        adde(u,v,0);
    }
    for(int i=0;i<M;i++)ed2[i]=ed[i];
    for(int i=1;i<=n;i++)pihua.push_back(i);
    div(pihua);
    for(int i=0;i<N;i++)val[i]=inf;
    dfs1(root,root);
    dfs2(root,1);
    tov(root);
    build(1,1,n);
    int sum=0;
    for(int i=1;i<=n;i++){
        for(int j=i+1;j<=n;j++){
            sum+=get(i,j);
        }
    }
    cout<<sum;
    return 0;
}
```
