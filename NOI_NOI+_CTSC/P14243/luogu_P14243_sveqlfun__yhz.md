看到异或，容易想到 Trie。先在 Trie 树上插入 $n$ 个点。

可以发现对于询问 trie 上一个完整的节点对应的区间，即 $[x2^k,(x+1)2^k)$ 是好做的。于是把询问拆成 $O(\log V)$ 个 Trie 树上的一个完整区间。

然后问题就是求出 $(l,r,k)$ 的答案。这里我们可以预处理，对每个区间求出所有 $k$ 的答案：

记 $sz_u$ 为 Trie 上 $u$ 的子树内有 $sz_u$ 个点，$g_u$ 为 $u$ 子树内的长度，$f_{u,k}$ 为 $u$ 子树内的对 $\oplus i=l\cdots r$ 的情况的第 $k$ 个值之和。

在 Trie 树上做一遍 dfs，记现在处理点 $u$，左右子树分别为 $x,y$。考虑求解 $f_{u,k}$，分为两种情况（$i\in[l,mid),i\in[mid,r)$）：
- $i<g_u$：则若 $k\le sz_x$，$f_{u,k}\gets f_{x,k}$，否则 $f_{u,k}\gets f_{y,k-sz_x}+g_y^2$（这里加的是这一二进制位的贡献）
- $i\ge g_u$：则相当于交换了两个子树，其他正常。若 $k\le sz_y$，$f_{u,k}\gets f_{y,k}$，否则 $f_{u,k}\gets f_{x,k-sz_y}+g_x^2$

两者相加。预处理复杂度 $O(n\log V)$

查询直接拆区间，类似于线段树边拆边查可以 $O(q\log V)$。

一些细节：
- $a_i$ 可能相同（样例就有），但是 $f_u$ 的大小还是要开到 $sz_u$，~~模拟赛数据这么水竟然让我过了，然后在原题调了1h~~
- 区间长度是 $2^{60}>998244353$，直接相乘会爆 long long

```cpp
#include <bits/stdc++.h>
#define ll long long
#define F(i,l,r) for(ll i=l;i<=r;i++)
using namespace std;const ll _=998244353,B=60;
int n,q,ch[6500005][2],tot=1,sz[6500005];
ll _g[135];
vector<int> f[6500005];
void dfs(ll p,ll de){
    if(!de){F(i,1,sz[p])f[p].push_back(0);return;}
    ll ls=ch[p][0],rs=ch[p][1];if(ls)dfs(ls,de-1);if(rs)dfs(rs,de-1);
    F(i,1,sz[p])f[p].push_back(
        ((i<=sz[ls]?f[ls][i-1]:f[rs][i-sz[ls]-1]+_g[de*2-2])
        +(i<=sz[rs]?f[rs][i-1]:f[ls][i-sz[rs]-1]+_g[de*2-2]))%_);
}
ll chk(ll l,ll r,ll k,ll p,ll de){
    if(r-l+1==(1ll<<de))return f[p][k-1];
    ll s=0,ls=ch[p][0],rs=ch[p][1],d=(1ll<<de-1);
    if(l<d){
        ll _r=min(r,d-1);
        if(k<=sz[ls])s=(s+chk(l,_r,k,ls,de-1))%_;
        else s=(s+chk(l,_r,k-sz[ls],rs,de-1)+(_r-l+1)%_*_g[de-1]%_)%_;
    }if(r>=d){
        ll _l=max(0ll,l-d),_r=r-d;
        if(k<=sz[rs])s=(s+chk(_l,_r,k,rs,de-1))%_;
        else s=(s+chk(_l,_r,k-sz[rs],ls,de-1)+(_r-_l+1)%_*_g[de-1]%_)%_;
    }return s%_;
}
int main(){scanf("%d%d",&n,&q);
    _g[0]=1;F(i,1,130)_g[i]=_g[i-1]*2%_;
    F(i,1,n){
        ll x,p=1;sz[p]++;scanf("%lld",&x);
        for(ll i=B-1;i>=0;i--)
            p=(ch[p][x>>i&1]?ch[p][x>>i&1]:ch[p][x>>i&1]=++tot),sz[p]++;
    }dfs(1,B);ll l,r,k;
    while(q--)scanf("%lld%lld%lld",&l,&r,&k),printf("%lld\n",chk(l,r,k,1,B));
    return 0;
}
```
