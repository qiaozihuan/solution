发现和题解区做法都不太一样，看看能不能过吧，过不了就权当学习笔记了。

---


## 算法一

首先有一个广为人知的做法是用树状数组处理逆序对，删除，插入复杂度均为 $O(\log n)$ 于是可以在 $O(n \sqrt{n}\log n)$ 解决问题并拿到 20 分。

## 算法二

### 思路概述

设 $f(x,l,r)$ 表示 $x$ 对 $[l,r]$ 的贡献，考虑莫队区间的移动：
+ $[l,r] \rightarrow [l+t,r]$：

$$
\Delta ans = -\sum\limits_{i=0}^{t-1} f(l+i,l+i+1,r)
$$

+ $[l,r] \rightarrow [l,r+t]$

$$
\Delta ans = \sum\limits_{i=0}^{t-1} f(r+i+1,l,r+i)
$$

其他端点的移动同理。

如果 $f(x,l,r)=f(x,1,r)-f(x,1,l-1)$ 就可以应用莫队二次离线的技巧了。为了叙述方便，这里设 $g(x,r)=f(x,1,r)$

于是可以改写上面的式子：

+ $[l,r] \rightarrow [l+t,r]$：

$$
\Delta ans = -\sum\limits_{i=0}^{t-1} g(l+i,r) - g(l+i,l+i)\tag{1}
$$

+ $[l,r] \rightarrow [l-t,r]$：

$$
\Delta ans = \sum\limits_{i=0}^{t-1} g(r+i+1,r+i) - g(r+i+1,l-1)\tag{2}
$$

其他端点的移动同理。

在 $(1),(2)$ 中，$g(i,i),g(i,i-1)$ 是可以提前预处理的，而且，在很多题中（比如说这题）$f(i,i,i)=0$，所以可以偷个懒，只处理 $g(i,i-1)$。

同时，$(1)$ 中，$g(l+i,r)$ 的右端点不变；$(2)$ 中，$g(r+i+1,l-1)$ 的左端点不变。所以可以把它们都挂到下标上扫描线处理。

设插入的时间复杂度为 $O(f(n))$，查询的时间为 $O(g(n))$，这部分的时间复杂度为 $O(n(f(n)+\sqrt{n}g(n)))$ 所以必须要保证 $f(n) = O(\sqrt n),g(n) = O(1)$。

### 函数设计

好吧，说回这题，怎么维护逆序对呢：

+ 当 $x>y$ 时：

$$
g(x,y)=\sum\limits_{i=1}^{y}[a_i>a_x]=y-\sum\limits_{i=1}^{y}[a_i<a_x+1]
$$

+ 当 $x<y$ 时：

$$\begin{aligned}
g(x,y) &= \sum\limits_{i=1}^{x-1}[a_i>a_x]+\sum\limits_{i=x+1}^{y}[a_i<a_x]\\
&=x-1-\sum\limits_{i=1}^{x-1}[a_i<a_x+1]-\sum\limits_{i=1}^{x-1}[a_i<a_x]+\sum\limits_{i=1}^{y}[a_i<a_x]
\end{aligned}$$

根据上面的东西，我们需要设计 $O(\sqrt n)$ 插入，$O(1)$ 的询问的数据结构。说白了，就是用这玩意替代值域树状数组。想到值域分块：

+ 对于修改，我们维护 $sub$ 表示块内元素的前缀和，$sum_k$ 表示前 $k$ 个块的和。插入 $x$ 时，我们只需修改块内的一个后缀，以及修改后面若干个块。

+ 对于询问，如果 $x$ 在第 $i$ 块内，则返回 $sum_{i-1}+sub_x$。

这不维护一个分块就好了吗，为什么题解区都用了两个分块 qwq

## 代码
long long 是必要的。
```cpp
#include "cstdio"
#include "iostream"
#include "algorithm"
#include "vector"
#include "cstring"
using namespace std;
const int maxn=1e5+5,len=316;
int rk[maxn],a[maxn],g[maxn],bel[maxn],n,m;
long long f[maxn],ans[maxn],fin[maxn];
struct Q {
    int l,r,id;
    bool operator <(const Q o) const {
        if(bel[l]!=bel[o.l]) return l<o.l;
        if(bel[l]&1) return r>o.r;
        return r<o.r;
    }
}q[maxn];
struct Block {
    int sum[320],sub[maxn];
    inline void add(int x,int v) {
        for(int i=x;bel[i]==bel[x];++i) sub[i]+=v;
        for(int i=bel[x];i<=bel[n];++i) sum[i]+=v;
    } inline int ask(int u) {
        if(!bel[u]) return sub[u];
        return sum[bel[u]-1]+sub[u];
    }
    inline void clear() {
        memset(sum,0,sizeof sum);
        memset(sub,0,sizeof sub);
    }
}B;
vector<Q> q2[maxn];
int main() {
    ios::sync_with_stdio(0); 
    cin>>n>>m;
    for(int i=1;i<=n;++i) cin>>a[i],rk[i]=a[i],bel[i]=i/len; bel[n+1]=-1;
    sort(rk+1,rk+n+1); 
    for(int i=1;i<=n;++i) a[i]=lower_bound(rk+1,rk+n+1,a[i])-rk;
    for(int i=1;i<=n;++i) {
        f[i]=i-1-B.ask(a[i])+f[i-1];
        g[i]=B.ask(a[i]-1);
        B.add(a[i],1);
    }
    for(int i=1;i<=m;++i) cin>>q[i].l>>q[i].r,q[i].id=i;
    sort(q+1,q+m+1);
    for(int i=1,L=1,R=0;i<=m;++i) {
        int l=q[i].l,r=q[i].r;
        if(l<L) {
            q2[R].push_back((Q){l,L-1,i});
            ans[i]-=f[L-1]-f[l-1]; L=l;
        } if(R<r) {
            q2[L-1].push_back((Q){R+1,r,-i});
            ans[i]+=f[r]-f[R]; R=r;
        } if(L<l) {
            q2[R].push_back((Q){L,l-1,-i});
            ans[i]+=f[l-1]-f[L-1]; L=l;
        } if(r<R) {
            q2[L-1].push_back((Q){r+1,R,i});
            ans[i]-=f[R]-f[r]; R=r;
        } 
    }
    for(int i=n;i;--i) f[i]-=f[i-1];
    B.clear();
    for(int i=1;i<=n;++i) {
        B.add(a[i],1);
        for(Q t:q2[i]) {
            // cout<<t.l<<" "<<t.r<<'\n';
            for(int j=t.l;j<=t.r;++j) {
                int res;
                if(j<i) res=f[j]+B.ask(a[j]-1)-g[j];
                else res=B.ask(n)-B.ask(a[j]);
                if(t.id<0) ans[-t.id]-=res;
                else ans[t.id]+=res;
            }
        }
    }
    for(int i=1;i<=m;++i) ans[i]+=ans[i-1];
    for(int i=1;i<=m;++i) fin[q[i].id]=ans[i];
    for(int i=1;i<=m;++i) cout<<fin[i]<<'\n';
    return 0;
}
```
