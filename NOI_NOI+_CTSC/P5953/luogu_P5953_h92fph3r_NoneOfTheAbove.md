[link](/problem/P5953)

# Solution

$O(n \times m)$ 做法。

首先考虑朴素做法，复杂度是 $O(n \times m \times k^2)$，显然会挂，考虑优化。

注意到区间固定，考虑滑动窗口优化，二维滑动窗口是 $O(n \times m \times k)$ 的，还是过不了。

注意到一个数的贡献是所有这个数的贡献区间的并集，所以可以差分。

这样可以一次处理一行，优化成一维滑动窗口，每次窗口处理 $2 \times m$ 个数，只要把一个数的处理优化就可以过了。

如果要判断一个数是否已经在窗口里了，那就需要找到前驱和后继，设 $(i,j)$ 的前驱，后继分别为 $up_{i,j},dn_{i,j}$，这些可以 $O(n \times m)$ 预处理。

假设我们要删掉一个数，那么它的后继肯定不在 $[i+1,i+k-1]$ 这个区间里，所以如果 $dn_{i,j} \ge i+k$，那么去掉这个数。

同理，假设我们要加入一个数，那么它的前驱肯定不在 $[i+1,i+k-1]$ 这个区间里，所以如果 $up_{i+k,j} \le i$，那么加入这个数。

先假设我们有加入，删除数的函数 `ins`，`del`，而且这两个函数的差分方法可以处理并集，差分数组是 `d`。

:::info[这部分代码]
```cpp
for(int j=1;j<=m;j++)
{
    memset(lst,0,sizeof(lst));
    for(int i=1;i<=n;i++) up[i][j]=lst[a[i][j]],lst[a[i][j]]=i;
    memset(lst,0,sizeof(lst));
    for(int i=n;i;i--) dn[i][j]=lst[a[i][j]]?lst[a[i][j]]:n+1,lst[a[i][j]]=i;
}
for(int i=1;i<=k;i++)
{
    for(int j=1;j<=m;j++)
    {
        if(!up[i][j]) ins(a[i][j],j);
    }
}
for(int i=1;i<=n-k+1;i++)
{
    int now=0;
    for(int j=1;j<=len;j++) now+=d[j],mx=max(mx,now),sum+=now;
    if(i==n-k+1) break;
    for(int j=1;j<=m;j++)
    {
        if(dn[i][j]>=i+k) del(a[i][j],j);
    }
    for(int j=1;j<=m;j++)
    {
        if(up[i+k][j]<=i) ins(a[i+k][j],j);
    }
}
```
:::

如果可以求出一个值的位置的前驱和后继，那么可以直接修改这个区间，`ins` 和 `del` 就搞定了。

处理并集可以取现在的所有差分区间的交集，就不会又算重的了。

假设我们可以找到一个值在 $pos$ 位置的前驱和后继（没有则返回 $0,m+1$），叫 `pre` 和 `nxt`。

首先是它在子正方形里的贡献区间，也就是 $[pos-k+1,pos]$。

其次是它前驱和后继没处理到的区间，也就是 $[\operatorname{pre}(val,pos)+1,\operatorname{nxt}(val,pos)-k]$。

最后就是全局的合法区间，也就是 $[1,n-k+1]$。

所以要差分的区间就是 $[\max(pos-k+1,\operatorname{pre}(val,pos)+1,1),\min(pos,\operatorname{nxt}(val,pos)-k,n-k+1)]$。

假设我们可以用两个函数来标记贡献，分别叫 `setb` 和 `clrb`，用来加入贡献和清空贡献。

:::info[这部分的代码]
```cpp
inline void add(int l,int r,int v)
{
    if(l<=r) d[l]+=v,d[r+1]-=v;
}
inline void cov(int x,int p,int q,int v)
{
    add(max({x-k+1,p+1,1}),min({x,q-k,len}),v);
}
inline void ins(int x,int y)
{
    int p=pre(x,y),q=nxt(x,y);
    setb(x,y);
    cov(y,p,q,1);
}
inline void del(int x,int y)
{
    clrb(x,y);  
    int p=pre(x,y),q=nxt(x,y);
    cov(y,p,q,-1);
}
```
:::

我们可以对每个值算出它在每一列的贡献，但是这样开的数组太大了，所以考虑优化空间。

这里其实可以用手写 `bitset` $O(\frac{n}{w})$ 处理，这样已经可以过了，但是我们还可以优化。

::::info[优化]

每个值的贡献只能是 $1$ 或 $0$，因为我们只关心种类数，所以可以压位处理，用 `unsigned long long` 存 $64$ 个值。

这样我们只需要存一个 $100000 \times \lceil \frac{3000}{64} \rceil=100000 \times 47$ 的数组，不会 MLE。

但是我们还要找前驱和后继，所以要再维护一个值 $s1_{val,i}$ 表示第 $i$ 个块是否有 $val$ 这个值。

注意到只有 $47$ 个块，所以可以把第二位压成 `unsigned long long` 的位，这样就可以做到准 $O(1)$ 了。

至此，我们得到了 `setb` 和 `clrb` 的实现。

