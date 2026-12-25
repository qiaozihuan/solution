## 前言

本做法常数巨大，慎写。

## Description

> 给定一棵树，点有 $a_i$、$b_i$ 两个属性。携带值 $v$ 经过点 $i$ 时，若 $v=a_i$，则 $v\gets b_i$；若 $v=b_i$，则 $v\gets a_i$。
>
> $q$ 次询问，每次求出携带 $v$，从 $x$ 走到 $y$，$v$ 最后的值。

## Solution 1

不难注意到，经过同一个点两次，对 $v$ 的影响是一样的。

所以同一个点可以多次贡献。

考虑把 $x\to y$ 拆成如下结构：

$$
(x\to \mathrm {root} ) + (\mathrm{root} \to \mathrm{fa}_{\mathrm{LCA}}) + (\mathrm{LCA}\to \mathrm{root}) + (\mathrm{root}\to y)
$$

此时我们只需要计算“从一个点走到根”和“从根走到某个点”的答案。

---

考虑先计算从根走到某个点的答案，这部分比较简单。

考虑有现在一个序列 $f$，初始 $f_i=i$，表示携带 $i$ 经过这些点，最后得到的值是 $f_i$。

每经过一个点，其对序列 $f$ 的影响可以看作**交换了 $f_{a_x}$ 和 $f_{b_x}$ 的值**。

从某个点走到根的答案记为 $g$，初始同样 $g_i=i$。

经过一个点，相当于交换了 $g$ 中 $a_x$ 和 $b_x$ 的值对应的位置，即交换了两个值。

这两个结论可以自行手玩。

---

但是显然不能在每个点处都维护一个这样的序列，因此我们借 P2633 的策略，在树上建两棵可持久化线段树来维护这两个序列。

使用树剖计算 LCA，时间复杂度 $O(n\log n)$，空间复杂度 $O(n\log n)$。

需要注意线段树不能用指针写，空间会爆。

## Code 1

常数巨大到只有 $55$ 分，还没暴力高。

