这玩意第一眼看上去不是很能 $\text{poly log}$，所以考虑分块来做。设值域为 $V$。

不难发现，$|x-y| \le \max(x,y)$，因此运算的结果在 $[0,V]$ 中。所以，我们只需要对每块和每个 $v$ 算出 $v$ 经过当前块的结果，对散点暴力算就行了。

考虑怎么算每一块的结果。考虑用一个线段树，其中每个区间维护的是当 $v$ 属于这个区间时，答案的最大/最小值。对于每一块，一开始有 $f_i=i$，然后逐个根据 $a_i$ 做出改变。假如当前区间的最大值 $\le a_i$ 或最小值 $\ge a_i$，那么就可以直接整体乘 $-1$ 和整体加，否则递归到他的两个子区间。分析一下复杂度，发现每次递归都会使当前区间的极差变小，而一开始所有区间的极差和为 $V \log V$，因此复杂度正确。

设块长为 $B$，则复杂度为 $\frac {nV \log V}B + mB$，当 $B=\sqrt{\frac {nV \log V}m}$ 时复杂度最优，为 $\sqrt {nVm \log V}$。


```cpp
#include<bits/stdc++.h>
#define ll long long
#define il inline
#define pn putchar('\n')
#define maxint 2147483647
#define min(x,y) (x<y?x:y)
#define max(x,y) (x>y?x:y)
#define mclear(a) memset(a,0,sizeof a)
#define maxn 100005
#define N 100000
using namespace std;
int n,Q,ans,B;
bool fztag[maxn<<2];
int a[maxn],f[400][maxn],mx[maxn<<2],mn[maxn<<2],adtag[maxn<<2];
il void update(int pos)
{
    mx[pos]=max(mx[pos<<1],mx[pos<<1|1]);
    mn[pos]=min(mn[pos<<1],mn[pos<<1|1]);
}
il void build_tree(int pos,int l,int r)
{
    fztag[pos]=adtag[pos];
    if(l==r)
    {
        mx[pos]=mn[pos]=l;
        return;
    }
    int mid=l+r>>1;
    build_tree(pos<<1,l,mid),build_tree(pos<<1|1,mid+1,r);
    update(pos);
}
il void fz(int pos)
{
    fztag[pos]^=1;
    swap(mx[pos],mn[pos]);
    mx[pos]*=-1,mn[pos]*=-1,adtag[pos]*=-1;
}
il void add(int pos,int ad)
{
    mn[pos]+=ad,mx[pos]+=ad,adtag[pos]+=ad;
}
il void pushtag(int pos)
{
    if(fztag[pos])
        fz(pos<<1),fz(pos<<1|1);
    add(pos<<1,adtag[pos]);
    add(pos<<1|1,adtag[pos]);
    fztag[pos]=adtag[pos]=0;
}
il void dfs(int pos,int l,int r,int x)
{
    if(l==r)
    {
        f[x][l]=mn[pos];
        return;
    }
    pushtag(pos);
    int mid=l+r>>1;
    dfs(pos<<1,l,mid,x);
    dfs(pos<<1|1,mid+1,r,x);
}
il void cha(int pos,int l,int r,int x)
{
    if(mn[pos]>=x)
    {
        add(pos,-x);
        return;
    }
    if(mx[pos]<=x)
    {
        fz(pos);
        add(pos,x);
        return;
    }
    pushtag(pos);
    int mid=l+r>>1;
    cha(pos<<1,l,mid,x);cha(pos<<1|1,mid+1,r,x);
    update(pos);
}
il void print(int pos,int l,int r)
{
    if(l==r)
    {
        printf("%d ",mx[pos]);
        return;
    }
    pushtag(pos);
    int mid=l+r>>1;
    print(pos<<1,l,mid);
    print(pos<<1|1,mid+1,r);
}
signed main()
{
    #ifndef ONLINE_JUDGE
    freopen("in.txt","r",stdin);
    #endif
    scanf("%d%d",&n,&Q);
    B=n*sqrt(log2(n)/Q);
    for(int i=1;i<=n;i++)
        scanf("%d",&a[i]);
    build_tree(1,0,N);
    for(int i=1;i<=n;i++)
    {
        if(i%B==0)
        {
            dfs(1,0,N,i/B-1);
            build_tree(1,0,N);
        }
        cha(1,0,N,a[i]);
    }
    while(Q--)
    {
        int l,r,x;
        scanf("%d%d%d",&l,&r,&x);
        l^=ans,r^=ans,x^=ans;
        while(l<=r&&l%B)
            x=abs(x-a[l]),l++;
        while(l+B<=r)
            x=f[l/B][x],l+=B;
        while(l<=r)
            x=abs(x-a[l]),l++;
        printf("%d\n",ans=x);
    }
    return 0;
}
```