:::info[这部分的代码]
```cpp
inline void setb(int x,int y)
{
    bt[x][y>>6]|=1ull<<(y&63),s1[x]|=1ull<<(y>>6);//用位运算求出要把哪一位置为 1
}
inline void clrb(int x,int y)
{
    bt[x][y>>6]&=~(1ull<<(y&63));
    if(!bt[x][y>>6]) s1[x]&=~(1ull<<(y>>6));//如果这个块的值是 0 才在 s1 删
}
```
:::

至于 `pre` 和 `nxt`，可以先在块内查，再用 $s1$ 查块外。

:::info[这部分的代码]
```cpp
//clz 找前导 0，ctz 找后导 0，再跳一位就是 1 了
inline int pre(int x,int y)
{
    int w=y>>6,b=y&63;
    unsigned long long val=bt[x][w]&((1ull<<b)-1);
    if(val) return (w<<6)+63-__builtin_clzll(val);
    val=s1[x]&((1ull<<w)-1);
    if(!val) return 0;
    w=63-__builtin_clzll(val);
    return (w<<6)+63-__builtin_clzll(bt[x][w]);
}
inline int nxt(int x,int y)
{
    int w=y>>6,b=y&63;
    unsigned long long val=bt[x][w]&(b==63?0:~((1ull<<(b+1))-1));
    if(val) return (w<<6)+__builtin_ctzll(val);
    val=s1[x]&(~((1ull<<(w+1))-1));
    if(!val) return m+1;
    w=__builtin_ctzll(val);
    return (w<<6)+__builtin_ctzll(bt[x][w]);
}
```
:::
::::
# Code

:::success[code]
```cpp
#include <bits/stdc++.h>
using namespace std;
#define getchar()(p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<21,stdin),p1==p2)?EOF:*p1++)
char buf[1<<21],*p1=buf,*p2=buf;
inline int read()
{
    int a=0,b=1;
    char c=getchar();
    while(!isdigit(c))
    {
        if(c=='-') b=-1;
        c=getchar();
    }
    while(isdigit(c)) a=(a<<1)+(a<<3)+(c&15),c=getchar();
    return a*b;
}
const int maxn=3005,maxv=100005,maxb=47;
unsigned short up[maxn][maxn],dn[maxn][maxn];
int n,m,k,len,a[maxn][maxn],lst[maxv],d[maxn],mx;
long long sum;
unsigned long long bt[maxv][maxb],s1[maxv];
inline void setb(int x,int y)
{
    bt[x][y>>6]|=1ull<<(y&63),s1[x]|=1ull<<(y>>6);
}
inline void clrb(int x,int y)
{
    bt[x][y>>6]&=~(1ull<<(y&63));
    if(!bt[x][y>>6]) s1[x]&=~(1ull<<(y>>6));
}
inline int pre(int x,int y)
{
    int w=y>>6,b=y&63;
    unsigned long long val=bt[x][w]&((1ull<<b)-1);
    if(val) return (w<<6)+63-__builtin_clzll(val);
    val=s1[x]&((1ull<<w)-1);
    if(!val) return 0;
    w=63-__builtin_clzll(val);
    return (w<<6)+63-__builtin_clzll(bt[x][w]);
}
inline int nxt(int x,int y)
{
    int w=y>>6,b=y&63;
    unsigned long long val=bt[x][w]&(b==63?0:~((1ull<<(b+1))-1));
    if(val) return (w<<6)+__builtin_ctzll(val);
    val=s1[x]&(~((1ull<<(w+1))-1));
    if(!val) return m+1;
    w=__builtin_ctzll(val);
    return (w<<6)+__builtin_ctzll(bt[x][w]);
}
inline void add(int l,int r,int v)
{
    if(l<=r) d[l]+=v,d[r+1]-=v;
}
inline void cov(int x,int p,int q,int v)
{
    add(max({x-k+1,p+1,1}),min({x,q-k,len}),v);
}
inline void ins(int x,int y)
{
    int p=pre(x,y),q=nxt(x,y);
    setb(x,y);
    cov(y,p,q,1);
}
inline void del(int x,int y)
{
    clrb(x,y);
    int p=pre(x,y),q=nxt(x,y);
    cov(y,p,q,-1);
}
int main()
{
  	n=read(),m=read(),k=read(),len=m-k+1;
    for(int i=1;i<=n;i++)
    {
        for(int j=1;j<=m;j++) a[i][j]=read();
    }
    for(int j=1;j<=m;j++)
    {
        memset(lst,0,sizeof(lst));
        for(int i=1;i<=n;i++) up[i][j]=lst[a[i][j]],lst[a[i][j]]=i;
        memset(lst,0,sizeof(lst));
        for(int i=n;i;i--) dn[i][j]=lst[a[i][j]]?lst[a[i][j]]:n+1,lst[a[i][j]]=i;
    }
    for(int i=1;i<=k;i++)
    {
        for(int j=1;j<=m;j++)
        {
            if(!up[i][j]) ins(a[i][j],j);
        }
    }
    for(int i=1;i<=n-k+1;i++)
    {
        int now=0;
        for(int j=1;j<=len;j++) now+=d[j],mx=max(mx,now),sum+=now;
        if(i==n-k+1) break;
        for(int j=1;j<=m;j++)
        {
            if(dn[i][j]>=i+k) del(a[i][j],j);
        }
        for(int j=1;j<=m;j++)
        {
            if(up[i+k][j]<=i) ins(a[i+k][j],j);
        }
    }
    cout<<mx<<" "<<sum;
}
```
:::
