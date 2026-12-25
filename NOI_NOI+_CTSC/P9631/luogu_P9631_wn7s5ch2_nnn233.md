# 题解：P9631 \[ICPC 2020 Nanjing R] Just Another Game of Stones

[题目传送门](https://www.luogu.com.cn/problem/P9631)

> ## 题意简述
>
> 给定一个序列 A，维护两种操作：
>
> - 区间 $\max(a_i,x)$；
> - 用区间 $[l,r]$ 的数加上 $x$ 玩一局 Nim 游戏，求有多少种方案在**进行一次操作后**游戏变为**先手必败**状态。

前置芝士：吉司机线段树，简单博弈论。

---

### 解题思路

如果你学过吉司机线段树或做过 [P6242	【模板】线段树 3（区间最值操作、区间历史最值）](https://www.luogu.com.cn/problem/P6242)，那操作一是相对好维护的，重点在操作二。

---

### 操作二

操作二其实就是简单 Nim 问题，如果你学过或看过博弈论（没学过建议详细阅读 [OI Wiki 中 Nim 游戏 部分](https://oi-wiki.org/math/game-theory/impartial-game/#nim-%E5%92%8C)），一定知道 Nim 问题的结论：

> 定义 Nim 和 $=a_1 \oplus a_2 \oplus \ldots \oplus a_n$。\
> 当且仅当 Nim 和为 0 时，该状态为必败状态；否则该状态为必胜状态。

那操作二实际要求的是什么？进行一次操作使得 Nim 和为 $0$ 有多少种方案，怎么求呢？其实在 [OI Wiki 中 Nim 和 部分关于 定理 2 的证明](https://oi-wiki.org/math/game-theory/impartial-game/#%E8%AF%81%E6%98%8E) 基本已经告诉你了。

> 定理 2：对于 $a_1 \oplus a_2 \oplus \ldots \oplus a_n \neq 0$ 的局面，一定存在某种移动使得 $a_1 \oplus a_2 \oplus \ldots \oplus a_n = 0$。
>
> 不妨假设 $a_1 \oplus a_2 \oplus \ldots a_n = k \neq 0$。如果我们要将 $a_i$ 改为 $a_i'$，则 $a_i'=a_i \oplus k$。
>
> 假设 $k$ 的二进制最高位 $1$ 为 $d$，即 $2^d \le k < 2^{d + 1}$。根据异或定义，一定有奇数个 **$a_i$ 的二进制第 $d$ 位为 $1$。满足这个条件的 $a_i$ 一定也满足 $a_i > a_i \oplus k$**，因而这也是个合法的移动。

精简一点，设 $a_1 \oplus a_2 \oplus \ldots a_n = k \neq 0$，$k$ 的二进制最高位 $1$ 为 $d$，只用统计一下区间内有多少个 $a_i$ 的二进制第 $d$ 位为 $1$ 就是答案了。

那这个要怎么快速维护呢？

我们维护异或和来快速求出 $k$，同时维护二进制下第 $i$ 位为 $1$ 的数的数量来快速查询就行了。

至于询问中额外的一堆石子数为 $x$ 的石堆，说实话意义不明，可能是防一手其他的奇怪算法吧，总之查询完区间信息后把关于 $x$ 的信息合并进去就好了。

线段树信息合并 $O(\log n)$，单次操作 $O(\log^2 n)$，总复杂度 $O(m\log^2 n)$。

### CODE

```
//#pragma GCC optimize(3,"Ofast","inline")
#include<bits/stdc++.h>
using namespace std;
bool Mbe;
//#define int long long
#define pb emplace_back
typedef long long ll;
const int mod=1e9+7;
const int N=2e5+50;
const int inf=2e9;
int n,m,q,k;
int a[N];
#define lc (u<<1)
#define rc (lc|1)
#define mid (l+r>>1)
#define ls lc,l,mid
#define rs rc,mid+1,r
#define root 1,1,n
struct segtree_beats{
    int mf,ms,mt,xors;
    int f[32];
    int tag;
}t[N<<2];
inline int lb(int x){return x&-x;}
inline void pushup(int u){
    t[u].mf=min(t[lc].mf,t[rc].mf);
    t[u].ms=min(t[u].mf==t[lc].mf?t[lc].ms:t[lc].mf,t[u].mf==t[rc].mf?t[rc].ms:t[rc].mf);
    t[u].mt=(t[u].mf==t[lc].mf?t[lc].mt:0)+(t[u].mf==t[rc].mf?t[rc].mt:0);
    t[u].xors=t[lc].xors^t[rc].xors;
    for(int i=0;i<=31;i++)t[u].f[i]=t[lc].f[i]+t[rc].f[i];
}
inline void build(int u,int l,int r){
    t[u].tag=0;
    if(l==r){
        t[u].mf=t[u].xors=a[l],t[u].ms=inf,t[u].mt=1;
        for(int i=0;(1<<i)<=a[l];i++)if((1<<i)&a[l])t[u].f[i]++;
        return ;
    }
    build(ls);
    build(rs);
    pushup(u);
}
inline void work(int u,int v){
    if(t[u].mt%2)t[u].xors^=t[u].mf;
    for(int i=0;(1<<i)<=t[u].mf;i++)if((1<<i)&t[u].mf)t[u].f[i]-=t[u].mt;
    t[u].mf+=v,t[u].tag+=v;
    for(int i=0;(1<<i)<=t[u].mf;i++)if((1<<i)&t[u].mf)t[u].f[i]+=t[u].mt;
    if(t[u].mt%2)t[u].xors^=t[u].mf;
}
inline void pushdown(int u){
    int mini=min(t[lc].mf,t[rc].mf);
    if(t[lc].mf==mini)work(lc,t[u].tag);
    if(t[rc].mf==mini)work(rc,t[u].tag);
    t[u].tag=0;
}
inline void update(int u,int l,int r,int s,int e,int v){
    if(s<=l&&r<=e){
        if(v<=t[u].mf)return;
        if(v<t[u].ms){
            work(u,v-t[u].mf);
            return ;
        }
    }
    pushdown(u);
    if(s<=mid)update(ls,s,e,v);
    if(mid<e)update(rs,s,e,v);
    pushup(u);
}
inline segtree_beats merge(segtree_beats x,segtree_beats y){
    segtree_beats res;
    res.xors=x.xors^y.xors;
    for(int i=0;i<=31;i++){
        res.f[i]=x.f[i]+y.f[i];
    }
    return res;
}
inline segtree_beats query(int u,int l,int r,int s,int e){
    if(s<=l&&r<=e)return t[u];
    pushdown(u);
    if(s<=mid&&mid<e)return merge(query(ls,s,e),query(rs,s,e));
    if(s<=mid)return query(ls,s,e);
    if(mid<e)return query(rs,s,e);
}
bool Med;
signed main(){
    cerr<<fabs(&Med-&Mbe)/1048576.0<<"MB\n";
    //ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
    #ifndef ONLINE_JUDGE
    freopen("in.in","r",stdin);
    freopen("a.out","w",stdout);
    #endif
    //freopen("P9631.cpp.in","r",stdin);
    //freopen("P9631.cpp.out","w",stdout);
    cin>>n>>q;
    for(int i=1;i<=n;i++)cin>>a[i];
    build(root);
    while(q--){
        int opt,l,r,x;
        cin>>opt>>l>>r>>x;
        if(opt==1)update(root,l,r,x);
        else{
            segtree_beats tmp=query(root,l,r);
            ll ans=0;
            for(int i=0;(1<<i)<=x;i++)if((1<<i)&x)tmp.f[i]++;
            tmp.xors^=x;
            if(tmp.xors){
                for(int i=0;(1<<i)<=tmp.xors;i++)if((1<<i)&tmp.xors)k=i;
                ans+=tmp.f[k];
                // cout<<tmp.xors<<" "<<k<<"!\n";
            }else ans=0;
            // for(int i=0;i<=31;i++)cout<<tmp.f[i]<<" ";cout<<"\n";
            cout<<ans<<'\n';
        }
    }
    cerr<<"\n"<<clock()*1.0/CLOCKS_PER_SEC*1000<<"ms\n";
    return 0;
}
/*
 
*/
 
/*
文件名: P9631.cpp
创建时间: 2025-04-01 08:33:11
作者: nnn233
*/
```
