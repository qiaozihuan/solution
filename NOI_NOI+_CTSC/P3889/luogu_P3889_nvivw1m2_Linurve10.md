考虑枚举 $\gcd$，判断 $[l,r]$ 和 $[1,l)\cup (r,n]$ 能不能同时选出这个 $\gcd$ 的倍数。

设 $pos_{x,i}$ 表示 $x$ 从左往右第 $i$ 个倍数的位置，$x$ 的倍数一共有 $k$ 个，则 $x$ 可作为 $[l,r]$ 答案的条件是：

- $l>pos_{x,1}$ 或 $r<pos_{x,k}$。
- 有至少一个 $pos_{x,i}\in [l,r]$。

发现第一个条件也太难同时维护了，于是把它拆开，分别求 $l>pos_{x,1}$ 的答案和 $r<pos_{x,k}$ 的答案然后取个 $\max$。

发现两边是对称的，尝试维护前半部分。

先将询问按 $r$ 升序排序，从前向后遍历 $a$，枚举 $a_i$ 的因数，发现对于一个因数 $x$，设它第一次作为 $a_j$ 的因数，则 $l\in (j,i]$ 且 $r=i$ 的询问都是可以取到 $x$ 的。则设上一次 $x$ 作为 $a_k$ 的因数，用一个双指针枚举原序列和询问，每次用线段树对 $l$ 在 $(k,i]$ 内且 $r=i$ 的询问的原答案与 $x$ 取 $\max$，单点查询答案就行了。

右边一样的，按 $l$ 降序排，从右往左再做一遍即可，时间复杂度 $O(n\sqrt n \log n)$，预处理一下因数跑的飞快。

```
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=1e5+5;
int n,m;
int a[N],lst[N],ans[N];
vector<int> fac[N];
struct INTER{int l,r,id;}q[N];
struct node{int l,r,sum,lz;};
struct SEGTREE{
    node tree[N<<2];
    SEGTREE (){memset(tree,0,sizeof tree);}
    void upd(int rt){
        tree[rt].sum=max(tree[rt<<1].sum,tree[rt<<1|1].sum);
    }
    void pushd(int rt){
        tree[rt<<1].sum=max(tree[rt<<1].sum,tree[rt].lz);
        tree[rt<<1|1].sum=max(tree[rt<<1|1].sum,tree[rt].lz);
        tree[rt<<1].lz=max(tree[rt<<1].lz,tree[rt].lz);
        tree[rt<<1|1].lz=max(tree[rt<<1|1].lz,tree[rt].lz);
        tree[rt].lz=0;
    }
    void build(int rt,int l,int r){
        tree[rt].l=l,tree[rt].r=r;
        if(l==r) return tree[rt].sum=0,void();
        int mid=l+r>>1;
        build(rt<<1,l,mid);
        build(rt<<1|1,mid+1,r);
        upd(rt);
    }
    void change(int rt,int l,int r,int k){
        if(tree[rt].l==l&&tree[rt].r==r){
            tree[rt].sum=max(tree[rt].sum,k);
            tree[rt].lz=max(tree[rt].lz,k);
            return ;
        }
        if(tree[rt].lz) pushd(rt);
        if(r<=tree[rt<<1].r) change(rt<<1,l,r,k);
        else if(l>=tree[rt<<1|1].l) change(rt<<1|1,l,r,k);
        else change(rt<<1,l,tree[rt<<1].r,k),change(rt<<1|1,tree[rt<<1|1].l,r,k);
        upd(rt);
    }
    int query(int rt,int x){
        if(tree[rt].l==tree[rt].r) return tree[rt].sum;
        if(tree[rt].lz) pushd(rt);
        if(x<=tree[rt<<1].r) return query(rt<<1,x);
        else return query(rt<<1|1,x);
    }
}T;
bool cmp(INTER x,INTER y){return x.r<y.r;}
bool cmp1(INTER x,INTER y){return x.l>y.l;}
signed main(){
    for(int i=1;i<=N-5;i++){
        for(int j=i;j<=N-5;j+=i) fac[j].push_back(i);
    }
    scanf("%lld",&n);
    for(int i=1;i<=n;i++) scanf("%lld",&a[i]);
    scanf("%lld",&m);
    for(int i=1;i<=m;i++) scanf("%lld%lld",&q[i].l,&q[i].r),q[i].id=i;
    sort(q+1,q+m+1,cmp);
    T.build(1,1,n);
    int now=0;
    for(int i=1;i<=m;i++){
        while(now<q[i].r){
            now++;
            for(int x:fac[a[now]]){
                if(lst[x]) T.change(1,lst[x]+1,now,x);
                lst[x]=now;
            }
        }
        ans[q[i].id]=T.query(1,q[i].l);
    }
    memset(lst,0,sizeof lst);
    memset(T.tree,0,sizeof T.tree);
    sort(q+1,q+m+1,cmp1);
    T.build(1,1,n);
    now=n+1;
    for(int i=1;i<=m;i++){
        while(now>q[i].l){
            now--;
            for(int x:fac[a[now]]){
                if(lst[x]) T.change(1,now,lst[x]-1,x);
                lst[x]=now;
            }
        }
        ans[q[i].id]=max(ans[q[i].id],T.query(1,q[i].r));
    }
    for(int i=1;i<=m;i++) printf("%lld\n",ans[i]);
    return 0;
}
```
