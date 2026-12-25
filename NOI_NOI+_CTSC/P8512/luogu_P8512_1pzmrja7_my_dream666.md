## 前言

[题目传送门](https://www.luogu.com.cn/problem/P8512)。

此题有一定的思维难度和技巧，故做此题解。

## 题意简述

一个长度为 $n$ 的序列，有 $m$ 次操作，分别是 $l_i,r_i,v_i$，代表将 $[l_i,r_i]$ 区间的数加上 $v_i$。

还有 $q$ 次询问 $(L,R)$，代表依次执行 $[L,R]$ 的操作。输出每次询问后的序列的数的总和。

## 做法

看似很难在线维护，那么就先离线扫描线再说。

考虑 $R-1\to R$ 对所有的 $L$ 造成的影响。

将第 $R$ 次操作的区间 $[l_R,r_R]$ 分离出来，在这个区间里又可以分成很多个小段，$[l_R,r_1],[l_2,r_2]\dots [l_k,r_R]$。

举个例子：$[l_2,r_2]$ 最近是在 $t_2$ 次操作被区间赋值了，此时又在 $[l_2,r_2]$ 上又区间赋值一次，那么是不是就要将先前的一次撤销，再将这一次累加。

下面继续沿用这个例子。

### Solution One

这里有个直观的想法。

如果我们令 $w_j$ 为右操作区间为 $R$，左操作区间为 $j$ 时序列的和。

撤销就将受 $t_2$ 操作影响的，也就是 $j\in [1,t_2]$ 的 $w_j$ 减去 $(r_{t_2}-l_{t_2}+1)\times v_{t_2}$。

再将 $j\in [1,R]$ 的 $w_j$ 累加上 $(r_{t_2}-l_{t_2}+1)\times v_R$。

当然也可以统一给 $j\in [1,R]$ 的 $w_j$ 加上 $(r_R-l_R+1)\times v_R$。

累加和撤销都是区间赋值，查询是单点查询，很容易想到用线段树秒掉。

但是我们怎么将 $[l_R,r_R]$ 分成很多小段是我们需要考虑的。

这时可以想到天然维护区间段的 ODT，每次赋值就将其合并成一段，时间复杂度也因此保证到 $O(n\log n)$。

因此 ODT 和线段树搭配可以解决这道题。

给出 ODT 的 `assign` 操作：

:::info[code]
```c
void assign(int l,int r,int k,int t)
{
    st str=split(r+1),stl=split(l);
    for(st it=stl;it!=str;it++)
    {
        if(it->t) update(1,1,it->t,1,m,1ll*(-it->w)*(it->r-it->l+1));
        // update(1,1,t,1,m,1ll*k*(it->r-it->l+1));
    }
    mp.erase(stl,str);
    mp.insert({l,r,t,k});
    update(1,1,t,1,m,1ll*k*(r-l+1));// 这里和上面注释的二选一。
}
```
:::

### Solution Two

如果我们想卡卡常或抢最优解，就要把线段树剪掉。

可以说是此题一个巧妙的方法。

令 $w_j$ 为右操作区间为 $R$，左操作区间为 $j$ 时，第 $j$ 次操作对序列的和的**贡献**。

所以查询 $\sum_{L\leq i\leq R}w_i$。

如果一个区间又被赋值一遍，之前的赋值被覆盖掉了，那么之前的赋值操作就相当于没有贡献，因此要减去。

所以修改就是将 $w_{t_2}$ 减去 $(r_{t_2}-l_{t_2}+1)\times v_{t_2}$，$w_R$ 加上 $(r_{t_2}-l_{t_2}+1)\times v_R$，同线段树，$w_R$ 也可以统一加。

每次修改都是修改 $w_j,w_R$ 这单个位置，就变成了一个数据结构维护单点修改，区间查询，自然而然想到了树状数组。

给出 `assign` 代码：

:::info[code]
```c
void assign(int l,int r,int k,int t)
{
    st str=split(r+1),stl=split(l);
    for(st it=stl;it!=str;it++) update(it->t,1ll*-it->w*(it->r-it->l+1));
    mp.erase(stl,str);
    mp.insert({l,r,t,k});
    update(t,1ll*(r-l+1)*k);  //统一加 w_R
}
```
:::

---

对比这两个处理方法，一个用直观的方法维护区间和，查询变得容易，但修改显然会出现区间修改。

而 Solution Two 则通过贡献的方式动态计算区间和，修改变得显然，而查询则是区间累加。

以下给出两种方法的完整代码：

:::info[树状数组]
```c
#include<cstdio>
#include<set>
#include<algorithm>
# define F first
# define st set <ODT>::iterator
using namespace std;
typedef long long LL;
const int N=5e5+10;

struct Node
{
    int l,r;
    int w;
}a[N];
struct ODT
{
    int l,r;
    int t,w;
    bool operator < (const ODT &x) const
    {
        if(l!=x.l) return l<x.l;
        return r<x.r;
    }
};
struct question
{
    int l,r;
    int id;
    bool operator < (const question &x) const
    {
        return r<x.r;
    }
}c[N];
int m;
LL b[N],ans[N];
set <ODT> mp;

void read()
{
    return ;
}

template <typename T,typename ...Args>
void read(T &x,Args &...args)
{
    x=0;
    char ch=getchar();
    while(ch<'0'||ch>'9') ch=getchar();
    while(ch>='0'&&ch<='9')
    {
        x=x*10+ch-'0';
        ch=getchar();
    }
    read(args...);
}

int lowbit(int x)
{
    return x&(-x);
}

void update(int x,LL k)
{
    if(!x) return ;  //注意特判起始情况
    while(x<=m)
    {
        b[x]+=k;
        x+=lowbit(x);
    }
}

LL query(int x)
{
    LL sum=0;
    while(x)
    {
        sum+=b[x];
        x-=lowbit(x);
    }
    return sum;
}

st split(int x)
{
    st it=mp.lower_bound({x,0,0,0});
    if(it!=mp.end()&&it->l==x) return it;
    it--;
    int l=it->l,r=it->r,t=it->t,w=it->w;
    mp.erase(it);
    mp.insert({l,x-1,t,w});
    return mp.insert({x,r,t,w}).F;
}


void assign(int l,int r,int k,int t)
{
    st str=split(r+1),stl=split(l);
    for(st it=stl;it!=str;it++) update(it->t,1ll*-it->w*(it->r-it->l+1));
    mp.erase(stl,str);
    mp.insert({l,r,t,k});
    update(t,1ll*(r-l+1)*k);
}

int main()
{
    int n,q,now=1;
    read(m,n,q);
    for(int i=1;i<=m;i++) read(a[i].l,a[i].r,a[i].w);
    for(int i=1;i<=q;i++) read(c[i].l,c[i].r),c[i].id=i;
    sort(c+1,c+1+q);
    for(int i=1;i<=n;i++) mp.insert({i,i,0,0});
    for(int i=1;i<=m;i++)
    {
        assign(a[i].l,a[i].r,a[i].w,i);
        while(now<=q&&c[now].r==i)
        {
            ans[c[now].id]=query(i)-query(c[now].l-1);
            now++;
        }
    }
    for(int i=1;i<=q;i++) printf("%lld\n",ans[i]);
    return 0;
}
```
:::

:::info[线段树]
```c
#include<cstdio>
#include<set>
#include<algorithm>
# define F first
# define st set <ODT>::iterator
using namespace std;
typedef long long LL;
const int N=5e5+10;

struct Node
{
    int l,r;
    int w;
}a[N];
struct ODT
{
    int l,r;
    int t,w;
    bool operator < (const ODT &x) const
    {
        if(l!=x.l) return l<x.l;
        return r<x.r;
    }
};
struct question
{
    int l,r;
    int id;
    bool operator < (const question &x) const
    {
        return r<x.r;
    }
}c[N];
struct segnote
{
    LL sum,lazy;
}segtree[N<<2];
int m;
LL ans[N];
set <ODT> mp;

void read()
{
    return ;
}

template <typename T,typename ...Args>
void read(T &x,Args &...args)
{
    x=0;
    char ch=getchar();
    while(ch<'0'||ch>'9') ch=getchar();
    while(ch>='0'&&ch<='9')
    {
        x=x*10+ch-'0';
        ch=getchar();
    }
    read(args...);
}

void lazy_down(int x)
{
    segtree[x<<1].sum+=segtree[x].lazy;
    segtree[x<<1|1].sum+=segtree[x].lazy;
    segtree[x<<1].lazy+=segtree[x].lazy;
    segtree[x<<1|1].lazy+=segtree[x].lazy;
    segtree[x].lazy=0;
}

void update(int x,int left,int right,int l,int r,LL k)
{
    if(left<=l&&r<=right)
    {
        segtree[x].sum+=k;
        segtree[x].lazy+=k;
        return ;
    }
    if(segtree[x].lazy) lazy_down(x);
    int mid=(l+r)>>1;
    if(left<=mid) update(x<<1,left,right,l,mid,k);
    if(right>mid) update(x<<1|1,left,right,mid+1,r,k);
    segtree[x].sum=segtree[x<<1].sum+segtree[x<<1|1].sum;
}

LL query(int x,int pos,int l,int r)
{
    if(l==r) return segtree[x].sum;
    if(segtree[x].lazy) lazy_down(x);
    int mid=(l+r)>>1;
    if(pos<=mid) return query(x<<1,pos,l,mid);
    else return query(x<<1|1,pos,mid+1,r);
}

st split(int x)
{
    st it=mp.lower_bound({x,0,0,0});
    if(it!=mp.end()&&it->l==x) return it;
    it--;
    int l=it->l,r=it->r,t=it->t,w=it->w;
    mp.erase(it);
    mp.insert({l,x-1,t,w});
    return mp.insert({x,r,t,w}).F;
}


void assign(int l,int r,int k,int t)
{
    st str=split(r+1),stl=split(l);
    for(st it=stl;it!=str;it++)
    {
        if(it->t) update(1,1,it->t,1,m,1ll*(-it->w)*(it->r-it->l+1));
        // update(1,1,t,1,m,1ll*k*(it->r-it->l+1));
    }
    mp.erase(stl,str);
    mp.insert({l,r,t,k});
    update(1,1,t,1,m,1ll*k*(r-l+1));// 这里和上面注释的二选一。
}

int main()
{
    int n,q,now=1;
    read(m,n,q);
    for(int i=1;i<=m;i++) read(a[i].l,a[i].r,a[i].w);
    for(int i=1;i<=q;i++) read(c[i].l,c[i].r),c[i].id=i;
    sort(c+1,c+1+q);
    for(int i=1;i<=n;i++) mp.insert({i,i,0,0});
    for(int i=1;i<=m;i++)
    {
        assign(a[i].l,a[i].r,a[i].w,i);
        while(now<=q&&c[now].r==i)
        {
            ans[c[now].id]=query(1,c[now].l,1,m);
            now++;
        }
    }
    for(int i=1;i<=q;i++) printf("%lld\n",ans[i]);
    return 0;
}
```
:::

## 后记

线段树的方法比较直观，应该很容易想到，而通过贡献的角度计算则增大了思维难度，但是获得了较小的常数。

突然发现 Solution One 中的区间修改，单点查询也可以用差分转化成单点修改，区间查询，就可以也用树状数组维护：

:::info[code]
```c
#include<cstdio>
#include<set>
#include<algorithm>
# define F first
# define st set <ODT>::iterator
using namespace std;
typedef long long LL;
const int N=5e5+10;

struct Node
{
    int l,r;
    int w;
}a[N];
struct ODT
{
    int l,r;
    int t,w;
    bool operator < (const ODT &x) const
    {
        if(l!=x.l) return l<x.l;
        return r<x.r;
    }
};
struct question
{
    int l,r;
    int id;
    bool operator < (const question &x) const
    {
        return r<x.r;
    }
}c[N];
int m;
LL b[N],ans[N];
set <ODT> mp;

void read()
{
    return ;
}

template <typename T,typename ...Args>
void read(T &x,Args &...args)
{
    x=0;
    char ch=getchar();
    while(ch<'0'||ch>'9') ch=getchar();
    while(ch>='0'&&ch<='9')
    {
        x=x*10+ch-'0';
        ch=getchar();
    }
    read(args...);
}

int lowbit(int x)
{
    return x&(-x);
}

void update(int x,LL k)
{
    while(x<=m)
    {
        b[x]+=k;
        x+=lowbit(x);
    }
}

LL query(int x)
{
    LL sum=0;
    while(x)
    {
        sum+=b[x];
        x-=lowbit(x);
    }
    return sum;
}

st split(int x)
{
    st it=mp.lower_bound({x,0,0,0});
    if(it!=mp.end()&&it->l==x) return it;
    it--;
    int l=it->l,r=it->r,t=it->t,w=it->w;
    mp.erase(it);
    mp.insert({l,x-1,t,w});
    return mp.insert({x,r,t,w}).F;
}


void assign(int l,int r,int k,int t)
{
    st str=split(r+1),stl=split(l);
    for(st it=stl;it!=str;it++)
    {
        update(1,1ll*(-it->w)*(it->r-it->l+1));
        update(it->t+1,1ll*it->w*(it->r-it->l+1));
    }
    mp.erase(stl,str);
    mp.insert({l,r,t,k});
    update(1,1ll*(r-l+1)*k);
    update(t+1,-1ll*(r-l+1)*k);
}

int main()
{
    int n,q,now=1;
    read(m,n,q);
    for(int i=1;i<=m;i++) read(a[i].l,a[i].r,a[i].w);
    for(int i=1;i<=q;i++) read(c[i].l,c[i].r),c[i].id=i;
    sort(c+1,c+1+q);
    for(int i=1;i<=n;i++) mp.insert({i,i,0,0});
    for(int i=1;i<=m;i++)
    {
        assign(a[i].l,a[i].r,a[i].w,i);
        while(now<=q&&c[now].r==i)
        {
            ans[c[now].id]=query(c[now].l);
            now++;
        }
    }
    for(int i=1;i<=q;i++) printf("%lld\n",ans[i]);
    return 0;
}
```
:::


但尽管这样，操作次数还是比 Solution Two 多一倍，事实证明确实慢了一点。

于是此题就有两种思路，三种基本实现方法。
