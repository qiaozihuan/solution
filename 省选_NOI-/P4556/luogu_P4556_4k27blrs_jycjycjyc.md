这是一道线段树合并的模板题。

顾名思义，线段树合并就是将两个结构相同的线段树合并到一起的算法。

具体地，对于两个线段树 $T_1$ 和 $T_2$，我们将这两棵线段树合并到 $T_3$ 上，即：对于所有的节点 $p$，令 $T_{3,p} = \operatorname{merge(T_{1,p},T_{2,p})}$。

但是如果将 $m$ 棵线段树合并到一起的时间和空间都是 $O(nm)$ 的，有点倒闭。

所以我们动态开点。

具体地，我们设在 $T_1$ 上递归到了 $u$，$T_2$ 上递归到了 $v$。若 $u$ 为空，则返回 $v$；反之亦然。若递归到了叶子节点，则直接合并。在向上回溯的过程中 ``pushup`` 即可。

伪代码如下~~其实是搬的 OI Wiki~~

```cpp line-numbers
int merge(int a, int b, int l, int r) {
  if (!a) return b;
  if (!b) return a;
  if (l == r) {
    // do something...
    return a;
  }
  int mid = (l + r) >> 1;
  tr[a].l = merge(tr[a].l, tr[b].l, l, mid);
  tr[a].r = merge(tr[a].r, tr[b].r, mid + 1, r);
  pushup(a);
  return a;
}
```

在这题上，一个很显然的思路是我对每一个树上的点都开一个权值线段树，然后大力统计答案。

很显然这样会倒闭，那么我们开动态开点线段树。

感觉还是很倒闭啊，要一个路径上的插入，这怎么办？树剖？那样好像是两只 $\log$ 的，怎么这么倒闭。

其实剖剖剖好像也能过。

其实不用树剖，我们在提高组的时候学过树上差分，我们只需要在 $x,y$ 加入 $z$，在 $\operatorname{lca(x,y)}$ 和 $fa_{\operatorname{lca(x,y)}}$ 减去 $z$ 就行了。

在处理完 $m$ 个操作之后，我们从下到上合并，按刚刚那个合并思路来写就行了。

:::info[code]
```cpp line-numbers
#include <bits/stdc++.h>
using namespace std;
constexpr int N = 1e5+1,M = 1e5;
int n,m,ans[N];
namespace Graph{
    int cnt = 0,head[N],nxt[M<<1],to[M<<1];
    inline void connect_head(const int &u,const int &v){
        nxt[++cnt] = head[u];
        head[u] = cnt;
        to[cnt] = v;
    }
}using namespace Graph;
namespace LCA{
    int d[N],fa[N],siz[N],son[N],top[N];
    void dfs1(const int &u,const int &f){
        d[u] = d[f]+1;
        fa[u] = f;
        siz[u] = 1;
        int maxn = 0;
        for(int i = head[u];i;i = nxt[i]){
            int v = to[i];
            if(v!=f){
                dfs1(v,u);
                siz[u]+=siz[v];
                if(siz[v]>maxn){
                    maxn = siz[v];
                    son[u] = v;
                }
            }
        }
    }
    void dfs2(const int &u,const int &f){
        top[u] = f;
        if(!son[u]){
            return;
        }
        dfs2(son[u],f);
        for(int i = head[u];i;i = nxt[i]){
            int v = to[i];
            if(v!=fa[u]&&v!=son[u]){
                dfs2(v,v);
            }
        }
    }
    inline int lca(int u,int v){
        while(top[u]!=top[v]){
            if(d[top[u]]<d[top[v]]){
                swap(u,v);
            }
            u = fa[top[u]];
        }
        if(d[u]>d[v]){
            swap(u,v);
        }
        return u;
    }
}using namespace LCA;
namespace Persistent_SegmentTree{
    int tot = 0,rt[N],ls[N<<6],rs[N<<6],sum[N<<6],res[N<<6];
    inline void pushup(const int &u){
        if(sum[ls[u]]<sum[rs[u]]){
            res[u] = res[rs[u]];
            sum[u] = sum[rs[u]];
        }else{
            res[u] = res[ls[u]];
            sum[u] = sum[ls[u]];
        }
    }
    int update(const int &l,const int &r,int root,const int &pos,const int &val){
        if(!root){
            root = ++tot;
        }
        if(l == r){
            res[root] = pos;
            sum[root]+=val;
            return root;
        }
        int mid = (l+r)>>1;
        if(pos<=mid){
            ls[root] = update(l,mid,ls[root],pos,val);
        }else{
            rs[root] = update(mid+1,r,rs[root],pos,val);
        }
        pushup(root);
        return root;
    }
    int merge(const int &u,const int &v,const int &l,const int &r){
        if(!u){
            return v;
        }
        if(!v){
            return u;
        }
        if(l == r){
            sum[u]+=sum[v];
            return u;
        }
        int mid = (l+r)>>1;
        ls[u] = merge(ls[u],ls[v],l,mid);
        rs[u] = merge(rs[u],rs[v],mid+1,r);
        pushup(u);
        return u;
    }
}using namespace Persistent_SegmentTree;
void calc(const int &u){
    for(int i = head[u];i;i = nxt[i]){
        int v = to[i];
        if(v!=fa[u]){
            calc(v);
            rt[u] = merge(rt[u],rt[v],1,N-1);
        }
    }
    ans[u] = res[rt[u]];
    if(sum[rt[u]] == 0){
        ans[u] = 0;
    }
}
int main() {
    ios::sync_with_stdio(false);
    cin.tie(0),cout.tie(0);
    cin >> n >> m;
    for(int i = 1;i<n;++i){
        int u,v;
        cin >> u >> v;
        connect_head(u,v);
        connect_head(v,u);
    }
    dfs1(1,0);
    dfs2(1,1);
    for(int i = 1;i<=m;++i){
        int x,y,z;
        cin >> x >> y >> z;
        int l = lca(x,y);
        rt[x] = update(1,N-1,rt[x],z,1);
        rt[y] = update(1,N-1,rt[y],z,1);
        rt[l] = update(1,N-1,rt[l],z,-1);
        rt[fa[l]] = update(1,N-1,rt[fa[l]],z,-1);
    }
    calc(1);
    for(int i = 1;i<=n;++i){
        cout << ans[i] << '\n';
    }
    return 0;
}
```
:::
