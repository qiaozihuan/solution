赛时差点场切，其实只需要几个观察。
## Description
[传送门](https://www.luogu.com.cn/problem/P14255)

## Solution
首先注意到对每个位置 $i$，它可以到达的位置必然是一段后缀 $[a_i,n]$，使用数据结构维护这个 $a_i$。

需要实现两种操作：
1. 对所有 $i \in[x,y]$，令 $a_i=\max(a_i,y+1)$。
2. 求 $\min_{i=1}^{x}{\max(p_y-p_i,p_{a_i}-p_i)}$。

那么由于每个 $a_i$ 随时间流逝均单调不降且初始时 $a_i=i+1$，操作 $1$ 和对后缀 $[x,n]$ 进行操作等价。由此易得数组 $a_i$ 随 $i$ 增大单调不降。

这样把 max 就转成了区间赋值操作，使用线段树维护 $a_i$ 和 $p_{a_i}-p_i$。操作 $1$ 时线段树上二分出需要更新的区间，在对应节点上打个标记。由于 $p$ 单调上升，pushdown 是 $O(1)$ 的。操作 $2$ 亦需使用二分，将所求区间分为两部分分别求解。

复杂度 $O(n \log n)$。需要读入优化。

## Code
```cpp
#include<bits/stdc++.h>
#define int long long
#define inf 1e18
using namespace std;
const int N=1e5+10;
int n,m,p[N];

#define lc x<<1
#define rc x<<1|1
#define mid ((l+r)>>1)
struct segtree  //注意 smin 和 val 不要写混
{
    int val[N<<2],smin[N<<2],tag[N<<2];
    void pushup(int x){val[x]=min(val[lc],val[rc]),smin[x]=min(smin[lc],smin[rc]);}
    void upd(int x,int v,int l,int r)
    {
        smin[x]=v;
        val[x]=p[v]-p[r];
        tag[x]=v;
    }
    void pushdown(int x,int l,int r)
    {
        if(tag[x]==0)return;
        upd(lc,tag[x],l,mid);
        upd(rc,tag[x],mid+1,r);
        tag[x]=0;
    }
    void build(int x,int l,int r)
    {
        val[x]=tag[x]=0;
        if(l==r)
        {
            val[x]=p[l+1]-p[l];
            smin[x]=l+1;
            return;
        }
        build(lc,l,mid);
        build(rc,mid+1,r);
        pushup(x);
    }
    void update(int x,int l,int r,int L,int R,int v)
    {
        if(L<=l&&r<=R)return upd(x,v,l,r);
        pushdown(x,l,r);
        if(L<=mid)update(lc,l,mid,L,R,v);
        if(mid+1<=R)update(rc,mid+1,r,L,R,v);
        pushup(x);
    }
    int querymin(int x,int l,int r,int L,int R)
    {
        if(L<=l&&r<=R)return val[x];
        pushdown(x,l,r);
        int res=inf;
        if(L<=mid)res=min(res,querymin(lc,l,mid,L,R));
        if(mid+1<=R)res=min(res,querymin(rc,mid+1,r,L,R));
        pushup(x);
        return res;
    }
    int getpos(int x,int l,int r,int v)
    {
        if(l==r)
        {
            if(smin[x]>=v)return l;
            return -1;
        }
        pushdown(x,l,r);
        if(smin[rc]>=v)
        {
            int res=getpos(lc,l,mid,v);
            if(res!=-1)return res;
            else return mid+1;
        }
        else return getpos(rc,mid+1,r,v);
    }
}tree;

void solve()
{
    cin>>n>>m;
    for(int i=1;i<=n;i++)cin>>p[i];
    p[n+1]=inf;
    tree.build(1,1,n);
    while(m--)
    {
        int opt,x,y;
        cin>>opt>>x>>y;
        if(opt==1)
        {
            int k=tree.getpos(1,1,n,y+1);
            if(k!=-1&&x<=k-1)tree.update(1,1,n,x,k-1,y+1);
        }
        else
        {
            int k=tree.getpos(1,1,n,y);
            if(k==-1||k>x)cout<<p[y]-p[x]<<"\n";
            else
            {
                int ans=inf;
                if(k>1)ans=p[y]-p[k-1];
                ans=min(ans,tree.querymin(1,1,n,k,x));
                if(ans>2e9)cout<<-1<<"\n";
                else cout<<ans<<"\n";
            }
        }
    }
}
signed main()
{
    ios::sync_with_stdio(false);
    cin.tie(0);
    cout.tie(0);
    int T;
    cin>>T;
    while(T--)solve();
    return 0;
}
``````
