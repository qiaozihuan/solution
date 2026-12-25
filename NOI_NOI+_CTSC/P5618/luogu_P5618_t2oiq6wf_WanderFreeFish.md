## Analysis

考虑用矩阵乘法维护转移。

从左往右扫，当前列的连通性状态只有两种：

- **状态 0**：当前列上下两个城市已经连通。
- **状态 1**：当前列上下两个城市尚未连通。

因为前面的列不会再跟新列直接连边，这两个状态就足够概括所有的历史连通信息了。

我们可以把相邻两列的转移写成一个 $2 \times 2$ 的矩阵 $T$。$T_{x, y}$ 就表示从左列状态 $x$ 转移到右列状态 $y$ 的最小花费。根据上下两条横边以及右列的竖边费用，四种状态的转移方程是非常显然的，初始的逻辑和参数推导在此不做展开，只需取选边方案的最小值即可。

## Detail

矩阵乘法是满足结合律的，所以用线段树维护就好了。线段树的第 $i$ 个叶子节点，存的就是从第 $i$ 列到第 $i+1$ 列的转移矩阵。

对于任意查询区间 $[L,R]$，我们直接在线段树上查出区间 $[L, R-1]$ 的矩阵乘积，记为 $P$。
此时只需要处理起点的边界：如果第 $L$ 列自己连了竖边，初始代价是 $ver_L$（对应状态 0）；如果不连竖边，初始代价是 $0$（对应状态 1）。因为到最后必须要形成一个整体连通块（处于状态 0），所以最终答案：
$$
ans = \min(ver_L + P_{0,0}, P_{1,0})
$$

修改操作同样简单。无论是改横边还是竖边，在线段树上都只会影响到至多一个叶子节点的转移矩阵，直接做单点修改即可（竖边的费用单独开个数组维护）。

:::::info[Code]

```cpp
#include <iostream>
#include <algorithm>

constexpr int MAXN = 6e4 + 10;
constexpr int INF = 0x3f3f3f3f;

struct Matrix {
    int mat[2][2];
    Matrix(bool idt = 0) { for (int i = 0; i < 2; i++) for (int j = 0; j < 2; j++) mat[i][j] = (idt && i == j) ? 0 : INF; }
    int* operator[] (const int& idx) { return mat[idx]; }
    const int* operator[] (const int& idx) const { return mat[idx]; }
    
    friend Matrix operator*(const Matrix& l, const Matrix& r) {
        Matrix res;
        for (int i = 0; i < 2; i++) {
            for (int j = 0; j < 2; j++)
                for (int k = 0; k < 2; k++)
                    res[i][j] = std::min(res[i][j], l[i][k] + r[k][j]);
        }
        return res;
    }
};

#define mid ((l + r) >> 1)
#define ls (root << 1)
#define rs (root << 1 | 1)
#define lson ls, l, mid
#define rson rs, mid + 1, r

struct SegmentTree {
    int n;
    Matrix tr[MAXN << 2];

    SegmentTree(int siz, int* top, int* bot, int* ver) : n(siz) { build(1, 1, n, top, bot, ver); }

    inline void push_up(int root) { tr[root] = tr[ls] * tr[rs]; }

    inline Matrix make(int top, int bot, int ver) {
        Matrix res;
        res[0][0] = std::min({top + bot, top + ver, bot + ver});
        res[0][1] = std::min({top, bot});
        res[1][0] = top + bot + ver;
        res[1][1] = top + bot;
        return res;
    }

    void build(int root, int l, int r, int* top, int* bot, int* ver) {
        if (l == r) {
            tr[root] = make(top[l], bot[l], ver[l + 1]);
            return;
        }
        build(lson, top, bot, ver);
        build(rson, top, bot, ver);
        push_up(root);
    }

    void update(int root, int l, int r, int idx, const Matrix& val) {
        if (l == r) {
            tr[root] = val;
            return;
        }
        if (idx <= mid) update(lson, idx, val);
        else update(rson, idx, val);
        push_up(root);
    }

    Matrix query(int root, int l, int r, int ql, int qr) {
        if (ql <= l && r <= qr) return tr[root];
        if (qr <= mid) return query(lson, ql, qr);
        else if (ql > mid) return query(rson, ql, qr);
        else return query(lson, ql, qr) * query(rson, ql, qr);
    }

    inline void update(int idx, int top, int bot, int ver) { update(1, 1, n, idx, make(top, bot, ver)); }
    inline Matrix query(int l, int r) { return l > r ? Matrix(1) : query(1, 1, n, l, r); }
};

int top[MAXN], bot[MAXN], ver[MAXN];

int main() {
    std::ios::sync_with_stdio(false);
    std::cin.tie(nullptr);

    int n, m;
    std::cin >> n >> m;

    for (int i = 1; i < n; i++) { std::cin >> top[i]; }
    for (int i = 1; i < n; i++) { std::cin >> bot[i]; }
    for (int i = 1; i <= n; i++) { std::cin >> ver[i]; }

    SegmentTree sgt(n - 1, top, bot, ver);

    while (m--) {
        char opt; std::cin >> opt;
        if (opt == 'C') {
            int x0, y0, x1, y1, w;
            std::cin >> x0 >> y0 >> x1 >> y1 >> w;
            if (y0 == y1) {
                ver[y0] = w;
                if (y0 >= 2) sgt.update(y0 - 1, top[y0 - 1], bot[y0 - 1], ver[y0]);
            }
            else {
                int pos = std::min(y0, y1);
                if (x0 == 1) top[pos] = w;
                else bot[pos] = w;
                sgt.update(pos, top[pos], bot[pos], ver[pos + 1]);
            }
        } else {
            int l, r; std::cin >> l >> r;
            if (l == r) {
                std::cout << ver[l] << '\n';
                continue;
            }

            Matrix res = sgt.query(l, r - 1);
            int ans = std::min(ver[l] + res[0][0], res[1][0]);
            std::cout << ans << '\n';
        }
    }

    return 0;
}
```

:::::
