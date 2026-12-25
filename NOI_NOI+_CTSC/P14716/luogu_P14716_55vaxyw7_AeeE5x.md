## 前言

大码量 DS 好题，就是未免太难写了点。

---

请各位一定要学好欧拉序 LCA 的细节。

主播因为直接拿编号作为左右端点调了两个小时。

又因为没判断左右端点大小关系并交换调了三个小时。

## Description

> 给定一棵 $n$ 个点的树，点有点权。给定正整数 $d$，从树上选出若干条互相之间允许有交集的简单路径，使得**未被这些路径覆盖的点**的点权极差不超过 $d$。
>
> 求最少要选出多少条路径。
>
> $1\le n\le 2\times 10^5$，$1\le a_i,d\le 10^9$。

## Solution

首先知道一个虚树的一个经典结论，从树上取出一个关键点集，选择路径将这些点全部覆盖，所需要的最小路径数，等于这个点集在虚树上的叶子数的一半，向上取整。

把 $d$ 带来的限制用双指针扫掉，现在考虑如何动态维护这样一棵虚树，并维护这棵虚树的叶子数目。

考虑加入一个点 $x$：

- 检查 $x$ 子树中是否存在已被加入的点。
  - 若不存在，$x$ 作为一个新的叶子，叶子数目增加。
  - 若存在，$x$ 不为叶子。
- 检查 $x\to \mathrm{root}$ 的路径上深度最深的已在点集中的点 $y$：
  - 若 $y$ 不存在，则无事发生。
  - 若 $y$ 子树中除去 $x$ 和 $y$ 没有其他在点集内的点，则 $y$ 不为叶子，叶子数目减少。
  - 否则 $y$ 的性质不变。

删除一个点 $x$ 类似，分别考虑 $x$ 和 $y$ 是否会作为叶子即可。

这部分使用树剖可以做到 $\log ^2$。

---

最后考虑根节点。

根节点的度数如果为 $1$，也需要算一个叶子，考虑如何判定根节点是否是叶子。

考虑求出当前点集内所有点的 LCA，记为 $z$，分类讨论：

- 若 $z$ 不在点集中，则根肯定不是叶子。
- 若 $z$ 在点集中：
  - 考虑求出删去 $z$ 后的点集其他点的 LCA，若仍为 $z$，则 $z$ 不是叶子。
  - 否则 $z$ 是叶子。

这个东西可以用一个以 dfn 为关键字排序的 `set` 做到。

不嫌麻烦的话多写个平衡树也行。

用欧拉序 LCA，直接维护 `set` 可以做到 $\log $。

---

总复杂度 $O(n\log ^2 n)$。

## Code

