题意很简单，对于给定的图求出两条边，将这两条边删去后原图变为两个或三个连通块，如果为两个假设大小是 $S_1,S_2$ 那么答案为 $2S_1S_2$，如果是三个假设是 $S_1,S_2,S_3$ 那么答案为 $2S_1S_2+2S_2S_3+4S_1S_3$，对于第三项，因为从第一个连通块每个点都要经过两个被删去的边然后加上来回就是 $2\times 2=4$。

自然的想到 $\mathcal{O}(nm)$ 怎么做，考虑枚举删去哪条边，然后再求删掉边的桥，考虑判断一下枚举删掉的边是不是桥，如果是那么考虑对于对于两边都跑一遍寻找桥，然后计算答案取最大的就行了。

我们定义 $(i,i+1)$ 为第 $i$ 个切口，那么新加的路 $(a,b)$ 相当于覆盖 $[a,b)$ 这个区间所有的切口，一个切口为桥当且仅当这个切口的覆盖数为 $0$，而且容易发现只有切口可能成为桥。

那么我们删去两个边，有三种情况：

- 如果是一个切口一个新边，那么如果这个新边覆盖就会分为两个连通块，假设是第 $i$ 个切口，答案为 $2i(n-i)$。

- 如果是两条切口，假设切口为 $i,j$（$i<j$）分为两种情况，我们首先保证 $[i+1,j]$ 这些点没有边往外连，假设 $s=i-j$：

    - 如果左右还有相连，那么分为两个连通块，那么答案为 $2s(n-s)$。
    - 否则就是两个桥，那么分为三个连通块，答案为 $2is+2(n-j)s+4i(n-j)$。

还有个问题，我们怎么判断 $[i,j]$ 有没有边往外连呢？考虑线段树+扫描线。

:::info[具体的]
我们枚举 $r$ 对于所有 $a<b$ 的边：

- 如果 $r=a$ 对于所有右端点为 $r$ 的区间，含 $a$ 但不含 $b$，那么说明区间 $[1,a]$ 有边往外连，区间 $+1$。
- 如果 $r=b$ 对于所有右端点为 $r$ 的区间，含 $a$ 也含 $b$，那么我们要把 $[1,a]$ 减去 $1$。
- 如果 $r=b$ 对于所有右端点为 $r$ 的区间，可能不含 $a$ 但含 $b$ 所以区间 $[a+1,b]$ 加 $1$。
:::

知道线段树怎么处理了后，我们对于一条边假设 $cov_i$ 表示第 $i$ 个切口的覆盖数，如果我们确保 $[i,j]$ 没有边往外连，那么 $cov_{i-1}$ 是否大于 $0$ 就可以判断左右区间有没有相连。

容易发现，对于第一种情况，我们直接对于所有 $cov_i=1$ 的 $2i(n-i)$ 取最大的就行。

对于第三种，我们考虑找到两个桥 $i,j$ 满足  $cov_i=0,cov_j=0$，假设 $i,j$ 分为了三个集合 $S_1,S_2,S_3$ 那么容易发现 $2i(n-i)=2S_1(S_2+S_3)$ 而且 $2j(n-j)=2(S_1+S_2)S_3$ 相加刚好等于 $2S_1S_2+2S_2S_3+4S_1S_3$，所以统计两个最大的 $2i(n-i)$ 相加就行了。

对于第二种，答案为 $2s(n-s)$ 如果要答案最大显然 $s$ 越接近 $n-s$ 最好，也就是 $s=\frac{n}{2}$ 因为 $s=r-l+1$ 也就是 $r-l+1=\frac{n}{2}$ 因为确定了 $j$ 所以假设 $t=r-\frac{n}{2}+1$ 我们找最接近 $t$ 且满足条件的就行。我们分别在 $[2,\min\{r,t\}]$ 里找最大的与在 $[\max\{2,t+1\},r]$ 里找最小的。  

