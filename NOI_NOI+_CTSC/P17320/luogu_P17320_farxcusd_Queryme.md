## 思路

感觉是很朴素的题啊。整个代码下来只有一个倍增就把问题解决光了。  

操作顺序是 Cherry、Chocolate、Cherry。  

先固定 Cherry 第一次选择的点 $x$。
删去 $x$ 后，原树会被分成若干个连通块。Chocolate 选择的点一定属于其中一个连通块，记这个连通块为 $H$。

其他连通块已经被第一个粉色点与 Chocolate 隔开，所以接下来只需要考虑 $H$ 内部即可。假设 Chocolate 在 $H$ 中选择了点 $b$，那么删去 $b$ 后，$H$ 会被分成若干个连通块。Cherry 的第二个粉色点落在哪个连通块中，就可以把这一整个连通块与 $b$ 隔开。所以 Cherry 一定会选择其中最大的连通块。

设删去 $b$ 后最大的连通块大小为 $s$，那么 Chocolate 最终能够保留下来的区域大小就是 $|H|-s$。

此时再从 Chocolate 的角度考虑。他希望这个值尽量大，即希望 $s$ 尽量小。所以他的选择为子连通块 $H$ 的重心。  

设删去 $H$ 的重心后，最大连通块的大小为 $siz_{\max}$，定义

$$
f(H)=|H|-siz_{\max}.
$$

对于固定的第一次选择 $x$，Chocolate 会在删去 $x$ 后形成的所有连通块中，选择 $f(H)$ 最大的那个。

$$
score(x)=n-\max f(H).
$$

$O(n)$ 枚举 $x$ 给他 ban 掉，取最大的 $score(x)$ 即可直接算出答案。所以现在的问题已经变成如何快速求出删去每个点后形成的所有连通块的 $f(H)$。  

容易观察到，删去一个点 $x$ 后，如果某个连通块位于儿子 $v$ 的方向，那么它就是完整的`subtree(v)`；而父亲方向的连通块，就是整棵树去掉`subtree(x)`后剩下的部分。所以所有需要考虑的 $H$，实际上都是某条边切断后其中一侧的连通块。所以我们直接对 $2n-2$ 条有向边去预处理它上下两部分在原图中的 $f$ 即可。

对于父子边`fa[v]-v`，定义：

* `dn[v]`表示 $v$ 下方这一侧连通块的 $f(H)$；
* `uu[v]`表示 $v$ 上方这一侧连通块的 $f(H)$。

考虑快速预处理这两个值。假设现在位于节点 $u$。显然如果 $u$ 有一个儿子 $v$ 满足 $2\cdot siz_v>m$，那么 $u$ 一定不是重心。此时的重心一定在 $u$ 的重子树内。我们直接将重链剖下来倍增加速一下就可以做到 $\log$ 的复杂度。找到重心之后就直接对儿子和父亲方向找一个最大，按照上面的式子计算即可。

接下来考虑一条边的上方部分。对于节点 $u$，当前连通块是整棵树去掉`subtree(u)`后剩下的部分，大小为 $m=n-siz_u$。

先考虑其重心是否可能在祖先方向。考虑 $u$ 的一个祖先 $a$。在当前连通块中，$a$ 的父亲方向大小为 $n-siz_a$。如果 $2(n-siz_a)>m$，说明重心一定还在更上方。同样具有单调性，再预处理一个倍增数组出来向上跳，找到最后一个满足 $2(n-siz[a])>m$ 的节点 $a$ 即可。那么事实上当前预期重心就是 $fa_a$。最后补一个`a=fa[a]`。

随后检查重心是否可能存在在非来时方向上的儿子中。设 $q$ 是 $a$ 到 $u$ 路径上的第一个儿子。由于 `subtree(u)` 已经被排除，所以 $q$ 方向在当前连通块中的实际大小不是 `siz[q]`，而是 $siz_q-siz_u$。除此之外，还需要知道 $a$ 的其他儿子中最大的一个。

所以预处理一个最大子树和非严格次大子树，找到非 $q$ 的最大子树方向即可。向下在子树内再找整个连通块重心，还是用第一次的一模一样的跳法。同样容易做到 $\log$ 以内。

预处理结束后直接 $O(n)$ 去枚举 Cherry 的先手即可。总复杂度 $O(n\log n)$。  

Code ：
```cpp
#include<bits/stdc++.h>
using namespace std;
#define fst ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
#define ll long long
#define pii pair<ll,ll>
#define mid (pl+pr>>1)
#define fi first
#define se second
const int N=1e5+10,mod=998244353;
int n,dep[N],fa[N],siz[N],mx1[N],mx2[N],id1[N],id2[N];
int jp[N][20],up[N][20],dn[N],uu[N],ans;
vector<int> g[N],dfn;
void dfs(int u,int f){
    fa[u]=f;
    siz[u]=1;
    dfn.push_back(u);
    for(int v:g[u]){
        if(v==f) continue;
        dep[v]=dep[u]+1;
        dfs(v,u);
        siz[u]+=siz[v];
    }
}
int go(int u,int m){
    for(int k=19;k>=0;k--){
        int v=jp[u][k];
        if(v&&2*siz[v]>m) u=v;
    }
    return u;
}
int main(){
    fst
    cin>>n;
    for(int i=1;i<n;i++){
        int u,v;cin>>u>>v;
        g[u].push_back(v),g[v].push_back(u);
    }
    dfs(1,0);
    for(int i:dfn){
        for(int j:g[i]){
            if(j==fa[i]) continue;
            if(mx1[i]<=siz[j]){
                mx2[i]=mx1[i];
                mx1[i]=siz[j];
                id2[i]=id1[i];
                id1[i]=j;
            }else if(mx2[i]<siz[j]){
                mx2[i]=siz[j];
                id2[i]=j;
            }
        }
    }
    for(int i:dfn){
        jp[i][0]=id1[i];
        up[i][0]=fa[i];
    }
    for(int k=1;k<=19;k++){
        for(int i:dfn){
            jp[i][k]=jp[jp[i][k-1]][k-1];
            up[i][k]=up[up[i][k-1]][k-1];
        }
    }
    for(int u=1;u<=n;u++){
        int c=go(u,siz[u]);
        int mx=max(mx1[c],siz[u]-siz[c]);
        dn[u]=siz[u]-mx;
    }
    for(int u=2;u<=n;u++){
        int m=n-siz[u],p=u;
        for(int k=19;k>=0;k--){
            int v=up[p][k];
            if(v&&2*(n-siz[v])>m) p=v;
        }
        int q=p;p=fa[p];
        int s,c;
        if(id1[p]!=q) s=mx1[p],c=id1[p];
        else s=mx2[p],c=id2[p];
        if(2*s>m){
            int c1=go(c,m);
            int mx=max(mx1[c1],m-siz[c1]);
            uu[u]=m-mx;
        }else{
            int mx=max({s,siz[q]-siz[u],n-siz[p]});
            uu[u]=m-mx;
        }
    }
    for(int x=1;x<=n;x++){
        int bd=0;
        if(x!=1) bd=max(bd,uu[x]);
        for(int v:g[x]){
            if(v!=fa[x]){
                bd=max(bd,dn[v]);
            }
        }
        ans=max(ans,n-bd);
    }
    cout<<ans<<"\n";
    return 0;
}
```