:::info[代码]
```cpp
#include<bits/stdc++.h>

// #include"engineers.h"
// -----------------
// engineers.h
#include <vector>
int solve(int n, int d, std::vector<int> c, std::vector<int> p, std::vector<int> q);
// -----------------

#define inf 0x3f3f3f3f
#define infll 0x3f3f3f3f3f3f3f3fll
using namespace std;

class segmenttree{
    private:
        int t[800010];
        int nL,nR;
        
        void Build(int l,int r,int p){
            t[p]=0;
            if(l==r) return;
            int mid=(l+r)>>1;
            Build(l,mid,p<<1);
            Build(mid+1,r,p<<1|1);
            pushup(p);
        }
        
        void Modify(int nowl,int nowr,int x,int v,int p){
            if(nowl==nowr) return t[p]=v,void();
            int mid=(nowl+nowr)>>1;
            if(x<=mid) Modify(nowl,mid,x,v,p<<1);
            else Modify(mid+1,nowr,x,v,p<<1|1);
            pushup(p);
        }

        int Query(int nowl,int nowr,int l,int r,int p){
            if(l<=nowl&&nowr<=r) return t[p];
            int mid=(nowl+nowr)>>1;
            if(l>mid) return Query(mid+1,nowr,l,r,p<<1|1);
            if(r<=mid) return Query(nowl,mid,l,r,p<<1);
            return Query(nowl,mid,l,r,p<<1)+Query(mid+1,nowr,l,r,p<<1|1);
        }

    public:
        void pushup(int p){t[p]=(t[p<<1]+t[p<<1|1]);}
        void build(int l,int r){nL=l,nR=r,Build(nL,nR,1);}
        void modify(int x,int v){Modify(nL,nR,x,v,1);}
        int query(int l,int r){return Query(nL,nR,l,r,1);}
}segt;

struct Graph{
    struct edge{int to,nxt;}e[400010];
    int head[200010],ecnt;

    Graph():ecnt(0){}
    void clear(int l,int r){for(int i=l;i<=r;i++) head[i]=0;ecnt=0;}
    inline void addedge(int x,int y){e[++ecnt]={y,head[x]},head[x]=ecnt;}
    vector<int> operator[](int x){
        vector<int> ans;
        for(int i=head[x];i;i=e[i].nxt) ans.push_back(e[i].to);
        return ans;
    }
}g;

int n,d;
int a[200010],b[200010];

// 树剖 Part
int fa[200010],dep[200010],siz[200010],son[200010];
void dfs1(int x,int p=0){
    fa[x]=p,dep[x]=dep[p]+1,siz[x]=1,son[x]=0;
    for(int y:g[x]) if(y!=p){
        dfs1(y,x);
        siz[x]+=siz[y];
        if(siz[y]>siz[son[x]]) son[x]=y;
    }
}

int top[200010],dfn[200010],dfn_max[200010],rnk[200010],dfn_cnt;
void dfs2(int x,int p){
    top[x]=p,dfn[x]=dfn_max[x]=++dfn_cnt,rnk[dfn_cnt]=x;
    if(son[x]) dfs2(son[x],p),dfn_max[x]=dfn_max[son[x]];
    for(int y:g[x]) if(y!=fa[x]&&y!=son[x]) dfs2(y,y),dfn_max[x]=dfn_max[y];
}

// 欧拉序 LCA
int euler[400010],eulercnt;
pair<int,int> st[21][400010];
int lgn[400010],dpos[200010];

void dfs3(int x,int p=0){
    euler[++eulercnt]=x,dpos[x]=eulercnt;
    for(int y:g[x]) if(y!=p) dfs3(y,x),euler[++eulercnt]=x;
}

void stinit(){
    dfs3(1);
    for(int i=2;i<=n*2-1;i++) lgn[i]=lgn[i>>1]+1;
    for(int i=1;i<=n*2-1;i++) st[0][i]={dep[euler[i]],euler[i]};
    for(int j=1;(1<<j)<=n*2-1;j++) for(int i=1;i+(1<<j)-1<=n*2-1;i++) st[j][i]=min(st[j-1][i],st[j-1][i+(1<<(j-1))]);
}

static inline int query_lca(int x,int y){
    int l=dpos[x],r=dpos[y];
    if(l>r) swap(l,r);
    int plen=lgn[r-l+1];
    return min(st[plen][l],st[plen][r-(1<<plen)+1]).second;
}

// 点集 dfn 排序后查询相邻 LCA，依此判断根是否为叶子
set<int> sdfn;
multiset<pair<int,int> > sdep;

static inline void sdfn_insert(int x){
    auto itr=sdfn.upper_bound(dfn[x]);
    auto itl=itr;
    if(itl!=sdfn.begin()) itl--;
    else itl=sdfn.end();

    if(itl!=sdfn.end()&&itr!=sdfn.end()){
        int plca=query_lca(rnk[*itl],rnk[*itr]);
        sdep.erase(sdep.find({dep[plca],plca}));
    }
    if(itl!=sdfn.end()){
        int plca=query_lca(rnk[*itl],x);
        sdep.insert({dep[plca],plca});
    }
    if(itr!=sdfn.end()){
        int plca=query_lca(x,rnk[*itr]);
        sdep.insert({dep[plca],plca});
    }

    sdfn.insert(dfn[x]);
}

static inline void sdfn_erase(int x){
    auto it=sdfn.find(dfn[x]);
    auto itl=it,itr=it;
    if(it!=sdfn.begin()) itl--;
    else itl=sdfn.end();
    itr++;

    if(itl!=sdfn.end()){
        int plca=query_lca(rnk[*itl],x);
        sdep.erase(sdep.find({dep[plca],plca}));
    }
    if(itr!=sdfn.end()){
        int plca=query_lca(x,rnk[*itr]);
        sdep.erase(sdep.find({dep[plca],plca}));
    }
    if(itl!=sdfn.end()&&itr!=sdfn.end()){
        int plca=query_lca(rnk[*itl],rnk[*itr]);
        sdep.insert({dep[plca],plca});
    }

    sdfn.erase(dfn[x]);
}

static inline bool check_root(){
    if(sdep.empty()) return false;
    auto [lca_dep,lca]=*sdep.begin();
    if(sdfn.find(dfn[lca])==sdfn.end()) return false;

    sdfn_erase(lca);
    if(sdep.empty()) return sdfn_insert(lca),true;
    auto [new_lca_dep,new_lca]=*sdep.begin();
    if(new_lca==lca) return sdfn_insert(lca),false;
    else return sdfn_insert(lca),true;
}

// 根路径查询
static inline int query_path_root(int x){
    int res=0;
    while(top[x]){
        res+=segt.query(dfn[top[x]],dfn[x]);
        x=fa[top[x]];
    }
    return res;
}

// 激活的深度最大的祖先
static inline int query_ast(int x){
    while(top[x]){
        if(!segt.query(dfn[top[x]],dfn[x])) x=fa[top[x]];
        else{
            int l=0,r=dfn[x]-dfn[top[x]];
            while(l<r){
                int mid=(l+r)>>1;
                if(segt.query(dfn[x]-mid,dfn[x])) r=mid;
                else l=mid+1;
            }
            return rnk[dfn[x]-l];
        }
    }
    return 0;
}

// 维护点集叶子数
int nowleaf=0;

static inline void add(int x){
    int subt=segt.query(dfn[x],dfn_max[x]);
    if(!subt) nowleaf++;

    int y=query_ast(x);
    if(y&&segt.query(dfn[y],dfn_max[y])==1) nowleaf--;

    segt.modify(dfn[x],1);
    sdfn_insert(x);
}

static inline void remove(int x){
    segt.modify(dfn[x],0);
    sdfn_erase(x);

    int subt=segt.query(dfn[x],dfn_max[x]);
    if(!subt) nowleaf--;

    int y=query_ast(x);
    if(y&&segt.query(dfn[y],dfn_max[y])==1) nowleaf++;
}

int solve(){
    dfs1(1),dfs2(1,1);
    segt.build(1,n);

    for(int i=1;i<=n;i++) b[i]=i;
    sort(b+1,b+1+n,[&](int x,int y){return a[x]<a[y];});
    stinit();

    for(int i=1;i<=n;i++) add(i);

    int ans=inf;
    for(int l=1,r=1;r<=n;r++){
        remove(b[r]);
        while(l<r&&a[b[r]]-a[b[l]]>d) add(b[l++]);
        ans=min(ans,(nowleaf+check_root()+1)/2);
    }
    return ans;
}

int solve(int N,int D,vector<int> C,vector<int> P,vector<int> Q){
    n=N,d=D;
    for(int i=1;i<=n;i++) a[i]=C[i-1];
    for(int i=0;i<n-1;i++){
        int x=P[i]+1,y=Q[i]+1;
        g.addedge(x,y),g.addedge(y,x);
    }
    return solve();
}
```
:::
