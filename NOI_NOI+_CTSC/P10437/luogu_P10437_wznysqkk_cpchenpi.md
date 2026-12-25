这题和 P4751 一样是树上动态 DP。先回顾一下那题的核心思想：将轻子树的转移写为矩阵（线性变换），那么一个子树的转移就可以表示为重链上所有点转移矩阵的乘积。要动态维护这个乘积，通过“全局平衡二叉树”结构即可 $O(\log n)$ 更新。那么接下来只有两个问题，把转移写成矩阵，以及修改这个转移矩阵。

### 转移矩阵

重写一下树形 DP 的式子，把和重子树无关的项都提出来，其中 $[c=c_i]$ 为点 $u$ 颜色的指示函数。

$$
\begin{aligned}
\text{cnt}_0(u) &= [c=0] + \sum_{v} \text{cnt}_0(v) \\
&= \text{cnt}_0(h_u) + [c=0] + \sum_{v \in \text{lson}(u)}\text{cnt}_0(v)
\end{aligned}
$$

$$
\begin{aligned}
\text{cnt}_{10}(u) &= \sum_{v} (\text{cnt}_{10}(v) + [c=1]* \text{cnt}_0(v)) \\ 
&= \text{cnt}_{10}(h_u) + [c=1]*\text{cnt}_0(h_u) + \sum_{v \in \text{lson}(u)} (\text{cnt}_{10}(v) + [c=1]*\text{cnt}_0(v))
\end{aligned}
$$

$$
\begin{aligned}
\text{ans}(u) &= \sum_{v} \text{ans}(v) + \sum_{v \ne w} \left(\text{cnt}_{10}(v) \text{cnt}_2 (w) + \text{cnt}_{12}(v) \text{cnt}_0 (w) + \text{cnt}_{0}(v) [c=1]\text{cnt}_2 (w) \right)\\
&= \text{ans}(h_u) + \sum_{v \in \text{lson}(u)}\text{ans}(v) + \sum_{v \in \text{lson}(u)} (\text{cnt}_{10}(h_u) \text{cnt}_2 (v) + \cdots) + \sum_{v \ne w \in \text{lson}(u)}  (\text{cnt}_{10}(v) \text{cnt}_2 (w) + \cdots)
\end{aligned}
$$

虽然式子很复杂，设状态向量为 $\begin{bmatrix}
 \text{ans} & \text{cnt}_{12} & \text{cnt}_{10} & \text{cnt}_0 & \text{cnt}_2 & 1
\end{bmatrix}$，这个转移确实是线性的（为了将转移写为更符合习惯的右乘，使用了行向量）。另外，在这个排列方式下，矩阵任意相乘一定是下三角矩阵，且对角线上全为 $1$，因此可以节省一点存储空间和计算量。

### 如何修改状态矩阵

与 P4751 相同，更新时从更新点向上循环直到根节点。如果到父亲的边是实边，无需更新状态矩阵，只要更改好父节点维护的局部乘积即可。

否则需要用该子树的状态向量去更新父亲的转移矩阵。注意，转移矩阵中的内容依赖于所有轻子树的状态向量，因此直接遍历更新会导致复杂度退化；先撤销旧的贡献，再加入新的贡献，即可在 $O(1)$ 内完成更新。

注：由于打 Latex 实在太麻烦了，我没有把转移方程、转移矩阵和修改的全部细节写出来。可以让 ChatGPT 帮你算一下，或者参考代码的细节。代码很长。

