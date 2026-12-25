目前题解里的做法好像都是利用了 dfn 序的性质。这里提供一种树链剖分做法，其复杂度为 $O(n\log^2 n)$，但我感觉更好想。

很明显，一条边 $x \leftrightarrow fa_x$ 需要被选中，当且仅当删去这条边后，形成的两个连通块中都有异象石。

我们可以记 $cnt_x$ 表示 $x$ 的子树中有多少个异象石。那么 $x$ 的 **子树外** 的异象石个数就是 $cnt_1-cnt_x$（假设 $1$ 为根）。对于一条边 $x\leftrightarrow fa_x$，如果 $cnt_x\neq 0$ 且 $cnt_1-cnt_x\neq 0$（即 $cnt_x\neq cnt_1$），那么 $x\leftrightarrow fa_x$ 这条边需要被选中。

结点 $x$ 出现/消失异象石，相当于 $x$ 到根的路径上的所有 $cnt$ 都 $\pm 1$。

我们可以考虑树链剖分，这样我们只需要实现下面两个操作：

- 路径 $\pm 1$
- 全局查询 $cnt\neq 0$ 且 $cnt\neq cnt_1$ 的边的边权之和

第二个操作看起来不好维护。我们先正难则反，用总边权减去 $cnt=0$ 的边权再减去 $cnt=cnt_1$ 的边权。但是它看起来还是不太好做。

不过我们注意到一件事：如果一个点的 $cnt$ 等于 $0$，那么它必然是所有 $cnt$ 中最小的（不会出现 $cnt<0$ 的点）；如果一个点的 $cnt$ 等于 $cnt_1$，那么它必然是所有 $cnt$ 中最大的（不会出现 $cnt>cnt_1$ 的点）。

我们可以参考 [矩形面积并](https://www.luogu.com.cn/problem/P5490) 的做法，在线段树上维护四个信息：

1. $cnt$ 的区间最小值
2. $cnt$ 的区间最大值
3. 区间内 $cnt$ 等于最小值的边权之和
4. 区间内 $cnt$ 等于最大值的边权之和

区间修改、合并两个区间的信息是容易的。

于是我们就做完了，时间复杂度即为树链剖分的复杂度，为 $O(n \log^2 n)$。

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;
const int MAXN = 1e5 + 5;
int n,m;
int tot;
vector<pair<int,int> > G[MAXN];
int fa[MAXN],faval[MAXN],dep[MAXN],sz[MAXN],son[MAXN];
int dfn[MAXN],rdfn[MAXN],top[MAXN],dfn_cnt;

void dfs1(int x,int f){
    sz[x] = 1;
    son[x] = -1;
    int max_sz = -1;
    for (auto it : G[x]){
        int y = it.first,z = it.second;
        if (y == f)continue;
        fa[y] = x;
        faval[y] = z;
        dep[y] = dep[x] + 1;
        dfs1(y,x);
        sz[x] += sz[y];
        if (sz[y] > max_sz){
            max_sz = sz[y];
            son[x] = y;
        }
    }
}

void dfs2(int x,int tp){
    dfn[x] = ++dfn_cnt;
    rdfn[dfn[x]] = x;
    top[x] = tp;
    if (son[x] != -1)dfs2(son[x],tp);
    for (auto it : G[x]){
        int y = it.first;
        if (y == fa[x] || y == son[x])continue;
        dfs2(y,y);
    }
}

namespace SegTree{
    struct Node{
        int l,r;
        int minval;
        ll minsum;
        int maxval;
        ll maxsum;
        int lazy;
    };
    Node T[MAXN << 2];

    inline int lch(int p){return p << 1;}
    inline int rch(int p){return p << 1 | 1;}

    inline void pushup(int p){
        Node &l = T[lch(p)],&r = T[rch(p)],&nd = T[p];
        // update min
        if (l.minval == r.minval){
            nd.minval = r.minval;
            nd.minsum = l.minsum + r.minsum;
        }else if (l.minval < r.minval){
            nd.minval = l.minval;
            nd.minsum = l.minsum;
        }else{
            nd.minval = r.minval;
            nd.minsum = r.minsum;
        }
        // update max
        if (l.maxval == r.maxval){
            nd.maxval = r.maxval;
            nd.maxsum = l.maxsum + r.maxsum;
        }else if (l.maxval > r.maxval){
            nd.maxval = l.maxval;
            nd.maxsum = l.maxsum;
        }else{
            nd.maxval = r.maxval;
            nd.maxsum = r.maxsum;
        }
    }

    void build(int p,int l,int r){
        T[p].l = l,T[p].r = r;
        if (l == r){
            T[p].minval = T[p].maxval = 0;
            T[p].minsum = T[p].maxsum = faval[rdfn[r]];
            return;
        }
        int mid = (l + r) >> 1;
        build(lch(p),l,mid);
        build(rch(p),mid + 1,r);
        pushup(p);
    }

    inline void pushdown(int p){
        T[lch(p)].lazy += T[p].lazy;
        T[rch(p)].lazy += T[p].lazy;
        T[lch(p)].minval += T[p].lazy;
        T[rch(p)].minval += T[p].lazy;
        T[lch(p)].maxval += T[p].lazy;
        T[rch(p)].maxval += T[p].lazy;
        T[p].lazy = 0;
    }

    void change(int p,int l,int r,int d){
        if (l <= T[p].l && T[p].r <= r){
            T[p].minval += d;
            T[p].maxval += d;
            T[p].lazy += d;
            return;
        }
        pushdown(p);
        int mid = (T[p].l + T[p].r) >> 1;
        if (l <= mid)change(lch(p),l,r,d);
        if (r > mid)change(rch(p),l,r,d);
        pushup(p);
    }
}

inline ll getzero(){
    SegTree::Node nd = SegTree::T[1];
    // printf("getzero(): %d %lld\n",nd.minval,nd.minsum);
    if (nd.minval)return 0;
    return nd.minsum;
}

inline ll gettot(){
    SegTree::Node nd = SegTree::T[1];
    if (nd.maxval != tot)return 0;
    return nd.maxsum;
}

int main(){
    scanf("%d",&n);
    ll sum = 0;
    for (int i = 1;i < n;i ++){
        int x,y,z;
        scanf("%d%d%d",&x,&y,&z);
        G[x].push_back({y,z});
        G[y].push_back({x,z});
        sum += z;
    }
    dfs1(1,1);
    dfs2(1,1);
    SegTree::build(1,1,n);
    scanf("%d",&m);
    while (m --){
        char op[2];
        scanf("%s",op);
        if (op[0] == '+' || op[0] == '-'){
            int x;
            scanf("%d",&x);
            int c = (op[0] == '+' ? 1 : -1);
            tot += c;
            while (x){
                SegTree::change(1,dfn[top[x]],dfn[x],c);
                x = fa[top[x]];
            }
        }
        if (op[0] == '?'){
            if (!tot)printf("0\n");
            else printf("%lld\n",sum - getzero() - gettot());
        }
    }
    return 0;
}
```
