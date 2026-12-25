## 0

无脑做法。画了一百个图。

简要题意：给定一棵带边权的树，点有黑白色，每次反转一个点的颜色，或查询所有黑点到给定路径的最短路径长度之和。

## 1

假设以 $1$ 为根，路径为 $(x,y)$。

我们先不考虑从上面（祖先）来的路径（这种路径只有可能连在 $\text{lca}(x,y)$ 上），只考虑子树内的路径。

记 $u$ 子树内的黑点集合为 $S_u$，集合大小为 $s_u=|S_u|$，节点深度为 $d_u$。

不妨先来考虑连到 $x$ 子树内的连到 $x$ 的黑点路径长度和。

此时 $x$ 作为所有 $i\in S_x$ 的父亲，这部分的贡献为 $\sum_{i\in S_x}d_i-d_x=\sum_{i\in S_x}d_i-s_xd_x$。

把前面的一堆东西简化一下，记为 $f_u=\sum_{i\in S_u}dep_i$，那么这个式子就是 $f_x-s_xd_x$。

现在考虑 $x$ 的父亲，记为 $p$，能够连到它的黑点在 $p$ 除了 $x$ 的其它子树里。

于是 $p$ 的贡献是 $S_p$ 内所有黑点的贡献，减去其中在 $x$ 子树内的黑点的贡献。写出来就是 $(\sum_{i\in S_p}d_i-d_p)-(\sum_{i\in S_x}d_i-d_p)=f_p-f_x-(s_p-s_x)d_p$。

我们把 $x$ 的贡献和 $p$ 的贡献加在一起，得到：$f_p-s_pd_p-s_x(d_x-d_p)$。可以看到 $f_x$ 被消掉了。

继续考虑 $p$ 的父亲，$p$ 父亲的父亲，……然后你可以发现规律：除了最浅的点（即 $\text{lca}$），路径上所有的 $f_u$ 都被祖先的贡献消掉了，并且会剩一个 $-s_u(d_u-d_{fa_u})$ 状物。

$d_u-d_{fa_u}$ 就是边 $(u,fa_u)$ 的边权，记为 $a_u$，将这个东西记为 $g_u=s_ua_u$。

也可以感性理解一下这个，相当于是假设 $fa_u$ 子树内的所有黑点（包括 $u$ 子树内的不合法点）都连到 $fa_u$ 的路径和，和真实的连到 $fa_u$ 的黑点路径和的差值，就是 $u$ 子树内的 $s_u$ 个不合法点，他们多算了 $a_u$ 这条边权，需要减掉。

记 $z=\text{lca}(x,y)$，那么如果只考虑子树上来的黑点路径，答案为 $f_z-s_zd_z-\sum_{u\in(x,y),u\ne z}g_u$。

## 2

接下来考虑从祖先方向来的黑点路径，此时他们都会连到 $z=\text{lca}(x,y)$ 处。

考虑它们与 $z$ 的 $\text{lca}$ 都在路径 $(1,z)$，即 $z$ 的根链上。

这一部分和 $\bold1$ 是差不多的，分别考虑每个点作为 $\text{lca}(i,z)$ 的贡献即可。

具体地：考虑根链上的某个点 $u$，记 $p=fa_u$，那么 $p$ 的贡献就是 $p$ 除 $u$ 以外的子树内的黑点。

所以拿 $p$ 子树减掉 $u$ 子树内（不以 $p$ 为 $\text{lca}$）的黑点的贡献，写出来就是：
$$
(\sum_{i\in S_p}d_i+d_z-2d_p)-(\sum_{i\in S_u}d_i+d_z-2d_p) \\
=f_p-f_u+(s_p-s_u)d_z-2(s_p-s_u)d_p
$$
同样的，把根链上每个点的贡献加起来。

第一部分 $f_p-f_u$，除了 $f_1-f_z$ 路径上的 $f$ 都被消掉了；

第二部分 $(s_p-s_u)d_z$，$d_z$ 是定值，除了 $(s_1-s_z)d_z$ 又都被消掉了；

第三部分用类似 $\bold1$ 的思想组合 $s_u$ 相同的，得到 $-2\sum_{u\in(1,z)}g_u+2s_zd_z$。

于是只考虑祖先方向下来的黑点路径和就是 $f_1-f_z+s_1d_z+s_zd_z-2\sum_{u\in(1,z)}g_u$。

## 3

然后把两部分的贡献拼在一起即可，发现 $f_z$ 和 $s_zd_z$ 这两项立刻又消掉了。

现在的式子是：$f_1+s_1d_z-\sum_{u\in(x,y),u\ne z}g_u-2\sum_{u\in(1,z)}g_u$。

仔细一瞪，把后面的 $-2\sum_{u\in(1,z)}g_u$ 拆成两份补到前面，刚好把 $x$ 的根链 $(1,x)$ 和 $y$ 的根链 $(1,y)$ 补齐了！

于是最后的答案是：$f_1+s_1d_z-\sum_{u\in(1,x)}g_u-\sum_{u\in(1,y)}g_u$。

## 4

现在可以来算这个东西了。

