我们从来没见过要求子序列出现两次以上的问题，但是我们见过计算子序列数量的问题，于是我们考虑将原问题转化为子序列数量减去仅出现一次的子序列数量。

---

首先考虑如何计算子序列数量。设 $f_{i, j}$ 表示考虑 $[1, i]$ 前缀，最后一位字符为 $j$ 的子序列数量。转移时考虑是否有 $s_i = j$。如果 $s_i = j$，我们强制在 $f_{i - 1}$ 的每个子序列末尾加上一个 $j$，再加上仅有 $j$ 的子序列，就有 $f_{i, j} = \sum_{k} f_{i - 1, k} + 1$。如果 $s_i \neq j$，那么 $i$ 对 $f_{\cdot, j}$ 没有影响，即 $f_{i, j} = f_{i - 1, j}$。

我们发现这转移可以用 $(|\Sigma| + 1)^2$ 的矩阵刻画，具体地，如果我们希望从 $f_{i - 1}$ 转移到 $f_{i}$，我们就有
$$
\begin{bmatrix}
f_{i - 1, 0} & f_{i - 1, 1} &  \ldots & f_{i - 1, 5} & 1
\end{bmatrix}
\times r = 
\begin{bmatrix}
f_{i, 0} & f_{i, 1} &  \ldots & f_{i, 5} & 1
\end{bmatrix}
$$
不难发现 $r_{x, y} = [x = y \vee y = s_i]$ 满足转移条件。

问题中有修改，于是使用线段树维护区间中矩阵的积，使用
$$
\begin{bmatrix}
0 & 0 &  \ldots & 0 & 1
\end{bmatrix}
$$
乘上根节点矩阵即可。

---

我们注意到一个关键事实：长为 $m$ 的 $t$ 在 $s$ 中仅出现一次，当且仅当对于任何的 $i \in [1, m)$，$s$ 中的 $t_i$ 与 $t_{i + 1}$ 之间没有 $t_i$ 和 $t_{i + 1}$。特别地，$s$ 中 $t_1$ 前没有 $t_1$，$s$ 中 $t_m$ 后没有 $t_m$。

如何统计答案？DP 转移非常复杂，肯定不能用矩阵维护。我们考虑到上文有一棵线段树，并且我们常用线段树维护信息合并统计答案，这启示我们对每一个节点设 $g(x, y)$ 表示在该节点的区间中，以 $x$ 开头，以 $y$ 结尾的仅出现一次的子序列数量。

合并时首先考虑直接继承儿子。对于 $(x, y)$，如果右子树中没有 $y$，那么就有 $g(x, y) \gets g_l(x, y)$，另一侧是类似的。如果左子树有 $g_l(x, a)$，右子树有 $g_r(b, y)$，而且在左子树的 $a$ 和右子树的 $b$ 中间没有 $a$ 和 $b$，那么就有 $g_l(x, a)g_r(b, y)$ 的贡献。设 $p(x)$ 为首个 $x$ 前的字符集合，$s(x)$ 为最后一个 $x$ 后的字符集合，那么该条件即为 $[a, b \notin s_l(a) \cup p_r(b)]$，即
$$
g(x, y) \gets \sum_{a, b} g_l(x, a) \times [a, b \notin s_l(a) \cup p_r(b)] \times g_r(b, y)
$$
暴力枚举这四个变元即可做到单次合并 $\mathcal{O}(|\Sigma|^4)$，总时间复杂度 $\mathcal{O}(q\log n|\Sigma|^4) \approx 10^9$，在 15s 下可能能过。

我们注意到和式中三个项的变元分别为 $\{x, a\}, \{a, b\}, \{b, y\}$，这种形式与矩阵乘法极其类似。于是我们设 $a_{i, j} = g_l(i, j), b_{i, j} = [i, j \notin s_l(i) \cup p_r(j)], c_{i, j} = g_r(i, j)$，就有 $g(x, y) = (abc)_{x, y}$。于是复杂度降到了矩阵乘法的 $\mathcal{O}(|\Sigma|^3)$。

综上，复杂度 $\mathcal{O}(q\log n(|\Sigma| + 1)^3) \approx 3 \times 10^8$，实际上没有一个点跑过 3s。

