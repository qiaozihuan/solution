首先你需要读对题目，不然就可能像我一样激情罚坐两小时。

如果存在一条路径 $(u,v)$，那么必然会存在 $(u,v+1)$（不然 $(u,v)$ 一定会作为 $(u,v+1)$ 下标的子区间被删掉）。于是考虑记 $\text{nxt}_i$ 表示最小的 $j$，满足当前存在 $(i,j)$ 这条路径。

那么一次修改 $[l,r]$，相当于是在对 $\text{nxt}_{l\sim r}$ 做对 $r+1$ 取 max。你可能说这不是直接 segment tree beats？但是注意到，$\text{nxt}_i$ 这东西明显是单调不降的！！！所以可以直接线段树二分后做区间覆盖。

然后考虑对于 $(l,r)$ 的答案是什么样的。我们相当于要找到一个权值最小的路径 $(x,y)$ 满足 $x\le l<r\le y$，那枚举左端点 $i$，右端点即为 $r$ 和 $\text{nxt}_i$ 取 max。于是答案可以表示为 $\min\limits_{i=1}^l\{p_{\max(\text{nxt}_i,r)}-p_i\}$。

这个东西的话，我们可以用线段树维护 $p_{\text{nxt}_i}-p_i$，然后查询时线段树二分出来一个最大的 $p$ 满足 $\text{nxt}_p<r$（这东西和修改时做的二分几乎一样！），然后在线段树上查询 $[p+1,y]$ 的 min，最后再和 $p_r-p_{\min(p,l)}$ 取 min 即可。

```cpp
#include<bits/stdc++.h>
#define N 100005
#define ll long long
#define mod 
#define inf (int)2e9
using namespace std;

int n,m,p[N];
struct segt{
    #define mid (l+r>>1)
    #define lc (mid<<1)
    #define rc (mid<<1|1)
    struct node{
        int nxt,res,tag;
    }sgt[N<<1];

    void upd(node &x,node y,node z)
    {
        x.nxt=min(y.nxt,z.nxt);
        x.res=min(y.res,z.res);
    }

    void build(int i,int l,int r)
    {
        sgt[i].tag=-1;
        if(l>=r)
        {
            sgt[i].nxt=r+1;
            sgt[i].res=p[r+1]-p[r];
            return;
        }
        build(lc,l,mid);
        build(rc,mid+1,r);
        upd(sgt[i],sgt[lc],sgt[rc]);
    }

    void psd(int i,int l,int r)
    {
        int d=sgt[i].tag;
        sgt[i].tag=-1;
        sgt[lc].nxt=sgt[lc].tag=sgt[rc].nxt=sgt[rc].tag=d;
        sgt[lc].res=p[d]-p[mid];
        sgt[rc].res=p[d]-p[r];
    }

    void mdf(int i,int l,int r,int x,int y,int d)
    {
        if(x<=l&&r<=y)
        {
            sgt[i].nxt=sgt[i].tag=d;
            sgt[i].res=p[d]-p[r];
            return;
        }
        if(~sgt[i].tag) psd(i,l,r);
        if(x<=mid) mdf(lc,l,mid,x,y,d);
        if(y>mid) mdf(rc,mid+1,r,x,y,d);
        upd(sgt[i],sgt[lc],sgt[rc]);
    }

    int qrypos(int i,int l,int r,int x)
    {
        if(sgt[i].nxt>x) return 0;
        if(l>=r) return r;
        if(~sgt[i].tag) psd(i,l,r);
        return sgt[rc].nxt<=x?qrypos(rc,mid+1,r,x):qrypos(lc,l,mid,x);
    }

    int qrymin(int i,int l,int r,int x,int y)
    {
        if(x<=l&&r<=y) return sgt[i].res;
        if(~sgt[i].tag) psd(i,l,r);
        int res=inf;
        if(x<=mid) res=min(res,qrymin(lc,l,mid,x,y));
        if(y>mid) res=min(res,qrymin(rc,mid+1,r,x,y));
        return res;
    }
}sgt;

void sol()
{
    cin>>n>>m;
    p[n+1]=inf;
    for(int i=1;i<=n;i++) cin>>p[i];
    sgt.build(1,1,n);
    while(m--)
    {
        int op,x,y;
        cin>>op>>x>>y;
        if(op<2)
        {
            int pos=sgt.qrypos(1,1,n,y);
            if(x<=pos) sgt.mdf(1,1,n,x,pos,y+1);
            continue;
        }
        int ans=1e9,pos=sgt.qrypos(1,1,n,y);
        if(pos<x) ans=min(ans,sgt.qrymin(1,1,n,pos+1,x));
        if(pos) ans=min(ans,p[y]-p[min(pos,x)]);
        cout<<(ans==(int)1e9?-1:ans)<<'\n';
    }
}

int main()
{
    //freopen(".in","r",stdin);
    //freopen(".out","w",stdout);
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    int t;
    cin>>t;
    while(t--) sol();
    return 0;
}
```
