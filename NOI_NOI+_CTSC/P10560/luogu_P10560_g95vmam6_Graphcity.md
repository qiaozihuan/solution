显然需要考虑贪心做法。

考虑我们如果已经给某些位置放入了一些球，判断是否存在合法方案数。注意到一个位置放了一个编号（不是权值）为 $k$ 的球，就意味着它的子树所有球的编号 $\ge k$。

注意到这类似于判断二分图是否存在完美匹配，考虑 Hall 定理。对于任意一个后缀，这个后缀的球数量一定要大于等于所有可匹配位置被这个后缀包含的位置数量。换一个角度，也就是任意一个前缀，这个前缀的球数量一定要小于等于所有可匹配位置跟这个前缀有交的位置数量。

令 $h_i$ 表示跟 $1\sim i$ 这个前缀有交的位置数量减去 $i$ 的结果，初始 $h_i=n-i$。在位置 $x$ 放入编号为 $k$ 的球后，需要把 $h_{1\cdots k-1}$ 减去 $siz_x$。我们要求任意时刻 $h_i\ge 0$。

注意到字典序最小化的条件，我们按照从小往大的顺序依次考虑每个位置放什么球。考虑位置 $x$ 时，我们可以用线段树二分找到最大的满足 $h_i\ge siz_x$ 的前缀。

那么我们放入的球一定是在这个前缀内，且比 $fa_x$ 放入的球编号更大，权值最小的那一个。也可以使用线段树实现。总时间复杂度 $O(n\log n)$。注意在考虑 $x$ 之前要把父亲结点对应 $h$ 的前缀加上 $siz_x$，因为我们对于每个点只考虑最强的限制。

```cpp
#include<bits/stdc++.h>
#define For(i,a,b) for(int i=(a);i<=(b);++i)
#define Rof(i,a,b) for(int i=(a);i>=(b);--i)
using namespace std;
const int Maxn=5e5;

int n,fa[Maxn+5],h[Maxn+5],siz[Maxn+5],ans[Maxn+5];
int t[Maxn*4+5],mn[Maxn*4+5],tag[Maxn*4+5],id[Maxn+5];
#define ls(x) (x<<1)
#define rs(x) (x<<1|1)

inline void push_up(int p)
{t[p]=min(t[ls(p)],t[rs(p)]),mn[p]=min(mn[ls(p)],mn[rs(p)]);}
inline void mk(int p,int k) {t[p]-=k,tag[p]+=k;}
inline void push_down(int p)
{if(tag[p]) mk(ls(p),tag[p]),mk(rs(p),tag[p]),tag[p]=0;}
inline void Build(int l,int r,int p)
{
    if(l==r) {t[p]=n-l,mn[p]=h[l]; return;} int mid=(l+r)>>1;
    Build(l,mid,ls(p)),Build(mid+1,r,rs(p)),push_up(p);
}
inline void Modify(int nl,int nr,int l,int r,int p,int k)
{
    if(l>r) return; if(l<=nl && nr<=r) {mk(p,k); return;}
    int mid=(nl+nr)>>1; push_down(p);
    if(l<=mid) Modify(nl,mid,l,r,ls(p),k);
    if(r>mid) Modify(mid+1,nr,l,r,rs(p),k); push_up(p);
}
inline void Insert(int l,int r,int p,int k)
{
    if(l==r) {mn[p]=n+5; return;} int mid=(l+r)>>1; push_down(p);
    if(k<=mid) Insert(l,mid,ls(p),k); else Insert(mid+1,r,rs(p),k); push_up(p);
}
inline int Count(int nl,int nr,int l,int r,int p)
{
    if(l<=nl && nr<=r) return mn[p];
    int mid=(nl+nr)>>1,res=n+5; push_down(p);
    if(l<=mid) res=min(res,Count(nl,mid,l,r,ls(p)));
    if(r>mid) res=min(res,Count(mid+1,nr,l,r,rs(p)));
    return res;
}
inline int Find(int l,int r,int p,int k)
{
    if(l==r) return (t[p]<k?0:l);
    int mid=(l+r)>>1,res=0; push_down(p);
    if(t[ls(p)]>=k) res=Find(mid+1,r,rs(p),k);
    if(res) return res; else return Find(l,mid,ls(p),k);
}

int main()
{
    cin>>n; For(i,1,n) cin>>h[i],id[h[i]]=i;
    For(i,1,n-1)
    {
        int a,b; cin>>a>>b;
        if(a>b) swap(a,b); fa[b]=a;
    } Build(1,n,1);
    Rof(i,n,1) siz[i]++,siz[fa[i]]+=siz[i];
    For(i,1,n)
    {
        if(fa[i]) Modify(1,n,1,ans[fa[i]]-1,1,-siz[i]);
        int p=min(n,Find(1,n,1,siz[i])+1);
        ans[i]=id[Count(1,n,ans[fa[i]]+1,p,1)],Insert(1,n,1,ans[i]);
        Modify(1,n,1,ans[i]-1,1,siz[i]);
    }
    For(i,1,n) printf("%d ",h[ans[i]]); printf("\n");
    return 0;
}
```
