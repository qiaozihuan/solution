非常简单数据结构题。

我们称 $1$ 操作中的所有区间叫做“停开区间”。

显然，如果一个“停开区间”包含另一个“停开区间”，那么被包含的完全没用。所以，当将它们按左端点升序排序时，右端点也是升序的。

于是我们可以记录 $maxr_i$ 表示，“停开区间”的左端点不超过 $i$ 时，右端点最大是多少。这是判断区间包含等问题的经典套路，若现在有一个区间 $[l,r]$，若 $maxl_l\ge r$，就能说明该区间被包含。

由于 $p$ 是单调的，所以从同一个起点出发，终点离起点越近越好，不难发现以 $i$ 为起点，最近能到达的终点就是 $maxl_i+1$。

所以思路就出来了：修改时，由于 $maxr$ 单调，直接在线段树上二分并区间推平更改 $maxr$ 即可，同时维护以 $i$ 作为起点时距离 $p_{maxr_i+1}-p_i$。询问区间 $[l,r]$ 时，直接查询距离最小值即可。

细节可以看代码。

```cpp
#include<iostream>
#define int long
using namespace std;
int t,n,m;
const int nr=1e5+10;
int a[nr];
struct seg
{
    int maxr[nr<<2],minn[nr<<2],lazy1[nr<<2];
    void pushup(int x)
    {
        maxr[x]=max(maxr[x*2],maxr[x*2+1]);
        minn[x]=min(minn[x*2],minn[x*2+1]);
    }
    void build(int x,int l,int r)
    {
        maxr[x]=0,minn[x]=2e9,lazy1[x]=0;
        if(l==r)return;
        int mid=(l+r)/2;
        build(x*2,l,mid);
        build(x*2+1,mid+1,r);
        pushup(x);
    }
    void pushdown(int x,int l,int r)
    {
        int mid=(l+r)/2;
        if(lazy1[x])
        {
            maxr[x*2]=lazy1[x*2]=maxr[x*2+1]=lazy1[x*2+1]=lazy1[x];
            minn[x*2]=a[lazy1[x]+1]-a[mid];
            minn[x*2+1]=a[lazy1[x]+1]-a[r];
            lazy1[x]=0;
        }
    }
    void modify(int x,int l,int r,int L,int R,int p)
    {
        if(L<=l&&R>=r)
        {
            maxr[x]=lazy1[x]=p,minn[x]=a[p+1]-a[r];
            return;
        }
        pushdown(x,l,r);
        int mid=(l+r)/2;
        if(L<=mid)modify(x*2,l,mid,L,R,p);
        if(R>mid)modify(x*2+1,mid+1,r,L,R,p);
        pushup(x);
    }
    int ub(int x,int l,int r,int k)
    {
        if(maxr[x]<=k)return n+1;
        if(l==r)return l;
        pushdown(x,l,r);
        int mid=(l+r)/2;
        if(maxr[x*2]>k)return ub(x*2,l,mid,k);
        return ub(x*2+1,mid+1,r,k);
    }
    int query(int x,int l,int r,int L,int R)
    {
        if(L<=l&&R>=r)return minn[x];
        pushdown(x,l,r);
        int mid=(l+r)/2,ret=2e9;
        if(L<=mid)ret=min(ret,query(x*2,l,mid,L,R));
        if(R>mid)ret=min(ret,query(x*2+1,mid+1,r,L,R));
        return ret;
    }
    int find(int x,int l,int r,int p)
    {
        if(l==p&&r==p)return maxr[x];
        pushdown(x,l,r);
        int mid=(l+r)/2;
        if(p<=mid)return find(x*2,l,mid,p);
        else return find(x*2+1,mid+1,r,p);
    }
}tr;
signed main()
{
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    cin>>t;
    while(t--)
    {
        cin>>n>>m;
        for(int i=1;i<=n;i++)cin>>a[i];
        a[0]=-1e9,a[n+1]=2e9;
        tr.build(1,1,n);
        while(m--)
        {
            int op,l,r;
            cin>>op>>l>>r;
            if(op==1)
            {
                int pos=tr.ub(1,1,n,r);
                if(pos>l)tr.modify(1,1,n,l,pos-1,r);
            }
            else
            {
                int pos=tr.ub(1,1,n,r-1);
                if(pos<=l)
                {
                    int ans1=tr.query(1,1,n,pos,l);
                    int ans2=a[r]-a[pos-1];
                    int ans=min(ans1,ans2);
                    if(ans<1e9)cout<<ans<<'\n';
                    else cout<<-1<<'\n';
                }
                else cout<<a[r]-a[l]<<'\n';
            }
        }
    }
    return 0;
}
```