$f_1=\sum_{i\in S_1}d_i$，即所有黑点的深度和；$s_1$ 为黑点数量；$d_z$ 为 $\text{lca}(x,y)$ 的深度。这是简单的。

于是只要对于 $x$ 求出 $\sum_{u\in(1,x)}s_ua_u$，即根链上子树内黑点数量和父边权乘积的和，就做完这道题了。

我们翻转一个点的颜色，实际上相当于对根链上的 $s_u$ 全部加一或减一。

于是这就相当于区间加特定数，区间求和，无脑树剖+线段树即可。

## 5

代码中的 `dep[]` 为文中的 $d$，`tot` 为 $f_1$，`cnt` 为 $s_1$。

因为题面里说边权可能为零，直接拿深度比较求 $\text{lca}$ 可能会出锅（？），所以另外拿了一个根链节点数量 `d[]` 来算。但是似乎没卡。

:::info[代码]
```cpp
#include<bits/stdc++.h>
constexpr int rSiz=1<<21;
char rBuf[rSiz],*p1=rBuf,*p2=rBuf;
#define gc() (p1==p2&&(p2=(p1=rBuf)+fread(rBuf,1,rSiz,stdin),p1==p2)?EOF:*p1++)
template<class T>void rd(T&x){
    char ch=gc();
    for(;ch<'0'||ch>'9';ch=gc());
    for(x=0;ch>='0'&&ch<='9';ch=gc())
        x=(x<<1)+(x<<3)+(ch^48);
}
constexpr int _=2e5+5;
int n,q,T,a[_],b[_];
std::vector<std::pair<int,int> >e[_];
int fat[_],son[_],siz[_],d[_];
long long dep[_];
void dfs1(int u,int fa){
    siz[u]=1;d[u]=d[fat[u]=fa]+1;
    for(auto[v,w]:e[u])if(v^fa){
        dep[v]=dep[u]+(a[v]=w);
        dfs1(v,u);siz[u]+=siz[v];
        if(siz[v]>siz[son[u]])son[u]=v;
    }
}
int top[_],dfn[_],nfd[_],dfscnt;
void dfs2(int u,int rt){
    top[u]=rt;nfd[dfn[u]=++dfscnt]=u;
    if(son[u])dfs2(son[u],rt);
    for(auto[v,w]:e[u])if(v^fat[u]&&v^son[u])dfs2(v,v);
}
#define mid ((l+r)>>1)
struct node{long long val,sum;int tag;}t[_<<2];
void Add(int x,int v){t[x].val+=t[x].sum*v;t[x].tag+=v;}
void Pdn(int x){
    auto&v=t[x].tag;
    if(v)Add(x<<1,v),Add(x<<1|1,v),v=0;
}
void Bld(int x,int l,int r){
    t[x].val=t[x].tag=0;if(l==r)return t[x].sum=a[nfd[l]],void();
    Bld(x<<1,l,mid);Bld(x<<1|1,mid+1,r);t[x].sum=t[x<<1].sum+t[x<<1|1].sum;
}
void Chg(int x,int l,int r,int L,int R,int v){
    if(L<=l&&r<=R)return Add(x,v),void();
    Pdn(x);
    if(L<=mid)Chg(x<<1,l,mid,L,R,v);
    if(R>mid)Chg(x<<1|1,mid+1,r,L,R,v);
    t[x].val=t[x<<1].val+t[x<<1|1].val;
}
long long Qry(int x,int l,int r,int L,int R){
    if(L<=l&&r<=R)return t[x].val;
    Pdn(x);long long val=0;
    if(L<=mid)val=Qry(x<<1,l,mid,L,R);
    if(R>mid)val+=Qry(x<<1|1,mid+1,r,L,R);
    return val;
}
int cnt;
long long tot,ans;
void Upd(int x){
    int v=1;
    if(!b[x])v=-1;
    tot+=dep[x]*v;cnt+=v;
    for(;x;x=fat[top[x]])Chg(1,1,n,dfn[top[x]],dfn[x],v);
}
long long Ask(int x){
    long long val=0;
    for(;x;x=fat[top[x]])val+=Qry(1,1,n,dfn[top[x]],dfn[x]);
    return val;
}
int lca(int x,int y){
    for(;top[x]^top[y];){
        if(d[top[x]]<d[top[y]])std::swap(x,y);
        x=fat[top[x]];
    }
    return d[x]<d[y]?x:y;
}
int main(){
    rd(n),rd(q),rd(T);
    for(int i=1,u,v,w;i<n;++i){
        rd(u),rd(v),rd(w);
        e[u].push_back({v,w}),e[v].push_back({u,w});
    }
    dfs1(1,0);dfs2(1,1);Bld(1,1,n);
    for(int i=1;i<=n;++i){
        rd(b[i]);if(b[i])Upd(i);
    }
    for(int op,x,y;q;--q){
        rd(op),rd(x);
        if(op&1)b[x]^=1,Upd(x);
        else rd(y),printf("%lld\n",tot+dep[lca(x,y)]*cnt-Ask(x)-Ask(y));
    }
}
```
:::
