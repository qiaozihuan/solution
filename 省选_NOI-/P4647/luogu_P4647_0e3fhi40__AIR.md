一个显而易见的性质是：最终答案与船杆排序顺序无关，就不证明了。

明白了这一点后，我们就可以先对 $h$ 按照从小到大的顺序进行排序。

将 $h_i$ 小的杆放在前面，后面的杆就有更多的选择余地。

接下来考虑如何放置帆。

令 $T_i$ 表示 $i$ 高度上的船帆个数。

则最终答案 $Ans=\sum_{i=1}^{maxh}\frac{T_i\times(T_i-1)}{2}$，其中 $maxh$ 表示杆子的最大高度。

由于平方级的增长是一级大于一级的，所以我们不难想到均摊所有 $T_i$，使所有 $T_i$ 尽量接近的贪心方法，这显然也是正确的。

但是问题是，应该如何维护 $T$ 序列中的前 $k$ 小值呢？如果是单纯扫描，会TLE到飞起。

考虑优化，将 $T$ 从大到小排序，那我们的操作就相当于给队尾的某些值不停 $+1$ ，但这样子可能会破坏掉 $T$ 序列的单调性。

结合一组数据观察，设 $ T={\{6,6,5,4,4,3,3,3,2,2}\} $，当前的 $k_i=4$ 。

那么操作后的序列就是 $ T={\{6,6,5,4,4,4,4,3,3,3}\} $，观察后发现，实际被修改的只有两个区间。

令 $[L,R]$ 表示 $T$ 中第 $h_i-k_i+1$ 大的值所被包含（即出现）的区间。

那么更改的区间就是 $[L,L+R+k_i-h_i-1]$ 和 $[R+1,h_i]$ 。

直接上线段树维护即可，最后统计答案。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define N 100005
int n;
struct node
{
    int h,k;
}a[N];
bool cmp(node x,node y)
{
    return x.h<y.h;
}
struct tree
{
    int maxn[N<<2];
    int minn[N<<2];
    int tag[N<<2];
    int ll,rr;
    inline void pushup(int rt)
    {
        maxn[rt]=max(maxn[rt<<1],maxn[rt<<1|1]);
        minn[rt]=min(minn[rt<<1],minn[rt<<1|1]);
        return ;
    }
    inline void pushdown(int rt)
    {
        if(tag[rt]>0)
        {
            tag[rt<<1]+=tag[rt];
            tag[rt<<1|1]+=tag[rt];
            maxn[rt<<1]+=tag[rt];
            minn[rt<<1]+=tag[rt];
            maxn[rt<<1|1]+=tag[rt];
            minn[rt<<1|1]+=tag[rt];
            tag[rt]=0;
        }
    }
    inline void update(int rt,int l,int r,int L,int R,int x)
    {
        if(l>R||r<L)return ;
        if(L<=l&&r<=R)
        {
            maxn[rt]+=x;
            minn[rt]+=x;
            tag[rt]+=x;
            return ;
        }
        pushdown(rt);
        int mid=(l+r)>>1;
        update(rt<<1,l,mid,L,R,x);
        update(rt<<1|1,mid+1,r,L,R,x);
        pushup(rt);
        return ;
    }
    inline int query_val(int rt,int l,int r,int pos)
    {
        if(l>pos||r<pos)return 0;
        if(l==r&&l==pos)return minn[rt];
        pushdown(rt);
        int mid=(l+r)>>1;
        return query_val(rt<<1,l,mid,pos)+query_val(rt<<1|1,mid+1,r,pos);
    }
    inline void query_lr(int rt,int l,int r,int p)
    {
        if(minn[rt]>p)return ;
        if(maxn[rt]<p)return ;
        if(maxn[rt]==p)ll=min(l,ll);
        if(minn[rt]==p)rr=max(r,rr);
        if(minn[rt]==p&&maxn[rt]==p)return ;
        pushdown(rt);
        int mid=(l+r)>>1;
        query_lr(rt<<1,l,mid,p);
        query_lr(rt<<1|1,mid+1,r,p);
        return ;
    }
}tr;
signed main()
{
    scanf("%lld",&n);
    int maxh=-1;
    for(int i=1;i<=n;i++)
    {
        scanf("%lld%lld",&a[i].h,&a[i].k);
        maxh=max(maxh,a[i].h);
    }
    sort(a+1,a+n+1,cmp);
    for(int i=1;i<=n;i++)
    {
        int p=tr.query_val(1,1,maxh,a[i].h-a[i].k+1);
        tr.ll=LONG_LONG_MAX;
        tr.rr=LONG_LONG_MIN;
        tr.query_lr(1,1,maxh,p);
        tr.ll=max(tr.ll,1ll);
        tr.rr=min(tr.rr,a[i].h);
        tr.update(1,1,maxh,tr.rr+1,a[i].h,1);
        tr.update(1,1,maxh,tr.ll,tr.ll+tr.rr+a[i].k-a[i].h-1,1);
    }
    int ans=0;
    for(int i=1;i<=maxh;i++)
    {
        int now=tr.query_val(1,1,maxh,i);
        // printf("%lld\n",now);
        ans+=now*(now-1)/2;
    }
    printf("%lld\n",ans);
}
```
