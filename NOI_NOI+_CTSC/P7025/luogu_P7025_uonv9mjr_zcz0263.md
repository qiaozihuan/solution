## 题意
有一张无向图，让你找出任意一对点对 $(u,v)$ 以及 $u\rightarrow v$ 的三条简单路径，使得这三条路径经过的非 $u,v$ 点没有交集，找不到输出 $-1$。

## 做法
放到 DFS 树上考虑，使用 Tarjan 算法，在原本 Tarjan 算法的基础上做修改。 
- 定义
  - $subtree_u$：表示 DFS 树中以 $u$ 为根的子树。
  - $fa_u$：表示 DFS 树中 $u$ 点的父亲结点。
  - $rnk_x$：表示 dfn 序为 $x$ 的点。
  - $low_1[u]$：表示 $subtree_u$ 中不直接走向 $fa_u$ 可以直接到达的最小 dfn 序。即原算法中的 $low$。
  - $ed_1[u]$：表示 $subtree_u$ 中更新 $low_1[u]$ 的点。
  - $low_2[u]$：表示 $subtree_u$ 中不通过 $ed_1[u]$ 所在的以 $u$ 的儿子为根的子树，且不直接走向 $fa_u$ 可以直接到达的最小 dfn 序。
  - $ed_2[u]$：表示 $subtree_u$ 中更新 $low_2[u]$ 的点。

我们分类讨论在什么情况下才会有满足题目要求的 $(u,v)$ ： 

  
- 情况 $1$：$lc=u$ 或 $lc=v$：  
    将 $ed_1[u]$ 记作 $x$，$ed_2[u]$ 记作 $y$，$rnk_{low_1[u]}$ 记作 $p_1$，$rnk_{low_2[u]}$ 记作 $p_2$，$lca(u,v)$ 记作 $lc$。
  
    
  先假设一种情况：  
  ![](https://cdn.luogu.com.cn/upload/image_hosting/jii9k13r.png)
  
  此时 $p_2$ 即为一个与 $u$ 配对的合法的 $v$，三条道路分别为 $u\rightarrow p_2$、$u\rightarrow x\rightarrow p_2$、$u\rightarrow y\rightarrow p_1\rightarrow p_2$，不难看出在这种情况下，只有图中的构造才有可能使 $v$ 为 $u$ 的祖先（或考虑连向的 dfn 序更大的返祖边，但一定被图中构造包括）。反之亦然。  

- 情况 $2$：$lc\not=v$ 且 $lc\not=u$：  
  将 $rnk_{low_1[u]}$ 记作 $p$，$rnk_{low_1[v]}$ 记作 $q$，$lca(u,v)$ 记作 $lc$。

  我们先假设一组 $u,v$ 并尝试构造至满足条件：  
  ![](https://cdn.luogu.com.cn/upload/image_hosting/rm0apuef.png)  
  根据无向图的 DFS 树没有横叉边的性质，只能从 $u$ 或 $v$ 向 $lc$ 以上的点建返祖边才可能满足条件。

  建边后，以 $p$ 更深的构造为例（其他方式同理）：  
    ![](https://cdn.luogu.com.cn/upload/image_hosting/m2o8pkyr.png)

    此时 $lc$ 和 $p$ 的关系满足情况 $1$，所以这种情况不需要考虑。 

最后发现我们只需要在 $x$ 点的 tarjan 结束后判断是否存在 $low_2[x]$ 即可，如果有，则 $(x,low_1[x])$ 为一组解。 
  
## code
```cpp
#include<bits/stdc++.h>
using namespace std;
#define vi vector<int>
#define bi basic_string<int>
#define vvi vector<vi>
#define pb push_back
#define rep(x,y,z) for(int x=(y);x<=(z);x++)
#define all(x) x.begin(),x.end()
int _;
void solve();
main(){
    ios::sync_with_stdio(0),cin.tie(nullptr);
    for(cin>>_;_--;solve());
}
void solve(){
    int n,m;
    cin>>n>>m;
    int dnt=0,s=0,t=0;
    vvi g(n+5);
    vi dfn(n+5),low1(n+5),low2(n+5),ed1(n+5),ed2(n+5),fa(n+5),rnk(n+5);
    rep(i,1,m){
        int u,v;
        cin>>u>>v;
        g[u].pb(v);
        g[v].pb(u);
    }
    auto tarjan=[&](int u,int f,auto&&self)->void {
        fa[u]=f;
        rnk[dfn[u]=low1[u]=low2[u]=++dnt]=u;
        ed1[u]=ed2[u]=u;
        for(int&v:g[u]){
            if(s|t) return;
            if(v==f) continue;
            if(!dfn[v]){
                self(v,u,self);
                if(low1[v]<low1[u]){
                    low2[u]=low1[u];
                    ed2[u]=ed1[u];
                    low1[u]=low1[v];
                    ed1[u]=ed1[v];
                }else if(low1[v]<low2[u]){
                    low2[u]=low1[v];
                    ed2[u]=ed1[v];
                }
            }else{
                if(dfn[v]<low1[u]){
                    low2[u]=low1[u];
                    ed2[u]=ed1[u];
                    low1[u]=dfn[v];
                    ed1[u]=u;
                }else if(dfn[v]<low2[u]){
                    low2[u]=dfn[v];
                    ed2[u]=u;
                }
            }
            if(low2[u]<dfn[u]) s=u,t=rnk[low2[u]];
        }
    };
    auto getpth=[&](int u,int v)->bi {
        bi res;
        for(;v^u;v=fa[v]) res+=v;
        res+=v;
        reverse(all(res));
        return res;
    };
    rep(i,1,n) if(!dfn[i]) tarjan(i,0,tarjan); 
    auto prt=[&](const auto&s)->void {
        cout<<s.size()<<" ";
        for(int i:s) cout<<i<<" ";
        cout<<"\n";
    };
    if(!(s|t)){
        cout<<"-1\n";
    }else{
        cout<<s<<" "<<t<<"\n";
        prt(getpth(t,s)|views::reverse);
        prt(getpth(s,ed1[s])+getpth(rnk[low1[s]],t));
        prt(getpth(s,ed2[s])+t);
    }
}
```
---
特别感谢：[@RailgunZzzz](https://www.luogu.com.cn/user/586905#article)
