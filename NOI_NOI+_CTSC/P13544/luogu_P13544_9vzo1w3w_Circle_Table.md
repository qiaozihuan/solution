[题目传送门](https://www.luogu.com.cn/problem/P13544)

[欢迎来博客园阅读喵~](https://www.cnblogs.com/Circle-Table/articles/23777144)

## 题意

三排数字。左上角走到右下角，只能向右或向下。中间一排没有解锁，但是给你 $q$ 组解锁方案，意义是解锁 $[l,r]$ 需要花费 $k$。中间一排只能走解锁的部分。

一条路径的分数就是走过的数字之和减去解锁用的花费之和。求最大分数。

后文记 $s_{i,j} = \sum_{t=1}^j a_{i,t}$ 代表第 $i$ 行 $1 \sim j$ 的前缀和。

## 思路

一个路径有两个关键点，就是往下走的两步，分别叫做 $1 \rightarrow 2$ 和 $2\rightarrow 3$ 吧。

暴力来看可以枚举这两步的位置，枚举位置之后再考虑用什么方案解锁。我们发现解锁的区间一定是一个连续的，不然显然有一个区间不会被走到，不会产生任何作用。所以考虑区间之间的关系，在区间之间转移。

我们把两步分开考虑。

### $1 \rightarrow 2$

这一步应该在位置 $i$。假如 $i,j$ 不属于同一个区间，那这一段最后一定会跨过一个区间的右端点然后进入最右边区间。

终点及其右边不应该存在两个右端点，否则必定可以删掉左端点更靠右的那个，同时使得该路径仍然合法。

我们发现可以从前一个区间的右端点过来，所以如果把信息存在右端点上，转移是方便的。

于是我们对一个区间 $[l,r]$，讨论 $i,j$ 关于该区间的位置关系：

1. 假如 $i,j$ 不都属于这一个区间，那就找能和该区间相连的右端点，也就是落在 $[l-1,r-1]$ 这一段的右端点。
2. 假如 $i,j$ 都属于这一个区间，那就直接 $1 \rightarrow 2$，从第一行转移过来。

我们记 $f_i$ 为到达中间一行第 $i$ 个点的时候的最大分数。

对这两种情况，对应的分数应该是：

1. $\displaystyle \max_{l-1 \leq i \leq r-1}(s_{2,r}-s_{2,i}+f_i)-k = \max_{l-1 \leq i \leq r-1}(f_i-s_{2,i})+s_{2,r}-k$

2. $\displaystyle \max_{l \leq i \leq r}(s_{2,r}-s_{2,i-1}+s_{1,i})-k =\max_{l \leq i \leq r}(s_{1,i}-s_{2,i-1})+s_{2,r}-k$

这两个答案都是一个区间最值问题，其实可以用 ST 表做。~~但是我一开始没想过来~~我直接上了两棵线段树，维护区间最大值，为了求第一个答案支持一下单点修改就可以了。

维护这两个答案后将 $f_r$ 对他们 `chkmax` 即可。

### $2\rightarrow 3$

考虑到 $1 \rightarrow 2$ 的转移把所有信息都存在了右端点上，但是 $2\rightarrow 3$ 不一定非得在一个区间的右端点，于是还是类似前面的，讨论 $i,j$ 关于某个区间的位置关系。对于一个区间 $[l,r]$：

1. 假如 $i,j$ 不都属于这一个区间，那就找能和该区间相连的右端点，也就是落在 $[l-1,r-1]$ 这一段的右端点，然后从前面的区间转移进这里的区间。这就是前面求 $f$ 数组的原因。
2. 假如 $i,j$ 都属于这一个区间，那就直接在这个区间内 $1 \rightarrow 2 \rightarrow \cdots \rightarrow 3$，只用开这一个区间解决所有问题。

写出转移方程，这里就综合考虑 $i,j$ 了。

1. $\displaystyle \max_{l-1 \leq i \leq j \leq r}(f_i+s_{2,j}-s_{2,i}+s_{3,n}-s_{3,j-1})-k = \max_{l-1 \leq i \leq j \leq r}[(f_i-s_{2,i})+(s_{2,j}-s_{3,j-1})]+s_{3,n}-k$

2. $\displaystyle \max_{l \leq i \leq j \leq r}(s_{1,i}+s_{2,j}-s_{2,i-1}+s_{3,n}-s_{3,j-1})-k = \max_{l \leq i \leq j \leq r}[(s_{1,i}-s_{2,i-1})+(s_{2,j}-s_{3,j-1})]+s_{3,n}-k$

可以看到这是两个 $\displaystyle \max_{l \leq i \leq j \leq r} a_i+b_j$ 的形式。需要支持区间查询，于是我们维护每一个区间的 $max_a,max_b,ans$。

这个时候合并两个区间时 $max_a,max_b$ 都可以正常做，$ans$ 不仅可以从两个子区间传上来，还可以从 $max_{a,ls}+max_{b,rs}$ 传上来。因此修改一下 `pushup` 和 `query` 部分就可以了。

所以你把所有的区间按这种方式这么跑一遍，把最终答案对每次跑出来的东西 `chkmax` 就做完了。

:::success[代码]

```cpp
#include <bits/stdc++.h>
#define ls u<<1
#define rs u<<1|1
#define fi first
#define se second
#define loop(i,a,b) for(int i=(a);i<=(int)(b);i++)
#define rloop(i,a,b) for(int i=(a);i>=(int)(b);i--)
#define lowbit(x) ((x)&(-(x)))
using namespace std;
typedef long long ll;
typedef double db;
typedef pair<int,int> pii;

const int N=5e5+5;
const int mod=1e9+7;
const ll inf=1e18;

int n,m;
ll a[5][N],s[5][N];
ll f[N],ans;
struct node{
    int L,R;
    ll k;
}q[N];
bool cmp(node u,node v){
    if(u.R==v.R)return u.L<v.L;
    return u.R<v.R;
}
struct Seg1{
    int l,r;
    ll x;
};
struct SegTree1{
    Seg1 tr[N<<2];
    void pushup(int u){
        tr[u].x=max(tr[ls].x,tr[rs].x);
        return;
    }
    void build(int u,int l,int r){
        tr[u].l=l,tr[u].r=r;
        if(l==r){
            tr[u].x=-inf;
            return;
        }
        int mid=(l+r)>>1;
        build(ls,l,mid),build(rs,mid+1,r);
        pushup(u);
        return;
    }
    void update(int u,int pos,ll d){
        int l=tr[u].l,r=tr[u].r;
        if(l==pos&&r==pos){
            tr[u].x=max(tr[u].x,d);
            return;
        }
        int mid=(l+r)>>1;
        if(pos<=mid)update(ls,pos,d);
        if(mid<pos)update(rs,pos,d);
        pushup(u);
        return;
    }
    ll query(int u,int L,int R){
        int l=tr[u].l,r=tr[u].r;
        if(L<=l&&r<=R)return tr[u].x;
        int mid=(l+r)>>1;
        ll res=-inf;
        if(L<=mid)res=max(res,query(ls,L,R));
        if(mid<R)res=max(res,query(rs,L,R));
        return res;
    }
}sgt1,sgt2;
struct Seg2{
    int l,r;
    ll maxa,maxb,ans;
};
struct SegTree2{
    Seg2 tr[N<<2];
    Seg2 merge(Seg2 u,Seg2 v){
        Seg2 res={u.l,v.r,-inf,-inf,-inf};
        res.maxa=max(u.maxa,v.maxa);
        res.maxb=max(u.maxb,v.maxb);
        res.ans=max(u.maxa+v.maxb,max(u.ans,v.ans));
        return res;
    }
    void pushup(int u){
        tr[u]=merge(tr[ls],tr[rs]);
        return;
    }
    void build(int u,int l,int r){
        tr[u].l=l,tr[u].r=r;
        if(l==r){
            tr[u].maxa=tr[u].maxb=-inf;
            tr[u].ans=tr[u].maxa=tr[u].maxb;
            return;
        }
        int mid=(l+r)>>1;
        build(ls,l,mid),build(rs,mid+1,r);
        pushup(u);
        return;
    }
    void update(int u,int pos,pair<ll,ll> d){
        int l=tr[u].l,r=tr[u].r;
        if(l==pos&&r==pos){
            tr[u].maxa=max(tr[u].maxa,d.fi);
            tr[u].maxb=max(tr[u].maxb,d.se);
            tr[u].ans=max(tr[u].ans,tr[u].maxa+tr[u].maxb);
            return;
        }
        int mid=(l+r)>>1;
        if(pos<=mid)update(ls,pos,d);
        if(mid<pos)update(rs,pos,d);
        pushup(u);
        return;
    }
    Seg2 query(int u,int L,int R){
        int l=tr[u].l,r=tr[u].r;
        if(L<=l&&r<=R)return tr[u];
        int mid=(l+r)>>1;
        Seg2 res={l,r,-inf,-inf,-inf};
        if(L<=mid)res=merge(res,query(ls,L,R));
        if(mid<R)res=merge(res,query(rs,L,R));
        return res;
    }
}sgt3,sgt4;

int main(){
    ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
    cin>>n>>m;
    loop(j,1,3)loop(i,1,n)cin>>a[j][i],s[j][i]=s[j][i-1]+a[j][i];
    loop(i,1,m)cin>>q[i].L>>q[i].R>>q[i].k;
    sort(q+1,q+1+m,cmp);
    sgt1.build(1,1,n),sgt2.build(1,1,n);
    loop(i,1,n){
        f[i]=-inf;
        sgt2.update(1,i,s[1][i]-s[2][i-1]);
    }
    loop(i,1,m){
        int l=q[i].L,r=q[i].R;
        if(r>1)f[r]=max(f[r],s[2][r]+sgt1.query(1,max(1,l-1),r-1)-q[i].k);
        f[r]=max(f[r],s[2][r]+sgt2.query(1,l,r)-q[i].k);
        sgt1.update(1,r,f[r]-s[2][r]);
    }
    sgt3.build(1,1,n),sgt4.build(1,1,n);
    ans=-inf;
    loop(i,1,n){
        sgt3.update(1,i,{f[i]-s[2][i],s[2][i]-s[3][i-1]});
        sgt4.update(1,i,{s[1][i]-s[2][i-1],s[2][i]-s[3][i-1]});
    }
    loop(i,1,m){
        int l=q[i].L,r=q[i].R;
        ans=max(ans,s[3][n]+sgt3.query(1,max(1,l-1),r).ans-q[i].k);
        ans=max(ans,s[3][n]+sgt4.query(1,l,r).ans-q[i].k);
    }
    cout<<ans<<'\n';
    return 0;
}
```

:::

完结撒花喵~
