首先，我们可以对询问离线将整棵树的结构建好。在顺序遍历询问来修改和询问。

题目希望求得不同色两个点之间距离的最大值。这相当于给定每个颜色的点集，希望在两个不同的点集里选择一个点，使得它们的距离最大。

首先考虑树的直径的基础结论，有一颗树 $T$，它的点集为 $V$。

> 若 $S_{1},S_{2} \in V$，$S_{1}$ 的一个直径为 $(u_1,v_1)$，$S_{2}$ 的一个直径为 $(u_2,v_2)$。则 $S_{1} \cup S_{2}$ 的直径为 $u_3,v_3 \in \{u_{1},v_{1},u_{2},v_{2}\}$。
>
> 证明：若 $x,y \in S_{1}$，则它们的距离一定不会大于 $u_{1},v_{1}$ 的距离。对于 $S_2$，也是同理。现在考虑 $x \in S_{1},y\in S_{2}$。考虑反证调整法，若 $x \in S_{1},y \in S_{2},x \ne u_{1},v_{1}$。则 $z$ 一定可以通过向 $u_1$ 或者 $v_1$ 移动来使得与 $y$ 的距离增大。因为 $x$ 要么是直径上的点，要么是延申的枝条上的点。

通过这个结论，我们可以 $O(1)$ 的合并两个点集的直径。常数为 ${4\choose 2}=6$。

具体的，我们可以使用动态开点线段树以每个颜色为根来维护单个颜色的直径。

现在考虑异色，考虑合并两个颜色，对于单个颜色，不会对异色产生贡献，考虑左边集合选一个点，右边集合选一个点，距离的最大值。由于左边点和右边点颜色一定不同，通过上述证明，我们知道左边点一定在 $\{ul,vl\}$ 这个点集里面取，右边点一定在 $\{ur,vr\}$ 这个点集里面取。暴力合并即可。

现在考虑完成了两个单色之间的合并，为了更高效，我们希望能够采用分治结构，这需要不重的区间合并。

考虑 $[l,mid],[mid+1,r]$ 的颜色合并，设不同色距离最大的两个点为 $u,v$，点 $i$ 的颜色为 $c_i$，若 $c_u,c_v \in [l,mid]$，则我们可以使用左边区间的答案信息。对于 $c_u,c_v \in [mid+1,r]$ 也是同理。现在考虑颜色跨区间的两个点，它们的颜色一定不一样，针对这个问题，我们在合并两个单色中已经有了办法，可以维护左/右边所有颜色的点构成的集合的直径（不在乎颜色是否相同），暴力合并。这需要我们知道左右边的直径，在颜色区间长度为 $1$ 的问题中，这个信息由前文所述的动态开点线段树维护相同颜色直径给出。对于以后的节点可以继续利用结论来合并两个点集的直径。

因此，我们维护一颗线段树，线段树里面维护以下信息：

+ 当前颜色区间的所有点点集的直径。

+ 当前颜色区间点的答案。

最终也就是说，我们要动态开点线段树来维护单个颜色的直径，然后通过得到的单个颜色的信息，放到一颗维护多个颜色的线段树的叶子上，再进行合并。最终多个颜色的线段树的根就存储了答案。这可能类似在每个叶子节点维护了一颗动态开点线段树。但是不是树套树。

我们**必须**使用 $O(1)$ 获得两个点距离的算法，DFN 求 LCA 可以做到这一点。

时间复杂度：$O(Q \log Q)$。

注意多测清空以及最多有 $q+1$ 个点。写代码的时候可以适当添加注释和空行来让代码更清晰。

