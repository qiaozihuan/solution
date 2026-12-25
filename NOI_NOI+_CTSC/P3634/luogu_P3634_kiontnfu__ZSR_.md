### [P3634 [APIO2012] 守卫](https://www.luogu.com.cn/problem/P3634)

先考虑一些简单的情况。我们把所有确定没有忍者的位置扣掉，如果剩下的位置数量恰好为 $k$，那么它们全部都可以确定。不然的话，如果某个区间里只剩一个位置了，那么这个位置可以确定。

但是其他位置也有可以确定的，我们怎么判断呢？首先，不难发现，如果一个区间包含另一个区间，那么这个区间就可以删掉了，因为满足小区间必定就会满足大区间。这样的话剩下的所有区间满足左右端点同时递增，因为包含的已经被我们删掉了。

我们考虑什么情况下一个位置是必选的。显然当不选这个位置无解的时候这个位置就必选。好像是句废话，但是这道题的关键就在这里。当我们把所有确定没有忍者的位置扣掉后，就没有位置限制了，剩下的就只是数量限制，那么无解就只能是数量多了。因此我们就要用尽可能少的点覆盖所有线段，并且我们有上面的那个性质，所以直接贪心的每次取一条线段的右端点。对于一条线段的右端点，如果它被选择了，那么它有可能是确定的。这个时候我们就要看不选它能不能满足条件。根据贪心，在不选它的情况下选它前面一个位置一定是最优的。假设 $1$ 到 $i$ 的线段的右端点都小于 $r-1$，$j$ 到 $m$ 的右端点都大于 $r-1$，那么如果覆盖 $1$ 到 $i$ 所需的最少点数加上覆盖 $j$ 到 $m$ 所需的最小点数加一大于 $k$，那么说明无解，这个点就是确定的。

$i$ 和 $j$ 都可以二分找到，覆盖的最少点数可以通过预处理 $O(n)$ 求。具体的，我们令 $f_{i}$ 表示覆盖 $1$ 到 $i$ 所需的最小点数。如果上一个选取的位置小于 $l_{i}$，那么令 $f_{i}=f_{i-1}+1$，否则令 $f_{i}=f_{i-1}$。后缀同理，贪心选择左端点即可。

code
```
#include <bits/stdc++.h>
using namespace std;
const int N=1e5+10;
int n,k,m,cnt,tot,num;
int d[N],l[N],r[N],f[N],h[N],a[N],b[N],pos[N];
struct Guard{
    int l,r,c;
    bool operator< (const Guard &t) const
    {
        if (l==t.l) return r>t.r;
        return l<t.l;
    }
}g[N];
int main()
{
    scanf("%d%d%d",&n,&k,&m);
    for (int i=1;i<=m;++i)
    {
        scanf("%d%d%d",&g[i].l,&g[i].r,&g[i].c);
        if (!g[i].c) ++d[g[i].l],--d[g[i].r+1];
    }
    for (int i=1;i<=n;++i)
    {
        d[i]+=d[i-1];
        if (!d[i])
        {
            pos[++tot]=i;
            a[i]=b[i]=tot;
        }
    }
    if (tot==k)
    {
        for (int i=1;i<=tot;++i) printf("%d\n",pos[i]);
        return 0;
    }
    a[n+1]=n+1;
    for (int i=n;i>=1;--i) if (!a[i]) a[i]=a[i+1];
    b[0]=0;
    for (int i=1;i<=n;++i) if (!b[i]) b[i]=b[i-1];
    for (int i=1;i<=m;++i)
    {
        if (g[i].c)
        {
            ++num;
            g[num].l=a[g[i].l];
            g[num].r=b[g[i].r];
        }
    }
    sort(g+1,g+num+1);
    for (int i=1;i<=num;++i)
    {
        while (cnt&&l[cnt]<=g[i].l&&g[i].r<=r[cnt]) --cnt;
        ++cnt;
        l[cnt]=g[i].l,r[cnt]=g[i].r;
    }
    int last=0;
    for (int i=1;i<=cnt;++i)
    {
        if (last<l[i]) f[i]=f[i-1]+1,last=r[i];
        else f[i]=f[i-1];
    }
    last=n+1;
    for (int i=cnt;i>=1;--i)
    {
        if (last>r[i]) h[i]=h[i+1]+1,last=l[i];
        else h[i]=h[i+1];
    }
    bool flag=false;
    for (int i=1;i<=cnt;++i)
    {
        if (f[i]==f[i-1]) continue;
        if (l[i]==r[i])
        {
            flag=true;
            printf("%d\n",pos[r[i]]);
            continue;
        }
        int L=1,R=i-1,x=0;
        while (L<=R)
        {
            int mid=L+R>>1;
            if (r[mid]<r[i]-1) L=mid+1,x=mid;
            else R=mid-1;
        }
        L=i+1,R=cnt;
        int y=cnt+1;
        while (L<=R)
        {
            int mid=L+R>>1;
            if (l[mid]>r[i]-1) R=mid-1,y=mid;
            else L=mid+1;
        }
        if (f[x]+h[y]+1>k)
        {
            flag=true;
            printf("%d\n",pos[r[i]]);
        }
    }
    if (!flag) puts("-1");
    return 0;
}
```
