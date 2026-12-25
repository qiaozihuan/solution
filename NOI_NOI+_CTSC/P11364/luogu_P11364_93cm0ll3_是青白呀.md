首先，我们希望求出每个点作为 LCA 时的所有极长标号连续段。不妨做一个类似 dsu on tree（基于轻重链分治的那个算法，若做启发式合并会多一个 log），对于每个点，先遍历其所有子节点计算子节点答案，同时维护一个并查集，表示哪些标号的连续段已经找到了 LCA。注意这个并查集无需清空。所有儿子都走完后，枚举每一个轻子树内的点，观察其所在连通块左右两侧的点是否也在当前点的子树范围内，是则合并，此时可以得到 $O(n)$ 个连续段（每次合并都会消除一个空隙）。这部分总复杂度是 $O(n\log n)$。

然后问题变为：你有若干个线段 $[L,R,v]$，其中 $v$ 是其权值。每次询问给定一个 $(l,r,k)$，求与 $[l,r]$ 交集至少为 $k$ 的线段中，权值的最大值。考虑分类讨论：

- 若 $L\le l\le r\le R$，此时不必考虑 $k$ 的限制，把每一个线段挂在 $L$ 上，扫描左端点维护右端点，等价于查询 $[r,n]$ 内的权值最大值。
- 若 $L\le l\le R\le r$，此时有额外限制 $l\le R-k+1$。考虑从大到小扫描 $k$，则可以去除 $L\le l$ 的限制（此时同样考虑了 $l\le L\le R\le r$ 的情况），问题变为查询所有 $l\le R-k+1$ 且 $R\le r$ 的线段的权值最大值。不难发现需要满足的条件就是 $R\in[l+k-1,r]$，仍然是区间维护最大值。
- 若 $l\le L\le r\le R$，此时有额外限制 $r\geq L+k-1$。仍然扫描 $k$ 去掉 $R$ 的限制，此时需要满足的条件就是 $L\in [l,r-k+1]$，仍然是区间维护最大值。

因此做三次扫描线即可。复杂度 $O(n\log n)$。

