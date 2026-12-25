> 给定一棵树，边有向且有权，造船需 $L$ 的时间，坐船顺走边权为 $a_i - z_i$，逆走边权为 $a_i + z_i$，不坐船边权为定值 $L$，$q$ 组询问，回答 $u,v$ 之间最短路。
> 
> $1 \le n,q \le 2\times 10^5,0 < a_i,L \le 10^5$。

怎么把几个做法拼起来了，第一篇题解的做法改不出来啊。

考虑单组怎么做，换一下根，然后设 $f_{i,0/1}$ 表示第 $i$ 个点当前有没有船即可。

这个转移很简单，而我们需要支持快速合并链，考虑套上矩阵，更具体地，我们对每一条链定义：

1. $a$ 这条链进出时都没船
2. $b$ 这条链进入之前有船，出链前没船。
3. $c$ 这条链进入之前没船，出链前有船。
4. $d$ 这条链进入时就有船，出链前还有船。

注意此处定义进入时有船是其之前的链造过船了，而不是在这条链进入后再造船，所以答案统计处不应带上 $b,d$，同理，定义是在出链前有船，则在最后链中最后一条边前造过船了，所以 $c,d$ 的初值应该是坐船的。

根据含义容易写出合并。其实此处合并就是原 dp 转移矩阵的 $(\min,+)$ 矩阵乘法。

因为没有修改，所以不需要线段树，倍增维护即可，注意要维护两个方向进出的矩阵，复杂度 $O(n\log n)$。

```cpp
const ll N=2e5+5,M=1e5+5;
ll n,l,q,fa[21][N],dep[N];
vector<tuple<ll,ll,ll,ll>> g[N];
struct node{ll a,b,c,d;}f1[21][N],f2[21][N];
/*
a 两头无
b 上有下无
c 上无下有
d 两头有
*/
inline node merge(node x,node y)
{
    if(x.a==-1) return y;if(y.a==-1) return x;
    node c={inf,inf,inf,inf};
    c.a=min({x.a+y.a,x.c+y.b}),
    c.b=min({x.b+y.a,x.d+y.b}),
    c.c=min({x.c+y.d,x.a+y.c}),
    c.d=min({x.d+y.d,x.b+y.c});
    return c;
}
inline void dfs(ll x,ll f)
{
    dep[x]=dep[f]+1,fa[0][x]=f;
    fo(1,i,20)
        fa[i][x]=fa[i-1][fa[i-1][x]],
        f1[i][x]=merge(f1[i-1][fa[i-1][x]],f1[i-1][x]),
        f2[i][x]=merge(f2[i-1][x],f2[i-1][fa[i-1][x]]);
    for(auto [y,a,z,ty]:g[x]) if(y!=f) (!ty?z=-z:1ll),
        f1[0][y]={a,a,a+z+l,a+z},
        f2[0][y]={a,a,a-z+l,a-z},dfs(y,x);
}
inline ll LCA(ll y,ll x)
{
    if(x==y) return 0;node a={-1,0,0,0},b={-1,0,0,0};
    if(dep[x]>dep[y]) Fo(20,i,0) if(dep[fa[i][x]]>=dep[y]) a=merge(f1[i][x],a),x=fa[i][x];
    if(dep[x]<dep[y]) Fo(20,i,0) if(dep[fa[i][y]]>=dep[x]) b=merge(b,f2[i][y]),y=fa[i][y];
    if(x==y) return a=merge(b,a),min({a.a,a.c});
    Fo(20,i,0) if(fa[i][x]!=fa[i][y]) a=merge(f1[i][x],a),b=merge(b,f2[i][y]),x=fa[i][x],y=fa[i][y];
    a=merge(f1[0][x],a),b=merge(b,f2[0][y]),a=merge(b,a);return min({a.a,a.c});
}
signed main(){
    read(n,l,q);ll u,v,a,z,ty;fo(1,i,n-1) read(u,v,a,z,ty),g[v].pb({u,a,z,ty}),g[u].pb({v,a,z,ty^1});
    dfs(1,0);fo(1,i,q) read(u,v),wr(LCA(u,v)),pr;
    return 0;
}
``````
