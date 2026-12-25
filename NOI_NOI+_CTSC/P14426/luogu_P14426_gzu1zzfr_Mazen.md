### 提供一种新思路：线段树单侧递归

例题：P4198 楼房重建。

这里只讲如何转化，楼房重建的具体思路及实现方式可以去看 P4198 题解。

我们先考虑固定左下角的点，然后计算有多少个点是符合要求的右上角的点。

不难发现符合要求的点的纵坐标一定大于左下角的点的纵坐标，这提示我们可以按纵坐标从大到小向平面中加点，那么每次操作只需考虑已加入平面的点。

这样就有一种 $O(n^2)$ 的做法：按横坐标从小到大扫描横坐标大于左下角点的已加入的点，若该点的纵坐标小于之前的点则该点是合法的。

这一点很容易证明，考虑反证：若某一点的纵坐标不为前缀最小值，则之前的纵坐标最小的点一定会出现在该点与左下角点围成的矩形中，这是不合法的。

此时，我们用一个极大值减去纵坐标，相当于将平面以 x 轴为对称轴做对称，然后向上平移，就会发现这是查询一个序列的后缀中是前缀最大值的元素的个数，转化为楼房重建。

具体地，将每个点的横坐标离散化，用一个极大值减去纵坐标后按从小到大排序，每次查询一个后缀中是前缀最大值的元素的个数，再插入该点的纵坐标，复杂度 $O(n \log ^2n)$。

代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define all(x) x.begin(),x.end()
#define pii pair<int,int>
#define x first
#define y second
#define ls (u<<1)
#define rs (u<<1|1)
#define mid (l+r>>1)
int const N=2e5+5,INF=2e9;
int n,ans,ma[N<<2],tr[N<<2],h[N],an,mx;
pii dot[N];
vector<int> g;
int update(int mal,int u,int l,int r)
{
    if(mal>ma[u])
        return 0;
    if(mal<h[l])
        return tr[u];
    if(l==r)
        return 1;
    if(mal>ma[ls])
        return update(mal,rs,mid+1,r);
    return update(mal,ls,l,mid)+tr[u]-tr[ls];
}
void pushup(int u,int l,int r)
{
    ma[u]=max(ma[ls],ma[rs]);
    tr[u]=tr[ls]+update(ma[ls],rs,mid+1,r);
}
void build(int u,int l,int r)
{
    if(l==r)
    {
        ma[u]=h[l]=-INF;
        tr[u]=0;
        return;
    }
    build(ls,l,mid);
    build(rs,mid+1,r);
    pushup(u,l,r);
}
void modify(int u,int l,int r,int x)
{
    if(l==r)
    {
        ma[u]=h[x];
        tr[u]=1;
        return;
    }
    if(x<=mid)
        modify(ls,l,mid,x);
    else
        modify(rs,mid+1,r,x);
    pushup(u,l,r);
}
void query(int u,int l,int r,int L,int R)
{
    if(L<=l&&r<=R)
    {
        an+=update(mx,u,l,r);
        mx=max(mx,ma[u]);
        return;
    }
    if(L<=mid)
        query(ls,l,mid,L,R);
    if(mid<R)
        query(rs,mid+1,r,L,R);
}
signed main()
{
//    freopen("point.in","r",stdin);
//    freopen("point.out","w",stdout);
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    cin>>n;
    for(int i=1;i<=n;i++)
        cin>>dot[i].x>>dot[i].y,g.emplace_back(dot[i].x);
    sort(dot+1,dot+n+1,[](pii a,pii b){return a.y>b.y;});
    sort(all(g));
    g.erase(unique(all(g)),g.end());
    for(int i=1;i<=n;i++)
        dot[i].x=lower_bound(all(g),dot[i].x)-g.begin()+1;
    for(int i=1;i<=n;i++)
        dot[i].y=INF-dot[i].y;
    build(1,1,n);
    for(int i=1;i<=n;i++)
    {
        an=mx=0;
        query(1,1,n,dot[i].x,n);
        ans+=an;
        h[dot[i].x]=dot[i].y;
        modify(1,1,n,dot[i].x);
    }
    cout<<ans;
    return 0;
}
```

模拟赛 T3，赛时忘了楼房重建具体实现了，复杂度炸了，只拿了暴力分。
