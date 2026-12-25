**注：本篇题解应该理论可以卡到 $O(n^2)$**。但是[实际跑得最大点稳定在 2.6s 附近，还能跑进 2.5s](https://www.luogu.com.cn/record/254628274)。拿下目前最优解。

[赛时](https://www.luogu.com.cn/article/7bt9vrsc)搞笑做法。

询问按 $r$ 离线做扫描线，做重链剖分求出 dfs 序。

考虑刻画 LCA 能否等于 $x$：$x$ 是 $u$ 的祖先，且 $a_l\sim a_r$ 里存在一个在 $x$ 子树里且不在 $x$ 的 $u$ 方向子树里的结点。 

考虑 $u$ 的某个祖先结点 $x$。

- $u$ 方向子树是 $x$ 的轻子树，那么 $x$ 肯定是重链的链尾，这样的 $x$ 只有 $O(\log n)$ 个。设 $x$ 在 $u$ 方向的儿子是 $w$，那么相当于问 $subtree(x)-subtree(w)$ 里有没有点出现时间 $\ge l$，对应到 dfs 序上是 $O(1)$ 个区间，开个线段树维护每个区间里最大出现时间即可。

- 是重子树。此时相当于问 "轻子树里有没有出现时间 $\ge l$ 的点"，也开个线段树对每个结点维护轻子树的最大出现时间。
  
  但是问题在于这样询问的次数是 $O(n)$ 级别的，这些询问形如 $O(\log n)$ 条重链上的区间，所以实际上是 $O(\log n)$ 次 "找到区间 $v\ge l$ 的数，拿它们的 $id$ 更新答案"，这样就可以写成一个线段树上搜索的形式。
  
  我们充分发扬人类智慧，对每个结点额外维护区间 $id$ 最大值、区间 $v$ 最小值。剪枝一下把搜索的递归终止条件变成搜到叶子或者 $id_{\max}\le ans$ 或者 $v_{\min}\ge l$ 就直接过了。

```
#include <bits/stdc++.h>

using namespace std;

inline int read() {
    int x = 0, f = 1; char ch = getchar_unlocked();
    while (ch < '0' || ch > '9') { if (ch == '-') f = -1; ch = getchar_unlocked(); }
    while (ch >= '0' && ch <= '9') { x = x * 10 + ch - '0'; ch = getchar_unlocked(); }
    return x * f;
}

const int N = 500005;

vector<int> e[N];
int fa[N], dep[N], sz[N], son[N];
int top[N], dfn[N], rnk[N], end_dfn[N], tot_dfn;

int n, m, q;
int a[N];

struct Query {
    int l, u, id;
};
vector<Query> qs[N];
int ans[N];

void dfs1(int x, int pr) {
    fa[x] = pr;
    dep[x] = dep[pr] + 1;
    sz[x] = 1;
    son[x] = 0;
    for (int v : e[x]) {
        if (v == pr) 
			continue;
        dfs1(v, x);
        sz[x] += sz[v];
        if (sz[v] > sz[son[x]])
            son[x] = v;
    }
}

void dfs2(int x, int t) {
    top[x] = t;
    dfn[x] = ++tot_dfn;
    rnk[tot_dfn] = x;
    if (son[x])
        dfs2(son[x], t);
    for (int v : e[x]) {
        if (v != fa[x] && v != son[x])
            dfs2(v, v);
    }
    end_dfn[x] = tot_dfn;
}

int treeA[N * 4];

void updateA(int x, int l, int r, int pos, int val) {
    if (l == r) {
        treeA[x] = val;
        return;
    }
    int mid = (l + r) >> 1;
    if (pos <= mid)
        updateA(x << 1, l, mid, pos, val);
    else
        updateA(x << 1 | 1, mid + 1, r, pos, val);
    treeA[x] = max(treeA[x << 1], treeA[x << 1 | 1]);
}

int queryA(int x, int l, int r, int L, int R) {
    if (L > R) return 0;
    if (L <= l && r <= R)
        return treeA[x];
    int mid = (l + r) >> 1;
    int res = 0;
    if (L <= mid)
        res = max(res, queryA(x << 1, l, mid, L, R));
    if (R > mid)
        res = max(res, queryA(x << 1 | 1, mid + 1, r, L, R));
    return res;
}

// 在重链区间内，查找 LightMaxTime >= l 的节点中，编号最大的那个
struct NodeB {
    int mnt; // 区间内最小
    int mxt; // 区间内最大
    int max_id;  // 区间内最大的节点编号
} treeB[N * 4];

void buildB(int x, int l, int r) {
    treeB[x].mnt = 0;
    treeB[x].mxt = 0;
    if (l == r) {
        treeB[x].max_id = rnk[l];
        return;
    }
    int mid = (l + r) >> 1;
    buildB(x << 1, l, mid);
    buildB(x << 1 | 1, mid + 1, r);
    treeB[x].max_id = max(treeB[x << 1].max_id, treeB[x << 1 | 1].max_id);
}

void updateB(int x, int l, int r, int pos, int val) {
    if (l == r) {
        treeB[x].mnt = val;
        treeB[x].mxt = val;
        return;
    }
    int mid = (l + r) >> 1;
    if (pos <= mid)
        updateB(x << 1, l, mid, pos, val);
    else
        updateB(x << 1 | 1, mid + 1, r, pos, val);

    treeB[x].mnt = min(treeB[x << 1].mnt, treeB[x << 1 | 1].mnt);
    treeB[x].mxt = max(treeB[x << 1].mxt, treeB[x << 1 | 1].mxt);
}

void queryB(int x, int l, int r, int L, int R, int lim, int &now) {
    if (L > R) return;
    if (treeB[x].max_id <= now) return;
    if (treeB[x].mxt < lim) return;

    if (L <= l && r <= R && treeB[x].mnt >= lim) {
        now = max(now, treeB[x].max_id);
        return;
    }

    if (l == r) {
        if (treeB[x].mxt >= lim)
            now = max(now, treeB[x].max_id);
        return;
    }

    int mid = (l + r) >> 1;
    if (L <= mid)
        queryB(x << 1, l, mid, L, R, lim, now);
    if (R > mid)
        queryB(x << 1 | 1, mid + 1, r, L, R, lim, now);
}

int main() {
    n = read(); m = read(); q = read();

    for (int i = 1; i < n; i++) {
        int u = read(), v = read();
        e[u].push_back(v);
        e[v].push_back(u);
    }

    for (int i = 1; i <= m; i++)
        a[i] = read();

    for (int i = 1; i <= q; i++) {
        int l = read(), r = read(), u = read();
        qs[r].push_back({l, u, i});
    }

    dfs1(1, 0);
    dfs2(1, 1);

    buildB(1, 1, n);

    for (int i = 1; i <= m; i++) {
        int u = a[i];

        updateA(1, 1, n, dfn[u], i);
        updateB(1, 1, n, dfn[u], i);

        int curr = u;
        while (top[curr] != 1) {
            int chain_top = top[curr];
            int p = fa[chain_top];
            updateB(1, 1, n, dfn[p], i);
            curr = p;
        }

        for (auto &qry : qs[i]) {
            int lim = qry.l;
            int target = qry.u;
            int cur_ans = 0;

            curr = target;
            while (curr) {
                int tp = top[curr];
                if (curr != tp)
                    queryB(1, 1, n, dfn[tp], dfn[curr] - 1, lim, cur_ans);

                int p = fa[tp];
                if (p && p > cur_ans) {
                    if (queryA(1, 1, n, dfn[p], dfn[tp] - 1) >= lim ||
                        queryA(1, 1, n, dfn[tp] + sz[tp], end_dfn[p]) >= lim)
                        cur_ans = max(cur_ans, p);
                }
                curr = p;
            }

            if (target > cur_ans && queryA(1, 1, n, dfn[target], end_dfn[target]) >= lim)
                cur_ans = max(cur_ans, target);

            ans[qry.id] = cur_ans;
        }
    }

    for (int i = 1; i <= q; i++)
        printf("%d\n", ans[i]);

    return 0;
}
```