```cpp
// 朝武芳乃天下第一Ciallo～(∠・ω< )⌒☆

#include <bits/stdc++.h>
#define int long long
#define upp(a, x, y) for (int a = x; a <= y; a++)
#define dww(a, x, y) for (int a = x; a >= y; a--)
#define pb push_back
#define endl '\n'
#define x first
#define y second
#define PII pair<int, int>
using namespace std;
const int N = 5e5 + 10;

/*
     1. spare table with dfn for distance
     2. segmentree for single color (u,v)
     3. segmentree for multiple colors (u,v) and different color maxn
*/

vector<PII> e[N];
int qo[N], qx[N], qy[N], qz[N], co[N];
int dep[N], disdep[N], q, n, top;
int minn[21][N], dfn[N];

void dfs(int u, int fa) {
    minn[0][++top] = fa;
    dfn[u] = top;
    for (auto [j, w] : e[u]) {
        if (j == fa) continue;
        disdep[j] = disdep[u] + w;
        dep[j] = dep[u] + 1;
        dfs(j, u);
    }
}
void init() {
    upp(i, 1, 20) {
        upp(j, 1, n - (1 << i) + 1) {
            minn[i][j] =
                (dep[minn[i - 1][j]] < dep[minn[i - 1][j + (1 << i - 1)]]
                     ? minn[i - 1][j]
                     : minn[i - 1][j + (1 << i - 1)]);
        }
    }
}
int lca(int l, int r) {
    if (l == r) return l;
    l = dfn[l], r = dfn[r];
    if (l > r) swap(l, r);
    l++;
    int len = __lg(r - l + 1);

    return (dep[minn[len][l]] < dep[minn[len][r - (1 << len) + 1]]
                ? minn[len][l]
                : minn[len][r - (1 << len) + 1]);
}
int dist(int l, int r) {
    if (l <= 0 || r <= 0) return -2;
    return disdep[l] + disdep[r] - disdep[lca(l, r)] * 2;
}
// spare table with dfn for distance

int rt[N];

struct node1 {
    int u, v, ls, rs;
#define u(x) tr[x].u
#define v(x) tr[x].v
#define ls(x) tr[x].ls
#define rs(x) tr[x].rs
} tr[N * 21];
int idx;
int tmp[4];
void _pu(int x) {
    tmp[0] = u(ls(x)), tmp[1] = v(ls(x)), tmp[2] = u(rs(x)), tmp[3] = v(rs(x));
    u(x) = v(x) = 0;
    int maxn = -1;
    upp(i, 0, 3) {
        upp(j, i + 1, 3) {
            if (dist(tmp[i], tmp[j]) > maxn) {
                maxn = dist(tmp[i], tmp[j]);
                u(x) = tmp[i], v(x) = tmp[j];
            }
        }
    }
}
void _change(int &x, int p, int op, int l = 1, int r = n) {
    if (!x) {
        x = ++idx;
        u(x) = v(x) = ls(x) = rs(x) = 0;
    }
    if (l == r) {
        if (op == 1)
            u(x) = p, v(x) = p;
        else
            u(x) = 0, v(x) = 0;
        return;
    }
    int mid = l + r >> 1;
    if (p <= mid)
        _change(ls(x), p, op, l, mid);
    else
        _change(rs(x), p, op, mid + 1, r);
    _pu(x);
}

struct node2 {
    int u1, v1, maxn;
#define u1(x) tr1[x].u1
#define v1(x) tr1[x].v1
#define maxn(x) tr1[x].maxn
} tr1[N * 4];
void pu(int x) {
    tmp[0] = u1(x * 2), tmp[1] = v1(x * 2), tmp[2] = u1(x * 2 + 1),
    tmp[3] = v1(x * 2 + 1);
    u1(x) = v1(x) = 0;
    maxn(x) = max(maxn(x * 2), maxn(x * 2 + 1));
    int maxn = -1;
    upp(i, 0, 3) {
        upp(j, i + 1, 3) {
            if (dist(tmp[i], tmp[j]) > maxn) {
                maxn = dist(tmp[i], tmp[j]);
                u1(x) = tmp[i], v1(x) = tmp[j];
            }

            if (co[tmp[i]] != co[tmp[j]])
                maxn(x) = max(maxn(x), dist(tmp[i], tmp[j]));
        }
    }
}
void build(int x = 1, int l = 1, int r = q) {
    if (l == r) {
        u1(x) = v1(x) = maxn(x) = 0;
        return;
    }
    int mid = l + r >> 1;
    build(x * 2, l, mid), build(x * 2 + 1, mid + 1, r);
    pu(x);
}
void change(int p, int u, int v, int x = 1, int l = 1, int r = q) {
    if (l == r) {
        u1(x) = u, v1(x) = v;
        maxn(x) = 0;
        return;
    }
    int mid = l + r >> 1;
    if (p <= mid)
        change(p, u, v, x * 2, l, mid);
    else
        change(p, u, v, x * 2 + 1, mid + 1, r);
    pu(x);
}

void solve() {
    cin >> q >> co[1];
    upp(i, 1, q + 1) rt[i] = 0, e[i].clear();
    top = idx = 0;
    n = 1;
    upp(i, 1, q) {
        cin >> qo[i];
        if (qo[i] == 0) {
            cin >> qx[i] >> qy[i] >> qz[i];
            n++;
            e[qx[i]].pb({n, qz[i]});
            e[n].pb({qx[i], qz[i]});
        } else
            cin >> qx[i] >> qy[i];
    }
    dfs(1, -1);
    init();
    build();
    _change(rt[co[1]], 1, 1);
    change(co[1], u(rt[co[1]]), v(rt[co[1]]));
    int m = 1;

    upp(i, 1, q) {
        if (qo[i] == 0) {
            ++m;
            co[m] = qy[i];
            _change(rt[co[m]], m, 1);
            change(co[m], u(rt[co[m]]), v(rt[co[m]]));
        } else {
            _change(rt[co[qx[i]]], qx[i], 0);
            change(co[qx[i]], u(rt[co[qx[i]]]), v(rt[co[qx[i]]]));
            co[qx[i]] = qy[i];
            _change(rt[co[qx[i]]], qx[i], 1);
            change(co[qx[i]], u(rt[co[qx[i]]]), v(rt[co[qx[i]]]));
        }
        cout << tr1[1].maxn << endl;
    }
}
signed main() {
    ios::sync_with_stdio(0);
    cin.tie(0), cout.tie(0);
    int tt;
    cin >> tt;
    while (tt--) solve();
    return 0;
}
```
