为啥没有边分治的题解呀？

这道题是点分治板子题，而点分治可以做的题边分治大多都可以做。

我们先回顾一下点分治是怎么做的？

1. 找到重心。

2. 统计经过重心的合法路径数量。

3. 将树按重心分为几颗子树，递归解决子问题。

而树分治中还有一种“边分治”，它和点分治差不多：

1. 找到一条边使得两端的子树大小之差尽量小。

2. 统计经过这条边的合法路径数量。

3. 将树分为两颗子树，递归地解决子问题。

边分治的优势：

- 点分治是多颗子树合并，有时候需要用到一些 DS 来维护，复杂度可能多若干个 $\log$。而且合并的逻辑可能会很麻烦。边分治是两颗子树合并，比起点分治相对简单。

- 点分治中关于“到达”重心、“通过”重心之类的分裂讨论可能比较繁杂，但是边分治就清晰很多。

但是边分治的复杂度是假的，具体到一个菊花图上，我们发现复杂度退化成了 $O(n^2)$。所以需要把图先进行“三度化”，具体地，对于每一个儿子数量大于 $2$ 的结点，我们将它的儿子分为两个大小差最多为 $1$ 的集合中，并建立两个虚点，类似线段树一样分别连接这两个集合内的所有点，最后再和原来的结点连接。最后整棵树就变成了一颗大小不会超过 $2n$ 的二叉树，这样复杂度就不会假了，但是常数会大一些。而且设置虚点和虚边的边权有时也是比较麻烦的（比如这道题）。这就是边分治唯一美中不足的地方了。

**本题解的代码没有进行“三度化”，希望大家不要 hack 我。**

关于边分治的一些前置知识讲完了，让我们看看这道题。

递归解决子问题是简单的。我们思考怎么解决通过重边的路径个数。设重边的两个端点分别为 $u, v$，边权为 $w$。设 $V(u \rightarrow v)$ 表示 $u$ 到 $v$ 路径的点权和，$E(u \rightarrow v)$ 表示 $u$ 到 $v$ 路径的边权和。

那么先考虑路径从 $u$ 到 $v$ 的情况。设合法路径的两个端点分别为 $s,t$，$s$ 在 $u$ 的子树内，$t$ 在 $v$ 的子树内。 

那么首先就是要保证 $s\rightarrow v$ 的路上没有一次油不够的情况。如果 $s$ 在 $u$ 的子树内有一个祖先 $x$，使得 $V(x\rightarrow v)-E(x \rightarrow v)>V(s\rightarrow v)-E(s \rightarrow v)$，那么就表示有油不够的情况出现，否则表示没有。因为这样就表示存在一个 $s \rightarrow x$ 路径上的结点使得 $s$ 到那个结点的油量为负。对 $u$ 的子树搜索结束之后，我们把所有可作为起点的结点 $s$ 的 $V(s\rightarrow v)-E(s \rightarrow v)$ 放进一个集合 $A$ 中。

再考虑 $v \rightarrow t$ 的路径，因为我们不知道 $s \rightarrow v$ 的剩余油量，所以默认所有的 $t$ 都是可行的，那么显然地，$v \rightarrow t$ 最大的困难就是路径上最大的边权和减去点权和，所以我们对于所有的 $t$，把 $v\rightarrow t$ 中最大的边权和减去点权和存在 $B$ 中即可。

然后就是对于每个 $A_i$ 找到有多少个 $j$ 满足 $A_i \ge B_j$，双指针维护即可，找到后直接加入答案。

代码如下：

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
#define MAXN 100001

int n, u, v, w, minn, sum, zb, ans;
int a[MAXN], siz[MAXN];
vector<int> vec1, vec2;
bitset<MAXN> vis;

struct Edge{int id, v, w;};
vector<Edge> e[MAXN];

struct edge{int u, v, w;}edges[MAXN];

void dfs1(int x, int fa){
    siz[x] = 1;
    for (auto i: e[x]){
        int v(i.v);
        if (v != fa && !vis.test(i.id)){
            dfs1(v, x);
            siz[x] += siz[v];
            int tmp(max(siz[v], sum-siz[v]));
            if (tmp < minn){
                minn = tmp;
                zb = i.id;
            }
        }
    }
}

void dfs2(int x, int fa, int w, int d, int maxn){
    if (w-d >= maxn){
        maxn = w-d;
        vec1.push_back(maxn);
    }

    for (auto i: e[x]){
        int v(i.v);
        if (v != fa && !vis.test(i.id)) dfs2(v, x, w+a[v], d+i.w, maxn);
    }
}

void dfs3(int x, int fa, int w, int d, int maxn){
    maxn = max(maxn, d-w);
    vec2.push_back(maxn);
    for (auto i: e[x]){
        int v(i.v);
        if (v != fa && !vis.test(i.id)) dfs3(v, x, w+a[x], d+i.w, maxn);
    }
}

void calc(int u, int v, int w){
    vec1.clear();
    dfs2(u, v, a[u], w, 0);
    sort(vec1.begin(), vec1.end());
    vec2.clear();
    dfs3(v, u, 0, 0, 0);
    sort(vec2.begin(), vec2.end());

    int l(0);
    for (int i(0); i<vec1.size(); ++i){
        while (l < vec2.size() && vec2[l] <= vec1[i]) ++l;
        ans += l;
    }
}

void solve(int x, int sz){
    if (sz == 1) return;
    sum = minn = sz;
    dfs1(x, 0);
    vis.set(zb);
    int u(edges[zb].u), v(edges[zb].v);
    calc(u, v, edges[zb].w);
    calc(v, u, edges[zb].w);
    if (siz[v] < siz[u]) swap(u, v);
    solve(v, sz-siz[u]);
    solve(u, siz[u]);
}

signed main(){
    ios::sync_with_stdio(false);
    cin.tie(0);
    cout.tie(0);

    cin >> n;
    for (int i(1); i<=n; ++i) cin >> a[i];
    for (int i(1); i<n; ++i){
        cin >> u >> v >> w;
        e[u].push_back({i, v, w});
        e[v].push_back({i, u, w});
        edges[i] = {u, v, w};
    }
    solve(1, n);

    cout << ans;

    return 0;
}

```

这道题还不太能体现出边分治的优势，因此再给一道[例题](https://vjudge.net/problem/%E9%BB%91%E6%9A%97%E7%88%86%E7%82%B8-2870)。
