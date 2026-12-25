正难则反，求出总数再减不合法的方案数。

总方案数显然为 $\frac{n \times (n-1)}{2}$，接下来不合法的方案数有一下两种：

1. 某一个区间 $[l,r]$ 中如果没有 $1$，那么就是一个不合法的区间，因为最小的正整数是 $1$，显然会取 $1$，因此这是一种不合法的方案。

2. 第一种是没有 $1$ 的，第二种自然是有 $1$ 的。考虑一的位置：在两端或不在两端。当没有两个 $1$ 同时在两端时，可以取 $1$，显然不行，所以第二种的第一个条件是两端有 $1$。而 $1$ 接下来就是 $2$，如果含 $2$ 那么可以取到 $3$ 及以上，因此这个总条件为以 $1$ 为两端且当前区间中没有 $2$。

考虑维护。

因为最后答案只和 $1$ 与 $2$ 有关，所以只用维护这两个即可。

先用一个 ```set``` 维护 $1$ 的位置，这样算上上一次 $1$ 出现的位置即可算出区间的答案，即第一种。

再用一个 ```set``` 维护 $2$ 的位置，因为区间中以 $1$ 为两端且没有 $2$，所以算成相邻的 $2$ 的位置，再在这一个区间里面算 $1$ 的个数再求方案数即可，即第二种。
这是不修改，接下来考虑修改。

1. 当前所要改变且目前没有改变的数字是 $1$：

   - 算在第一个条件下失去的方案数，设 $l$ 为当前数 $x$ 左边第一个值为 $1$ 的位置，则失去的方案数为 $\frac{(x-l-1) \times (x-l-2)}{2}$；同理设 $r$ 为当前数 $x$ 右边第一个值为 $1$ 的位置，则失去的方案数为 $\frac{(r-x-1) \times (r-x-2)}{2}$，但是目前忽略了 $l$ 到 $r$ 所产生的方案数，即 $\frac{(r-l-1) \times (r-l-2)}{2}$。
   - 算在第二个条件下失去的方案数，设 $l$ 为当前数 $x$ 左边第一个 $2$ 的位置，$r$ 为当前数 $x$ 右边第一个 $2$ 的位置，则失去的方案数为 $\sum^{r}_{i=l+1}[a_{i}=1]$，注意这是没有改变当前数的，接下来改变当前数为产生的方案数，即 $\sum^{r}_{i=l+1}[a_{i}=1]$。
2. 当前所要改变且目前没有改变的数字是 $2$：

   设 $l$ 为当前数 $x$ 左边第一个值为 $2$ 的位置，则失去的方案数为 $\sum^{x}_{i=l+1}[a_{i}=1]$；设 $r$ 为当前数 $x$ 右边第一个值为 $2$ 的位置，则失去的方案数为 $\sum^{i=r}_{i=x+1}$，接下来算获取的方案数 $\sum^{i=r}_{i=l+1}[a_{i}=1]$。

所改变的数同理，不多叙述。
```cpp
#include<bits/stdc++.h>
const int MAXN=(1e6+5);
typedef long long LL;
typedef std::set<int>::iterator SI;
int n,q,a[MAXN];
std::set<int> s1,s2;
inline LL getsum(int x)
{
    return (1LL*x*(x-1)/2);
}
struct BitTree
{
    int c[MAXN];
    inline int lowbit(int x)
    {
        return x&-x;
    }
    inline void update(int x,int k)
    {
        for(int i=x;i<=n+1;i+=lowbit(i))
            c[i]+=k;
    }
    inline int getsum(int x)
    {
        int ans=0;
        for(int i=x;i>=1;i-=lowbit(i))
            ans+=c[i];
        return ans;
    }
    inline int query(int l,int r)
    {
        return getsum(r)-getsum(l-1);
    }
    inline void clear()
    {
        for(int i=1;i<=n;i++)
            c[i]=0;
    }
};
BitTree bt;
inline void solve()
{
    scanf("%d%d",&n,&q);
    for(int i=1;i<=n;i++)
        scanf("%d",&a[i]);
    LL sum=0;
    s1.clear(),s2.clear();
    s1.insert(n+1),s2.insert(n+1);
    for(int i=1;i<=n;i++)
    {
        if(a[i]==1) s1.insert(i);
        else if(a[i]==2) s2.insert(i);
    }
    bt.clear();
    for(int i=1;i<=n;i++)
        if(a[i]==1)
            bt.update(i,1);
    int lst=0;
    for(int it:s1)
    {
        sum+=getsum(it-lst-1);
        lst=it;
    }
    lst=0;
    for(int it:s2)
    {
        sum+=getsum(bt.query(lst+1,it));
        lst=it;
    }
    s1.insert(0),s2.insert(0);
    for(int _=1,x,v;_<=q;_++)
    {
        scanf("%d%d",&x,&v);
        if(a[x]==v)
        {
            printf("%lld\n",getsum(n)-sum);
            continue;
        }
        if(a[x]==1)
        {
            SI it=s1.find(x);
            SI il=it,ir=it;
            il--,ir++;
            sum-=getsum((*it)-(*il)-1);
            sum-=getsum((*ir)-(*it)-1);
            sum+=getsum((*ir)-(*il)-1);
            s1.erase(it);
            ir=s2.lower_bound(x);
            il=ir;il--;
            sum-=getsum(bt.query((*il),(*ir)));
            bt.update(x,-1);
            sum+=getsum(bt.query((*il),(*ir)));
        }
        else if(a[x]==2)
        {
            SI it=s2.find(x);
            SI il=it,ir=it;
            il--,ir++;
            sum-=getsum(bt.query((*il),(*it)));
            sum-=getsum(bt.query((*it),(*ir)));
            sum+=getsum(bt.query((*il),(*ir)));
            s2.erase(it);
        }
        a[x]=v;
        if(a[x]==1)
        {
            s1.insert(x);
            SI it=s1.find(x);
            SI il=it,ir=it;
            il--,ir++;
            sum+=getsum((*it)-(*il)-1);
            sum+=getsum((*ir)-(*it)-1);
            sum-=getsum((*ir)-(*il)-1);
            ir=s2.lower_bound(x);
            il=ir;il--;
            sum-=getsum(bt.query((*il),(*ir)));
            bt.update(x,1);
            sum+=getsum(bt.query((*il),(*ir)));
        }
        else if(a[x]==2)
        {
            s2.insert(x);
            SI it=s2.find(x);
            SI il=it,ir=it;
            il--,ir++;
            sum+=getsum(bt.query((*il),(*it)));
            sum+=getsum(bt.query((*it),(*ir)));
            sum-=getsum(bt.query((*il),(*ir)));
        }
        printf("%lld\n",getsum(n)-sum);
    }
}
int main()
{
    int T=1;
    while(T--) solve();
    return 0;
}
```

有个小细节是避免查询越界，所以加 $0$ 和 $n+1$。
