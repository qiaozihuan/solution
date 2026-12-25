## 说在前面

~~关于我排序错误发明三指针没有想到正解并调了一天这件事。~~

结果发现题解区还真有个老六和我一样写的三指针？

注意，本题解不是三指针。

前置芝士：点分治，树状数组。

## 题目分析

如果你还不知道点分治是什么的，可以看[这篇学习笔记](https://www.luogu.com.cn/article/cc20ekly)，这里不再赘述。

那么回归本题目，如果我们使用二叉合并法，并不是很好解决，因为我们没有定序，这样查询是二维的。

注意到答案的形式是类似于很多个东西加起来的，那么我们可以考虑容斥，先计算出该子树内所有路径的贡献总和，再减去在同一子树内的贡献总和，因为我们要求的是跨过当前分治中心的路径。不理解的可以先做[这道题](https://www.luogu.com.cn/problem/P4178)。

那么我们考虑一下，怎么算路径。我们先把所有的从根出发的链拿出来，然后，我们按照链上最大值从小到大排序，这样对于一条链 $i$，它前面的所有的链和它拼在一起的最大值还是 $i$ 上的最大值。

接下来解决路径长度的限制。我们考虑维护一个树状数组，统计每个长度的链的数量，这样对于一条长度为 $p$ 的链，那么我们只需要查询 $[L - p, R - p]$ 这个长度区间里的链的数量即可。然后乘上当前链上的最大值。

值得注意的是，答案最后应当乘 $2$，因为 $(u, v)$ 和 $(v, u)$ 不算同一条路径。

## 完整代码

:::success[AC 代码]
代码后面的注释充分展示了作者~~一波三折的心理路程~~。
```cpp
#include <bits/stdc++.h>

#define int long long
#define PII pair<int, int> 

using namespace std;

namespace zcq_qwq {
    const int N = 1e5 + 5, inf = 0x3f3f3f3f3f3f3f3f;

    int sz[N], mx[N], tmp[N], d[N], dep[N];

    int tree[N];

    bool vis[N];

    int n, l, r, root, tot, ans, lim;

    vector<PII> G[N];

    int lowbit(int x) {
        return x & -x;
    }

    void add(int x, int y) {
    	x++;
        for (int i = x; i <= n + 1; i += lowbit(i)) {
            tree[i] += y;
        }
    }

    int ask(int x) {
        if (x < 0) return 0;
    	x++;
        int ans = 0;
        for (int i = x; i > 0; i -= lowbit(i)) {
            ans += tree[i];
        }
        return ans;
    }

    void dfs(int u, int fa, int siz) {
        sz[u] = 1;
        mx[u] = 0;
        for (auto [i, j] : G[u]) {
            if (i == fa || vis[i]) continue;
            dfs(i, u, siz);
            sz[u] += sz[i];
            mx[u] = max(mx[u], sz[i]);
        }
        mx[u] = max(mx[u], siz - sz[u]);
        if (mx[u] < mx[root]) {
            root = u;
        }
    }

    void dfs_dist(int u, int fa) {
        if (dep[u] <= r) tmp[++tot] = u;
        for (auto [i, j] : G[u]) {
            if (i == fa || vis[i]) continue;
            dep[i] = dep[u] + 1;
            d[i] = max(d[u], j);
            dfs_dist(i, u);
        }
    }

    int solve(int u, int fa, int v) {
        d[u] = v;
        dep[u] = (v != 0);
        // 这两行是非常有用的，因为我们在计算跨子树路径时，每个子树的根节点的 dep 和 d 不是 0，
        // 那么我们算完之后要减掉同一子树内算到的贡献的时候，dep 和 d 的初始值应当遵循在上一层计算是的值才能减去有效路径
        tot = 0;
        dfs_dist(u, fa);
        sort(tmp + 1, tmp + tot + 1, [](int x, int y) {
            return d[x] < d[y];
        });
        int res = 0;
        for (int i = 1; i <= tot; i++) {
            res += (ask(r - dep[tmp[i]]) - ask(l - dep[tmp[i]] - 1)) * d[tmp[i]]; // 查询一个点的贡献
            add(dep[tmp[i]], 1);
        }
        for (int i = 1; i <= tot; i++) {
            add(dep[tmp[i]], -1);
        }
        return res;
    }

    void T_dfs(int u, int fa) {
        vis[u] = true;
        ans += solve(u, fa, 0);
        for (auto [i, j] : G[u]) {
            if (i == fa || vis[i]) continue;
            root = 0;
            ans -= solve(i, u, j); // 减去同一子树内的贡献
            dfs(i, u, sz[i]);
            T_dfs(root, u);
        }
    }

    void main() {
        cin >> n >> l >> r;
        for (int i = 1; i < n; i++) {
            int u, v, w;
            cin >> u >> v >> w;
            G[u].push_back({v, w});
            G[v].push_back({u, w});
            lim = max(lim, w); 
        }
        mx[root] = inf;
        dfs(1, 0, n);
        T_dfs(root, 0);
        cout << ans * 2 << endl;
    }
}

signed main() {
    zcq_qwq::main();
    return 0;
}

/*
这不是很水吗，拿一个树状数组随便搞一搞就过了
欸不对这个东西是两维的
？
怎么变成 beats 了
哦不是
那就是主席树？？？
也不对吧
每一个点开一次，那就是 n log ^ 2 n 的
就是说我们查询的时候分开查询。
但是好像就是主席树
但是没有办法维护了
考虑容斥^_^
欸有一个神秘的事情，就是我们现在会把某几条链拿出来
然后参考容斥。
先按照 len 排序
然后跑一个三指针。
每次我们做一个什么事呢，我们用其余两根指针卡出来一个固定的范围，然后这个范围内均可
由于该范围是逐渐缩小的，所以我们相当于对于一个树状数组不停地删点，因为这个东西仅仅之和值域有关。
然后就没有然后了
md 怎么调不出来了
woc 为啥不能按 d 排序呢
*/
```
:::

## 说在后面

若代码、思路讲解有误，欢迎提出！
