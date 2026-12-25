这里是验题人题解喵。

下面记点 $x$ 的权值为 $\text{val}_x$。

首先我们考虑 2 操作。

对点的颜色分类讨论：

1. 如果要在粉色点（即下图中的 $v$）上加上 $a$
   ![](https://cdn.luogu.com.cn/upload/image_hosting/ffb7mduw.png)

    那么造成贡献的就是用黄色框起来的两部分点。

    于是我们考虑定义 $\text{tag}_{1,u}$ 表示对于 $u$ 子树内的任意点 $x$，如果 $x$ 到 $u$ 的路径（不包含 $u$）上**没有**粉色点，那么 $\text{val}_x\leftarrow \text{val}_x +\text{tag}_{1,u}$。

    那么我们只需修改：

    $$\text{tag}_{1,u}\leftarrow \text{tag}_{1,u}+a\\\text{tag}_{1,v}\leftarrow \text{tag}_{1,v}+a$$

3. 如果要在白色点（即下图中的 $x$）上加上 $a$:
  ![](https://cdn.luogu.com.cn/upload/image_hosting/gbqem5ly.png)

    那么造成贡献的就是用黄色框起来的两部分点。（请注意 $w$ 并不在黄色框内）

   类似地我们修改：

   $$\text{tag}_{1,u}\leftarrow \text{tag}_{1,u}+a\\\text{tag}_{1,v}\leftarrow \text{tag}_{1,v}+a\\\text{tag}_{1,w}\leftarrow \text{tag}_{1,w}-a$$

   但是我们发现第三个黄色框内的无法计算，于是我们定义 $\text{tag}_{2,u}$ 表示对于 $u$ 子树内的任意点 $x$，如果 $x$ 到 $u$ 的路径（不包含 $u$）上**恰有一个**粉色点，那么 $\text{val}_x\leftarrow \text{val}_x +\text{tag}_{2,u}$。

    那么我们只需要额外修改：

   $$\text{tag}_{2,w}\leftarrow \text{tag}_{2,w}+a$$

发现上面的操作需要我们找到一个点的深度最深的粉色祖先。这个可以考虑重链剖分，每条链开个 `set` 维护粉色点的深度，每次跳重链的时候可以 $O(1)$ 查询当前重链上的最浅的粉色点的深度，否则 $O(\log)$ 查找前驱。注意到查找前驱操作只会进行一次，总复杂度 $O(\log n)$。

考虑 3 操作：

![](https://cdn.luogu.com.cn/upload/image_hosting/4ul6c0zr.png)

如图所示，假设我们需要求左下方的点的答案，我们只需要加上第一个黄色框的 $\text{tag}_1$ 之和和第二个黄色框的 $\text{tag}_2$ 之和，而操作是单点加链求和，容易转化为子树加单点求和，这部分复杂度为 $O(\log n)$。


考虑 1 操作：

如图所示，我们把它分成四个部分讨论：

![](https://cdn.luogu.com.cn/upload/image_hosting/zmv6zb55.png)

假设我们现在要改 c 部分的最上面的点 $u$。

1. 粉 $\rightarrow$ 白：

   那么对于 c 部分的点，原来的答案应该是：$\text{tag}_{1,c}+\text{tag}_{2,b}$，但是修改后答案变成了 $\text{tag}_{1,c}+\text{tag}_{1,b}+\text{tag}_{2,a}$，因此，我们需要让 $\text{tag}_{1,c}\leftarrow \text{tag}_{1,c}+\text{tag}_{2,b}-\text{tag}_{1,b}-\text{tag}_{2,a}$。

   对于 d 部分的点，原来的答案应该是：$\text{tag}_{1,d}+\text{tag}_{2,c}$，但是修改后答案变成了 $\text{tag}_{1,d}+\text{tag}_{2,c}+\text{tag}_{2,b}$，因此，我们需要让 $\text{tag}_{2,c}\leftarrow \text{tag}_{2,c}-\text{tag}_{2,b}$。

2. 白 $\rightarrow$ 粉：

   类似地，我们有：

   $$\begin{aligned}&\text{tag}_{1,c}\leftarrow \text{tag}_{1,c}+\text{tag}_{1,b}+\text{tag}_{2,b}-\text{tag}_{2,a}\\&\text{tag}_{2,c}\leftarrow \text{tag}_{2,c}+\text{tag}_{2,b}\end{aligned}$$

至此，我们在 $O(n\log n)$ 复杂度内解决了问题喵。

代码如下：

```cpp
#include"bits/stdc++.h"
using namespace std;
using uint=unsigned;
const int maxn=1e6+5;
int id[maxn],dfn[maxn],top[maxn],fa[maxn],sz[maxn],son[maxn],dep[maxn],n,m,cnt;
bool col[maxn];
vector<int> G[maxn];
set<int> st[maxn];
struct BIT {
    uint f[maxn];
    inline void ins(int u,uint w) {
        for(;u<=n;u+=u&-u) f[u]+=w;
    }
    inline uint ask(int u) {
        uint r=0;
        for(;u;u-=u&-u) r+=f[u];
        return r;
    }
    inline void add(int l,int r,uint w) {
        ins(l,w); ins(r+1,-w);
    }
}lxt[2];
void dfs(int u) {
    sz[u]=1;
    for(int v:G[u]) {
        dep[v]=dep[u]+1;
        dfs(v); sz[u]+=sz[v];
        if(sz[son[u]]<sz[v]) son[u]=v;
    }
}
void dfs2(int u,int fir) {
    top[u]=fir; dfn[id[u]=++cnt]=u;
    if(col[u]) st[top[u]].insert(id[u]);
    if(son[u]) dfs2(son[u],fir);
    for(int v:G[u]) if(v!=son[u]) dfs2(v,v);
}
inline int fcur(int u) {
    while(u) {
        if(st[top[u]].empty()||id[u]<*st[top[u]].begin()) u=fa[top[u]];
        else return dfn[*(--st[top[u]].upper_bound(id[u]))];
    }
    return 0;
}
inline int fpre(int u) {
    if(col[u]) return 0;
    while(u) {
        if(st[top[u]].empty()||id[u]<(*st[top[u]].begin())) {
            if(col[fa[top[u]]]) return top[u];
            else u=fa[top[u]];
        } else {
            return dfn[*(--st[top[u]].upper_bound(id[u]))+1];
        }
    }
    return 0;
}
inline void mdf(int u,uint w) {
    if(col[u]) {
        int an=fpre(fa[u]);
        lxt[0].add(id[u],id[u]+sz[u]-1,w);
        if(an) lxt[0].add(id[an],id[an]+sz[an]-1,w);
    } else {
        u=fpre(u); int an=fa[u];
        lxt[0].add(id[u],id[u]+sz[u]-1,-w);
        lxt[1].add(id[u],id[u]+sz[u]-1,w);
        if(an) lxt[0].add(id[an],id[an]+sz[an]-1,w);
        an=fpre(fa[an]);
        if(an) lxt[0].add(id[an],id[an]+sz[an]-1,w);
    }
}
inline void fip(int u) {
    if(col[u]) {
        int an=fa[fcur(fa[u])],aan=fa[fcur(an)];
        uint b0=lxt[0].ask(id[fa[u]])-lxt[0].ask(id[an]),b1=lxt[1].ask(id[fa[u]])-lxt[1].ask(id[an]);
        uint c1=lxt[1].ask(id[an])-lxt[1].ask(id[aan]);
        lxt[0].add(id[u],id[u]+sz[u]-1,b1-b0-c1);
        lxt[1].add(id[u],id[u]+sz[u]-1,-b1);
        st[top[u]].erase(id[u]);
    } else {
        int an=fa[fcur(u)],aan=fa[fcur(an)];
        uint b0=lxt[0].ask(id[fa[u]])-lxt[0].ask(id[an]),b1=lxt[1].ask(id[fa[u]])-lxt[1].ask(id[an]);
        uint c1=lxt[1].ask(id[an])-lxt[1].ask(id[aan]);
        lxt[0].add(id[u],id[u]+sz[u]-1,b0+c1-b1);
        lxt[1].add(id[u],id[u]+sz[u]-1,b1);
        st[top[u]].insert(id[u]);
    }
    col[u]^=1;
}
inline uint ask(int u) {
    int an=fa[fcur(u)],aan=fa[fcur(an)];
    return lxt[0].ask(id[u])-lxt[0].ask(id[an])+lxt[1].ask(id[an])-lxt[1].ask(id[aan]);
}
int main() {
    ios::sync_with_stdio(0); cin>>n>>m;
    string S; cin>>S;
    for(int i=0;i<n;++i) col[i+1]=(S[i]=='P');
    for(int i=2;i<=n;++i) cin>>fa[i],G[fa[i]].push_back(i);
    ++n;
    col[n]=1; fa[1]=n; dep[n]=1;
    G[n].push_back(1);
    dfs(n); dfs2(n,n);
    while(m--) {
        int op,x; cin>>op>>x;
        if(op==1) fip(x);
        if(op==2) {
            int y; cin>>y; mdf(x,y);
        } if(op==3) cout<<ask(x)<<'\n';
    }
    return 0;
}
```