Code：
```cpp
#include<bits/stdc++.h>
#define mem(a, v) memset(a, v, sizeof(a))

using namespace std;

const int maxn = 5e4 + 10, mod = 998244353;

int n, q;
char s[maxn];

template<typename Tp_x, typename Tp_y>
inline int mod_add(Tp_x &x, Tp_y y){
    return x += y, x >= mod ? x -= mod : x;
}

struct Mat{
    int mat[7][7];
    Mat(){
        mem(mat, 0);
    }
    inline Mat operator * (const Mat & other) const {
        Mat res;
        for (int i = 0; i < 7; i++){
            for (int j = 0; j < 7; j++){
                for (int k = 0; k < 7; k++){
                    mod_add(res.mat[i][j], (long long)mat[i][k] * other.mat[k][j] % mod);
                }
            }
        }
        return res;
    }
};

namespace segtree{
    struct{
        int l, r, st, pre[6], suf[6];
        Mat mov, g;
    } tree[maxn << 2];
    inline void build(int index, int l, int r){
        tree[index].l = l, tree[index].r = r;
        if (l == r){
            return;
        }
        const int mid = l + r >> 1;
        build(index << 1, l, mid), build(index << 1 | 1, mid + 1, r);
    }
    inline void pushup(int index){
        tree[index].mov = tree[index << 1].mov * tree[index << 1 | 1].mov, tree[index].st = tree[index << 1].st | tree[index << 1 | 1].st;
        for (int i = 0; i < 6; i++){
            tree[index].pre[i] = tree[index << 1].st >> i & 1 ? tree[index << 1].pre[i] : tree[index << 1 | 1].pre[i] | tree[index << 1].st;
            tree[index].suf[i] = tree[index << 1 | 1].st >> i & 1 ? tree[index << 1 | 1].suf[i] : tree[index << 1].suf[i] | tree[index << 1 | 1].st;
        }
        Mat b;
        for (int i = 0; i < 6; i++){
            for (int j = 0; j < 6; j++){
                b.mat[i][j] = !((1 << i | 1 << j) & (tree[index << 1].suf[i] | tree[index << 1 | 1].pre[j]));
            }
        }
        tree[index].g = tree[index << 1].g * b * tree[index << 1 | 1].g;
        for (int i = 0; i < 6; i++){
            for (int j = 0; j < 6; j++){
                tree[index << 1 | 1].st >> j & 1 || (mod_add(tree[index].g.mat[i][j], tree[index << 1].g.mat[i][j]));
                tree[index << 1].st >> i & 1 || (mod_add(tree[index].g.mat[i][j], tree[index << 1 | 1].g.mat[i][j]));
            }
        }
    }
    inline void modify(int index, int x, int k){
        if (tree[index].l == tree[index].r){
            for (int i = 0; i < 7; i++){
                for (int j = 0; j < 7; j++){
                    tree[index].mov.mat[i][j] = i == j || j == k, tree[index].g.mat[i][j] = i == k && j == k;
                }
            }
            tree[index].st = 1 << k;
            for (int i = 0; i < 6; i++){
                tree[index].pre[i] = tree[index].suf[i] = i == k ? 0 : 63;
            }
            return;
        }
        const int mid = tree[index].l + tree[index].r >> 1;
        modify(index << 1 | (x > mid), x, k), pushup(index);
    }
    inline int query(){
        Mat f;
        int res = 0;
        f.mat[0][6] = 1, f = f * tree[1].mov;
        for (int i = 0; i < 6; i++){
            mod_add(res, f.mat[0][i]);
            for (int j = 0; j < 6; j++){
                mod_add(res, mod - tree[1].g.mat[i][j]);
            }
        }
        return res;
    }
}

using namespace segtree;

int main(){
    scanf("%d %d %s", &n, &q, s + 1), build(1, 1, n);
    for (int i = 1; i <= n; i++){
        modify(1, i, s[i] - 'a');
    }
    printf("%d\n", query());
    while (q--){
        int x;
        char k;
        scanf("%d %c", &x, &k), modify(1, x, k - 'a'), printf("%d\n", query());
    }

return 0;
}
```
