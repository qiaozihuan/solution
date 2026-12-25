不知道啥时候做的题目了，来补一个题解喵。

---

### 初步分析

首先，注意到这个修改操作是 __不升__ 的。所以说，我们对于 $u$ 是 __可能__ 可行的，那么就有一条从 $u$ 到 $v$ 的路径满足 $b_u=a_v$ 且从 $u$ 走向 $v$ 是不升的，即对于路径上所有边 $(x,y)$ 满足 $\min(a_x,a_y)\ge b_u$。

但是修改这样的话会导致路径上某些点 __无法__ 取得答案。修改一次过后大家的值都变成了 $b_u$，若对于点 $x$ 出现 $b_x>b_u$ 的情况，那么再怎么修改都不会取到答案，像这样的边和点我们是肯定不能用的，所以还有一条边的限制 $\max(b_x,b_y)\le b_u$。

当一个边集满足上面两条性质时，若有一个 $a_v=b_u$ 的节点 $v$ 和 $u$ 在同一个连通块内，则 $u$ 能够通过一些修改满足答案。那么显然，当 __所有__ $u$ 都能被满足时，我们就能通过操作得到目标。这启示我们可以通过 __并查集__ 维护。

### 完整解法

注意到 $1\le a_i,b_i\le n$，而且还通过并查集维护，不难想到应该使用 __线段树分治__。

我们考虑对 __颜色__ 进行分治，那么一条边 $(x,y)$ 出现的时间区间就是 $[\max(b_x,b_y),\min(a_x,a_y)]$，然后剩下的就是线段树分治加可撤销并查集的板子啦。

既然是板子，那就浅浅的讲一下吧喵：

既然是 __线段树分治__，那么肯定和线段树有关，实际上更像是一棵 __操作树__。举此题为例，我们需要维护时间维度上的联通信息，而且每一个都是一个 __区间__。我们可以利用线段树的思想，建立一个形似线段树的操作树，每一个节点维护 $[l,r]$ 时间的操作，然后有两个子节点分别维护 $[l,mid]$ 和 $[mid+1,r]$ 的操作。

那我们再利用一下线段树上 __区间修改__ 的知识，那么一个区间最多分摊到 $\log$ 个点上，那么总共有 $\mathcal O(m\log n)$ 个修改，是可以接受的。

__可撤销并查集__？那就是将普通并查集去掉 __路径压缩__，留下 __按秩合并__，将之前的操作存起来，删除的时候就很方便了，此时单次修改复杂度就是 $\mathcal O(\log n)$。

故此题的时间复杂度就是 $\mathcal O(m\log^2 n)$，轻松通过。

放一下我的代码：

```c++
#include<bits/stdc++.h>
using namespace std;

constexpr int N=2e5+5;
int t,n,m,u,v;
int a[N],b[N],tim[N],ans[N];
vector<int>va[N],vb[N];
class dsu{
public:
    int f[N],siz[N];
    stack<int>stk;
    void init(){ for(int i=1;i<=n;i++) f[i]=i,siz[i]=1; for(;!stk.empty();) stk.pop();}
    int find(int x){ return x==f[x]?x:find(f[x]);}
    void merge(int u,int v){
        u=find(u),v=find(v);
        if(u==v) return;
        if(siz[u]>siz[v]) swap(u,v);
        f[u]=v,siz[v]+=siz[u];
        stk.push(u);
    }
    void del(int tar){
        for(;stk.size()>tar;){
            int u=stk.top(); stk.pop();
            siz[f[u]]-=siz[u],f[u]=u;
        }
    }
}D;
class segment{
public:
    vector<pair<int,int> >tr[4*N];
    void build(int pos,int l,int r){
        tr[pos].clear();
        if(l==r) return;
        int mid=(l+r)>>1;
        build(2*pos,l,mid);
        build(2*pos+1,mid+1,r);
    }
    void update(int pos,int l,int r,int x,int y,int u,int v){
        if(x<=l&&r<=y) return tr[pos].push_back({u,v}),void();
        int mid=(l+r)>>1;
        if(x<=mid) update(2*pos,l,mid,x,y,u,v);
        if(y>mid) update(2*pos+1,mid+1,r,x,y,u,v);
    }
    void solve(int pos,int l,int r){
        int beg=D.stk.size();
        for(auto res:tr[pos]) D.merge(res.first,res.second);
        if(l==r){
            for(int i:va[l]) tim[D.find(i)]=l;
            for(int i:vb[l]) ans[i]=(tim[D.find(i)]==l);
        }
        else{
            int mid=(l+r)>>1;
            solve(2*pos,l,mid);
            solve(2*pos+1,mid+1,r);
        }
        D.del(beg);
    }
}T;

void init(){
    memset(ans,0,sizeof(ans));
    memset(tim,0,sizeof(tim));
    for(int i=1;i<=n;i++) va[i].clear(),vb[i].clear();
    D.init(); T.build(1,1,n);
}

int main(){
    ios::sync_with_stdio(false);
    cin.tie(0); cout.tie(0);
    cin>>t;
    for(;t--;){
        cin>>n>>m;
        init();
        for(int i=1;i<=n;i++) cin>>a[i],va[a[i]].push_back(i);
        for(int i=1;i<=n;i++) cin>>b[i],vb[b[i]].push_back(i);
        for(int i=1;i<=m;i++){
            cin>>u>>v;
            int l=max(b[u],b[v]),r=min(a[u],a[v]);
            if(l<=r) T.update(1,1,n,l,r,u,v);
        }
        T.solve(1,1,n);
        int f=1;
        for(int i=1;i<=n;i++) f&=ans[i];
        cout<<f<<endl;
    }
}
```

### 后记

线段树分治其实还挺好用，作为一种 __离线算法__，她还可以结合其他数据结构和算法来维护信息，例如平衡树，线段树，点分治这类。