```cpp
using i64 = long long;

using T = array<array<i64, 5>, 5>;
T e() {
    // 我们省略了对角线上的 1，所以单位矩阵就是全 0 矩阵
    T res{{{0}}};
    return res;
}

T matmul(const T &a, const T &b) {
    T res = e();
    for (int i = 0; i < 6; i++) {
        for (int k = 0; k < i; k++) {
            for (int j = 0; j < k; j++) {
                // 先处理 j < k < i 的贡献
                res[i - 1][j] += a[i - 1][k] * b[k - 1][j];
            }
        }
    }
    for (int i = 0; i < 6; i++) {
        // j = k 和 k = i 之一可以成立。
        for (int j = 0; j < i; j++) {
            res[i - 1][j] += a[i - 1][j] + b[i - 1][j];
        }
    }
    return res;
}

int n;
vector<int> col;
vector<vector<int>> adj;
vector<T> hmul;

vector<int> st, ed, fa, top, dfn2id, sz, hson, chain_end;
vector<int> rcnt2, rcnt0;
vector<i64> rcnt10, rcnt12, rpans, rpans1;
int pnt = 0;

void dfs_sz(int u, int p) {
    sz[u] = 1;
    for (int v : adj[u]) {
        if (v == p) continue;
        dfs_sz(v, u);
        sz[u] += sz[v];
        if (hson[u] == -1 || sz[v] > sz[hson[u]]) hson[u] = v;
    }
}

T build_rmat(int u) {
    T rmatu = e();
    rmatu[0][0] = (col[u] == 2) + rcnt2[u];
    rmatu[1][0] = (col[u] == 0) + rcnt0[u];
    rmatu[2][0] = (col[u] == 1) * rcnt2[u] + rcnt12[u];
    rmatu[3][0] = (col[u] == 1) * rcnt0[u] + rcnt10[u];
    rmatu[4][0] = rpans[u] + (col[u] == 1) * rpans1[u] + (col[u] == 0) * rcnt12[u] +
                  (col[u] == 2) * rcnt10[u];

    rmatu[2][1] = (col[u] == 1);
    rmatu[4][1] = rcnt10[u] + (col[u] == 1) * (rcnt0[u]);
    rmatu[3][2] = (col[u] == 1);
    rmatu[4][2] = rcnt12[u] + (col[u] == 1) * (rcnt2[u]);

    rmatu[4][3] = (col[u] == 0) + rcnt0[u];
    rmatu[4][4] = (col[u] == 2) + rcnt2[u];
    return rmatu;
}

void dfs_init(int u, int p, int topu) {
    fa[u] = p;
    dfn2id[pnt] = u;
    st[u] = pnt++;
    top[u] = topu;
    if (hson[u] != -1)
        dfs_init(hson[u], u, topu); // 保证重链 start 连续
    else
        chain_end[topu] = u;
    for (int v : adj[u]) {
        if (v == p || v == hson[u]) continue;
        dfs_init(v, u, v);
        rpans[u] += hmul[v][4][0];
        // rpans 要加上多个轻子树内部的贡献
        rpans[u] += hmul[v][4][1] * rcnt2[u];  // 10 - 2
        rpans[u] += hmul[v][4][2] * rcnt0[u];  // 12 - 0
        rpans[u] += hmul[v][4][3] * rcnt12[u]; // 0 - 12
        rpans[u] += hmul[v][4][4] * rcnt10[u]; // 2 - 10
        rpans1[u] += hmul[v][4][3] * rcnt2[u]; // 0 - 1 - 2
        rpans1[u] += hmul[v][4][4] * rcnt0[u]; // 2 - 1 - 0

        rcnt0[u] += hmul[v][4][3];
        rcnt2[u] += hmul[v][4][4];
        rcnt10[u] += hmul[v][4][1];
        rcnt12[u] += hmul[v][4][2];
    }
    ed[u] = pnt;

    // 初始化该点的矩阵
    T rmat = build_rmat(u);
    // 初始化该点的重链矩阵乘积
    hmul[u] = (hson[u] == -1) ? rmat : matmul(hmul[hson[u]], rmat);
}

vector<int> ls, rs, tr_fa;
int tree_root = -1;

int dfs_build(int top, int dfn_st, int dfn_ed, int tr_fau) {
    int tot_lsz = ed[dfn2id[dfn_st]] - st[dfn2id[dfn_st]], cur_lsz = 0;
    if (dfn_ed <= st[chain_end[top]]) tot_lsz -= ed[dfn2id[dfn_ed]] - st[dfn2id[dfn_ed]];
    int root = -1;
    for (int dfi = dfn_st; dfi < dfn_ed; dfi++) {
        int u = dfn2id[dfi];
        cur_lsz += (ed[u] - st[u]);
        if (hson[u] != -1) cur_lsz -= (ed[hson[u]] - st[hson[u]]);
        if (cur_lsz * 2 > tot_lsz) {
            root = u;
            break;
        }
    }
    assert(root != -1);
    for (int v : adj[root]) {
        if (v == fa[root] || v == hson[root]) continue;
        dfs_build(v, st[v], st[chain_end[v]] + 1, root);
    }
    tr_fa[root] = tr_fau;
    // 递归构建两侧
    int mid = st[root];
    hmul[root] = build_rmat(root);
    if (dfn_st < mid) {
        rs[root] = dfs_build(top, dfn_st, mid, root);
        hmul[root] = matmul(hmul[root], hmul[rs[root]]);
    }
    if (mid + 1 < dfn_ed) {
        ls[root] = dfs_build(top, mid + 1, dfn_ed, root);
        hmul[root] = matmul(hmul[ls[root]], hmul[root]);
    }
    return root;
}

void init(int _n, vector<int> _col, vector<int> eu, vector<int> ev, int _) {
    n = _n, col = _col;
    adj.resize(n);
    for (int e = 0; e < n - 1; e++) {
        int u = eu[e], v = ev[e];
        adj[u].push_back(v);
        adj[v].push_back(u);
    }
    hmul.resize(n, e());
    sz.resize(n), hson.resize(n, -1);
    fa.resize(n), top.resize(n);
    dfs_sz(0, 0);
    st.resize(n), ed.resize(n), dfn2id.resize(n);
    chain_end.resize(n);
    rcnt2.resize(n), rcnt0.resize(n);
    rcnt10.resize(n), rcnt12.resize(n);
    rpans.resize(n), rpans1.resize(n);
    pnt = 0;
    dfs_init(0, 0, 0);
    ls.resize(n, -1), rs.resize(n, -1);
    tr_fa.resize(n, -1);
    tree_root = dfs_build(0, 0, st[chain_end[0]] + 1, -1);
}

void pushup(int x) {
    hmul[x] = build_rmat(x);
    if (ls[x] != -1) hmul[x] = matmul(hmul[ls[x]], hmul[x]);
    if (rs[x] != -1) hmul[x] = matmul(hmul[x], hmul[rs[x]]);
}

int change_cnt = 0;
void change(int x, int colx) {
    col[x] = colx;

    while (x != -1) {
        if (tr_fa[x] != -1 and top[x] != top[tr_fa[x]]) {
            // 要更新父亲的矩阵。
            int f = tr_fa[x];

            rcnt10[f] -= hmul[x][4][1];
            rcnt12[f] -= hmul[x][4][2];
            rcnt0[f] -= hmul[x][4][3];
            rcnt2[f] -= hmul[x][4][4];

            rpans[f] -= hmul[x][4][0];
            rpans[f] -= hmul[x][4][1] * rcnt2[f];  // 10 - 2
            rpans[f] -= hmul[x][4][2] * rcnt0[f];  // 12 - 0
            rpans[f] -= hmul[x][4][3] * rcnt12[f]; // 0 - 12
            rpans[f] -= hmul[x][4][4] * rcnt10[f]; // 2 - 10
            rpans1[f] -= hmul[x][4][3] * rcnt2[f]; // 0 - 1 - 2
            rpans1[f] -= hmul[x][4][4] * rcnt0[f]; // 2 - 1 - 0
            // 在 pushup 之前先撤销贡献。
            pushup(x);
            rpans[f] += hmul[x][4][0];
            rpans[f] += hmul[x][4][1] * rcnt2[f];  // 10 - 2
            rpans[f] += hmul[x][4][2] * rcnt0[f];  // 12 - 0
            rpans[f] += hmul[x][4][3] * rcnt12[f]; // 0 - 12
            rpans[f] += hmul[x][4][4] * rcnt10[f]; // 2 - 10
            rpans1[f] += hmul[x][4][3] * rcnt2[f]; // 0 - 1 - 2
            rpans1[f] += hmul[x][4][4] * rcnt0[f]; // 2 - 1 - 0

            rcnt10[f] += hmul[x][4][1];
            rcnt12[f] += hmul[x][4][2];
            rcnt0[f] += hmul[x][4][3];
            rcnt2[f] += hmul[x][4][4];
        } else {
            pushup(x);
        }
        x = tr_fa[x];
    }
}

i64 num_tours() { return hmul[tree_root][4][0]; }
```