:::info[代码]
```cpp
#include<bits/stdc++.h>
#define inf 0x3f3f3f3f
#define infll 0x3f3f3f3f3f3f3f3fll
using namespace std;

#ifdef ONLINE_JUDGE
#define getchar getchar_unlocked
#define putchar putchar_unlocked
#endif

template <typename Tp> static inline void read(Tp&x){
    int f=1;x=0;char c=getchar();
    while(c<'0'||c>'9') f=(c=='-'?-f:f),c=getchar();
    while(c>='0'&&c<='9') x=(x<<1)+(x<<3)+(c^48),c=getchar();
    x*=f;
}
template <typename Tp,typename...Ts> static inline void read(Tp&x,Ts&...Args){read(x),read(Args...);}

template <typename Tp> static inline void print(Tp x){
    if(x<0) putchar('-'),x=-x;
    if(x<=9) putchar(x^48);
    else print(x/10),putchar((x%10)^48);
}
template <typename Tp,typename...Ts> static inline void print(Tp x,Ts ...Args){print(x),putchar('\n'),print(Args...);}

struct edge{int to,nxt;}e[2000010];int head[1000010],ecnt=1;
inline void addedge(int x,int y){e[ecnt]={y,head[x]},head[x]=ecnt++;}

class segmenttree{
    private:
        struct node{
            int v;
            int lc,rc;
            node(int _v=0):v(_v),lc(0),rc(0){}
        }t[1000010<<6];vector<int> roots;
        int wL,wR;

        int nodecnt;
        int newnode(int v){return t[++nodecnt]=v,nodecnt;}

        int Build(int l,int r){
            int p=newnode(0);
            if(l==r) return t[p].v=l,p;
            int mid=(l+r)>>1;
            t[p].lc=Build(l,mid);
            t[p].rc=Build(mid+1,r);
            return p;
        }

        int Modify(int nowl,int nowr,int x1,int v1,int x2,int v2,int p){
            int new_p=newnode(t[p].v);
            if(nowl==nowr){
                if(nowl==x1) return t[new_p].v=v1,new_p;
                if(nowl==x2) return t[new_p].v=v2,new_p;
                return 0;
            }
            int mid=(nowl+nowr)>>1;

            if((nowl<=x1&&x1<=mid)||(nowl<=x2&&x2<=mid)) t[new_p].lc=Modify(nowl,mid,x1,v1,x2,v2,t[p].lc);
            else t[new_p].lc=t[p].lc;
            if((mid<x1&&x1<=nowr)||(mid<x2&&x2<=nowr)) t[new_p].rc=Modify(mid+1,nowr,x1,v1,x2,v2,t[p].rc);
            else t[new_p].rc=t[p].rc;
            return new_p;
        }

        int Query(int nowl,int nowr,int x,int p){
            if(nowl==nowr) return t[p].v;
            int mid=(nowl+nowr)>>1;
            if(x<=mid) return Query(nowl,mid,x,t[p].lc);
            else return Query(mid+1,nowr,x,t[p].rc);
        }

    public:
        void build(int l,int r){wL=l,wR=r,roots.push_back(Build(l,r));}
        int query(int x,int ver){return Query(wL,wR,x,roots[ver]);}
        int swap(int x1,int x2,int ver){
            int v1=query(x1,ver);
            int v2=query(x2,ver);
            roots.push_back(Modify(wL,wR,x1,v2,x2,v1,roots[ver]));
            return (int)roots.size()-1;
        }
}segt1,segt2;

int n,m;
int a[1000010],b[1000010];

int fa[1000010],siz[1000010],dep[1000010],son[1000010];
int ver[1000010];

void dfs1(int x,int p=0){
    fa[x]=p,siz[x]=1,dep[x]=dep[p]+1,son[x]=0;
    ver[x]=segt1.swap(a[x],b[x],ver[fa[x]]);
    segt2.swap(segt1.query(a[x],ver[x]),segt1.query(b[x],ver[x]),ver[fa[x]]);
    for(int i=head[x];i;i=e[i].nxt){
        int y=e[i].to;if(y==p) continue;
        dfs1(y,x);
        siz[x]+=siz[y];
        if(siz[y]>siz[son[x]]) son[x]=y;
    }
}

int top[1000010];
void dfs2(int x,int p){
    top[x]=p;
    if(son[x]) dfs2(son[x],p);
    for(int i=head[x];i;i=e[i].nxt){
        int y=e[i].to;if(y==fa[x]||y==son[x]) continue;
        dfs2(y,y);
    }
}

int getlca(int x,int y){
    while(top[x]!=top[y]){
        if(dep[top[x]]<dep[top[y]]) swap(x,y);
        x=fa[top[x]];
    }
    if(dep[x]>dep[y]) swap(x,y);
    return x;
}

int main(){
    read(n,m);
    for(int i=1;i<=n;i++) read(a[i]);
    for(int i=1;i<=n;i++) read(b[i]);

    for(int i=1;i<n;i++){
        int x,y;read(x,y);
        addedge(x,y),addedge(y,x);
    }

    segt1.build(1,n);
    segt2.build(1,n);
    dfs1(1);
    dfs2(1,1);

    for(int i=1;i<=n;i++) cout<<segt2.query(i,ver[4])<<" ";
    cout<<"\n";

    while(m--){
        int x,y,v;read(x,y,v);
        int lca=getlca(x,y);

        if(v<=n){
            v=segt1.query(v,ver[x]);
            v=segt2.query(v,ver[fa[lca]]);
            v=segt1.query(v,ver[lca]);
            v=segt2.query(v,ver[y]);
        }
        print(v),putchar(0xa);
    }
    
    # ifdef TakanashiHoshino
    cerr<<"\nUsed time: "<<clock()*1.0/CLOCKS_PER_SEC<<"s.\n";
    # endif
    return 0;
}
```
:::

## Solution 2

我们发现，本质上是要对一个 $v$ 按顺序进行四次映射，而这个映射的瓶颈在于我们需要对每个点都计算一遍。

那么如果离线下来呢？是不是就不需要大常数数据结构了？

因此，我们把上面的算法离线，每次在树上 dfs，动态维护映射，处理四次即可。

我们发现这样做计算只有 $O(n)$ 了，所以我们也顺手把 LCA 改成 Tarjan 算法，这样整个程序的时空复杂度就都是 $O(n)$ 了。

## Code 2

带四倍常数，最大的点大概 3.4 秒。