:::success[[Ac Code](https://www.luogu.com.cn/record/299995062)]
```cpp line-numbers
#include <bits/stdc++.h>
using namespace std;
#ifdef __linux__
#define gc getchar_unlocked
#define pc putchar_unlocked
#else
#define gc _getchar_nolock
#define pc _putchar_nolock
#endif
// #define int long long
#define ll long long
#define _ read<int>()
#define rint int
inline bool blank(const char &x)
{
    return !(x^13)||!(x^9)||!(x^32)||!(x^10);
}
template<class T>inline T read()
{
    T r=0,f=1;char c=gc();
    while(!isdigit(c))
    {
        if(c=='-') f=-1;
        c=gc();
    }
    while(isdigit(c)) r=(r<<1)+(r<<3)+(c^48),c=gc();
    return f*r;
}
inline void out(ll x)
{
    if(x<0) pc('-'),x=-x;
    if(x<10) pc(x+'0');
    else out(x/10),pc(x%10+'0');
}
inline void read(char &x)
{
    for(x=gc();(x^-1)&&blank(x);x=gc());
}
const int N=5e5+5,inf=11451419;
int n,cov[N],cs[N];
vector<int>ce[N];
ll ans;
struct Segment_tree
{
    struct node
    {
        int l,r,s,add;
    }tr[N<<2];  
    inline void build(rint u,rint l,rint r)
    {
        tr[u]={l,r,0,0};
        if(l==r) return ;
        rint mid=l+r>>1;
        build(u<<1,l,mid);
        build(u<<1|1,mid+1,r);
    }
    inline void pushup(rint u)
    {
        tr[u].s=min(tr[u<<1].s,tr[u<<1|1].s);
    }
    inline void apl(rint u,rint v)
    {
        tr[u].s+=v;
        tr[u].add+=v;
    }
    inline void pushdown(rint u)
    {
        if(tr[u].add)
        {
            apl(u<<1,tr[u].add);
            apl(u<<1|1,tr[u].add);
            tr[u].add=0;
        }   
    }
    inline void modify(rint u,rint l,rint r,rint v)
    {
        if(!u) return;
        if(l<=tr[u].l&&tr[u].r<=r)
        {
            apl(u,v);
            return;
        }
        pushdown(u);
        rint mid=tr[u].l+tr[u].r>>1;
        if(l<=mid) modify(u<<1,l,r,v);
        if(r>mid) modify(u<<1|1,l,r,v);
        pushup(u);
    }
    inline int findx(rint u,rint l,rint r)
    {
        if(l>r||r<tr[u].l||l>tr[u].r||tr[u].s>0||!u) return -inf;
        if(tr[u].l==tr[u].r) return tr[u].l;
        pushdown(u);
        rint mid=tr[u].l+tr[u].r>>1,ans=-inf;
        if(r>mid) ans=max(ans,findx(u<<1|1,l,r));
        if(ans!=-inf) return ans;
        if(l<=mid) return findx(u<<1,l,r);
        return -inf;
    }
    inline int findi(rint u,rint l,rint r)
    {
        if(l>r||r<tr[u].l||l>tr[u].r||tr[u].s>0||!u) return inf;
        if(tr[u].l==tr[u].r) return tr[u].l;
        pushdown(u);
        rint mid=tr[u].l+tr[u].r>>1,ans=inf;
        if(l<=mid) ans=min(ans,findi(u<<1,l,r));
        if(ans!=inf) return ans;
        if(r>mid) return findi(u<<1|1,l,r);
        return inf;
    }
}tr;

   

long long findEdges(int N, std::vector<int> A, std::vector<int> B)
{
    rint n=N,m=A.size();
    for(rint i=0,x,y;i<m;++i) 
    {
        x=A[i],y=B[i];
        if(x>y) swap(x,y);
        ++cov[x],--cov[y];
        ++cs[x];ce[y].push_back(x);
    }
    ll mx=0,mxx=0,t;
    for(rint i=1;i<=n;++i) 
    {
        cov[i]+=cov[i-1];
        t=2ll*i*1ll*(n-i);
        if(!cov[i]) 
        {
            if(mx<t) mxx=mx,mx=t;
            else if(mx>=t&&mxx<t) mxx=t;
        }
        else if(cov[i]==1) ans=max(ans,t);
    }
    ans=max(ans,mx+mxx);
    tr.build(1,1,n);
    for(rint r=1,t,l,L;r<=n;++r)
    {
        if(cs[r]) tr.modify(1,1,r,cs[r]);
        for(int x:ce[r])
        {
            tr.modify(1,1,x,-1);
            tr.modify(1,x+1,r,1);
        }
        if(r<2) continue;
        t=r-(n/2)+1,l=tr.findx(1,2,min(r,t)),L=tr.findi(1,max(2,t+1),r);
        if(l!=-inf) ans=max(ans,2ll*(r-l+1)*1ll*(n-r+l-1));
        if(L!=inf) ans=max(ans,2ll*(r-L+1)*1ll*(n-r+L-1));
    }
    return ans;
}//穗穗平安~
```
:::