```cpp
#include<bits/stdc++.h>
#define rep(i,j,k) for(int i=j;i<=k;i++)
#define repp(i,j,k) for(int i=j;i>=k;i--)
#define pii pair<int,int>
#define mp make_pair
#define fir first
#define sec second
#define ls(x) (x<<1)
#define rs(x) ((x<<1)|1)
#define lowbit(i) (i&-i)
#define qingbai 666
using namespace std;
typedef long long ll;
const int N=5e5+5,inf=1e9+7,mo=1e9+7;
void read(int &p){
    int w=1,x=0;
    char ch=getchar();
    while(!isdigit(ch)){
        if(ch=='-')w=-1;
        ch=getchar();
    }
    while(isdigit(ch)){
        x=(x<<1)+(x<<3)+ch-'0';
        ch=getchar();
    }
    p=w*x;
}
int n,m;
struct query{
    int l,r,k;
}q[N];
struct segs{
    int l,r,v;
}s[N*2];
int cnts;
vector<int>e[N];
int dep[N],sz[N],hson[N],dfn[N],nw[N],cntp;
struct bcj{
    int fa[N];
    void init(){
        rep(i,1,n)
            fa[i]=i;
    }
    int find(int x){
        if(fa[x]==x)return x;
        return fa[x]=find(fa[x]);
    }
    void merge(int x,int y){//y->x
        x=find(x),y=find(y);
        if(x==y)return;
        fa[y]=x;
    }
}B[2];
void dfs1(int x,int f){
    dep[x]=dep[f]+1;
    sz[x]=1,dfn[x]=++cntp,nw[cntp]=x;
    for(auto j:e[x]){
        if(j==f)continue;
        dfs1(j,x),sz[x]+=sz[j];
        if(sz[j]>sz[hson[x]])hson[x]=j;
    }
}
void merge(int x,int nwp){
    int le=B[0].find(x),ri=B[1].find(x),yl=le,yr=ri;
    while(le>1&&dfn[le-1]>=dfn[nwp]&&dfn[le-1]<=dfn[nwp]+sz[nwp]-1)
        B[0].merge(le-1,le),B[1].merge(le,le-1),le=B[0].find(le);
    while(ri<n&&dfn[ri+1]>=dfn[nwp]&&dfn[ri+1]<=dfn[nwp]+sz[nwp]-1)
        B[1].merge(ri+1,ri),B[0].merge(ri,ri+1),ri=B[1].find(ri);
    if(le!=yl||ri!=yr)s[++cnts]=(segs){le,ri,dep[nwp]};
}
void dfs2(int x,int f){
    for(auto j:e[x])
        if(j!=f)dfs2(j,x);
    for(auto j:e[x]){
        if(j==f||j==hson[x])continue;
        rep(i,dfn[j],dfn[j]+sz[j]-1)
            merge(nw[i],x);
    }
    merge(x,x);
}
struct seg{
    int t[N*4];
    void build(int x,int le,int ri){
        t[x]=0;
        if(le==ri)return;
        int mid=(le+ri)>>1;
        build(ls(x),le,mid),build(rs(x),mid+1,ri);
    }
    void pushup(int x){
        t[x]=max(t[ls(x)],t[rs(x)]);
    }
    void modify(int x,int le,int ri,int p,int v){
        if(le==ri){
            t[x]=max(t[x],v);
            return;
        }
        int mid=(le+ri)>>1;
        if(p<=mid)modify(ls(x),le,mid,p,v);
        else modify(rs(x),mid+1,ri,p,v);
        pushup(x);
    }
    int query(int x,int le,int ri,int ql,int qr){
        if(ql<=le&&qr>=ri)return t[x];
        int mid=(le+ri)>>1,res=0;
        if(ql<=mid)res=max(res,query(ls(x),le,mid,ql,qr));
        if(qr>mid)res=max(res,query(rs(x),mid+1,ri,ql,qr));
        return res;
    }
}T;
vector<int>vq[N],vs[N];
int ans[N];
signed main(){
    read(n);
    rep(i,1,n-1){
        int x,y;
        read(x),read(y);
        e[x].push_back(y),e[y].push_back(x);
    }
    dfs1(1,0);
    rep(i,0,1)
        B[i].init();
    rep(i,1,n)
        s[++cnts]=(segs){i,i,dep[i]};
    dfs2(1,0);
    read(m);
    rep(i,1,m)
        read(q[i].l),read(q[i].r),read(q[i].k);
    //1.
    rep(i,1,cnts)
        vs[s[i].l].push_back(i);
    rep(i,1,m)
        vq[q[i].l].push_back(i);
    rep(i,1,n){
        for(auto j:vs[i])
            T.modify(1,1,n,s[j].r,s[j].v);
        for(auto j:vq[i])
            ans[j]=max(ans[j],T.query(1,1,n,q[j].r,n));
        vs[i].clear(),vq[i].clear();
    }
    //2.
    T.build(1,1,n);
    rep(i,1,cnts)
        vs[s[i].r-s[i].l+1].push_back(i);
    rep(i,1,m)
        vq[q[i].k].push_back(i);
    repp(i,n,1){
        for(auto j:vs[i])
            T.modify(1,1,n,s[j].r,s[j].v);
        for(auto j:vq[i])
            ans[j]=max(ans[j],T.query(1,1,n,q[j].l+q[j].k-1,q[j].r));
    }
    //3.
    T.build(1,1,n);
    repp(i,n,1){
        for(auto j:vs[i])
            T.modify(1,1,n,s[j].l,s[j].v);
        for(auto j:vq[i])
            ans[j]=max(ans[j],T.query(1,1,n,q[j].l,q[j].r-q[j].k+1));
    }
    rep(i,1,m)
        printf("%d\n",ans[i]);
    return 0;
}
```