:::info[代码]
```cpp
#include<bits/stdc++.h>
#define inf 0x3f3f3f3f
#define infll 0x3f3f3f3f3f3f3f3fll
using namespace std;

#ifdef ONLINE_JUDGE
#define getchar getchar_unlocked
#define putchar putchar_unlocked
#endif

template <typename Tp> static inline void read(Tp&x){
    int f=1;x=0;char c=getchar();
    while(c<'0'||c>'9') f=(c=='-'?-f:f),c=getchar();
    while(c>='0'&&c<='9') x=(x<<1)+(x<<3)+(c^48),c=getchar();
    x*=f;
}
template <typename Tp,typename...Ts> static inline void read(Tp&x,Ts&...Args){read(x),read(Args...);}

template <typename Tp> static inline void print(Tp x){
    if(x<0) putchar('-'),x=-x;
    if(x<=9) putchar(x^48);
    else print(x/10),putchar((x%10)^48);
}
template <typename Tp,typename...Ts> static inline void print(Tp x,Ts ...Args){print(x),putchar('\n'),print(Args...);}

struct edge{int to,nxt;}e[2000010];int head[1000010],ecnt=1;
inline void addedge(int x,int y){e[ecnt]={y,head[x]},head[x]=ecnt++;}

int n,m;
int a[1000010],b[1000010];

struct queries{
    int x,y,lca,v;
}q[1000010];

int ufa[1000010];
static inline int find(int x){while(x!=ufa[x]) x=ufa[x]=ufa[ufa[x]];return x;}
static inline void merge(int x,int y){
    x=find(x),y=find(y);
    if(x==y) return;
    ufa[x]=y;
}

int fa[1000010];
vector<pair<int,int> > qlca[1000010];
bool vis[1000010];
void tarjan(int x,int p=0){
    fa[x]=p,vis[x]=true;
    for(int i=head[x];i;i=e[i].nxt){
        int y=e[i].to;if(y==p) continue;
        tarjan(y,x),merge(y,x);
    }
    for(auto [pos,id]:qlca[x]) if(vis[pos]) q[id].lca=find(pos);
}

vector<int> qswap[1000010];
int d1[1000010],d2[1000010];

void dfs1(int x,int type,int p=0){
    swap(d1[a[x]],d1[b[x]]);
    swap(d2[d1[a[x]]],d2[d1[b[x]]]);
    for(int id:qswap[x]) if(type==1) q[id].v=d1[q[id].v];else q[id].v=d2[q[id].v];
    for(int i=head[x];i;i=e[i].nxt){
        int y=e[i].to;if(y==p) continue;
        dfs1(y,type,x);
    }
    swap(d1[a[x]],d1[b[x]]);
    swap(d2[d1[a[x]]],d2[d1[b[x]]]);
}

int main(){
    read(n,m);
    for(int i=1;i<=n;i++) read(a[i]);
    for(int i=1;i<=n;i++) read(b[i]);
    for(int i=1;i<n;i++){
        int x,y;read(x,y);
        addedge(x,y),addedge(y,x);
    }
    for(int i=1;i<=m;i++) read(q[i].x,q[i].y,q[i].v);

    for(int i=1;i<=m;i++) qlca[q[i].x].push_back({q[i].y,i}),qlca[q[i].y].push_back({q[i].x,i});
    for(int i=1;i<=n;i++) ufa[i]=i;
    tarjan(1);

    for(int i=1;i<=n;i++) qswap[i].clear(),d1[i]=d2[i]=i;
    for(int i=1;i<=m;i++) if(q[i].v<=n) qswap[q[i].x].push_back(i);
    dfs1(1,1);
    
    for(int i=1;i<=n;i++) qswap[i].clear();
    for(int i=1;i<=m;i++) if(q[i].v<=n) qswap[fa[q[i].lca]].push_back(i);
    dfs1(1,2);

    for(int i=1;i<=n;i++) qswap[i].clear();
    for(int i=1;i<=m;i++) if(q[i].v<=n) qswap[q[i].lca].push_back(i);
    dfs1(1,1);

    for(int i=1;i<=n;i++) qswap[i].clear();
    for(int i=1;i<=m;i++) if(q[i].v<=n) qswap[q[i].y].push_back(i);
    dfs1(1,2);

    for(int i=1;i<=m;i++) print(q[i].v),putchar(0xa);

    # ifdef TakanashiHoshino
    cerr<<"\nUsed time: "<<clock()*1.0/CLOCKS_PER_SEC<<"s.\n";
    # endif
    return 0;
}
```
:::
