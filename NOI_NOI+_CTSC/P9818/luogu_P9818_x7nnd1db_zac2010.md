首先考虑 $l=1$ 时怎么做。一个暴力的思路是背包，复杂度 $O(tot\times v)$。
注意到 $\lfloor\frac{v}{ij}\rfloor=\lfloor\frac{\lfloor\frac{v}{i}\rfloor}{j}\rfloor$，所以实际上第二维只需要维护所有 $\lfloor\frac{v}{i}\rfloor$，其个数是 $O(\sqrt n)$ 的。

然后考虑一般情况 $l\geq 1$。这个时候直接使用猫树分治维护区间背包即可（板子是[这题](https://www.luogu.com.cn/problem/P6240)）。

::::info[本题的猫树分治中，如何实现查询]{open}
在猫树上为每个询问查询的时候，你需要合并两个背包的信息。

如果暴力合并两个背包再求最值复杂度肯定不对。
由于我们并不关心合并后背包的每个位置，而是只关心整个 DP 数组的最大值。

所以可以枚举左边的 $\lfloor\frac{v}{i}\rfloor$，这样右边就形成了一个前缀的限制。对其 $\text{DP}$ 数组做前缀最值即可。

::::warning[一个值得注意的细节]
我们上面设计状态的时候能通过 $\lfloor\frac{v}{i}\rfloor$ 和 $j$ 来判 $[ij\leq v]$，它等价于 $\lfloor\frac{\lfloor\frac{v}{i}\rfloor}{j}\rfloor\geq 1$。现在我们在合并状态时希望知道，如何**通过 $\lfloor\frac{v}{i}\rfloor$ 和 $\lfloor\frac{v}{j}\rfloor$，来判定 $[ij\leq v]$**。

容易发现一个事实，假设按照 $\lfloor\frac{v}{i}\rfloor$ 分类形成区间 $[l_1,r_1],[l_2,r_2],\dots,[l_k,r_k]$，那么 **$[l_i,r_i]$ 和 $[l_{k-i+1},r_{k-i+1}]$ 区间内的数两两互为 $x$ 和 $\lfloor\frac{x}{i}\rfloor$**。

这个事实的证明很简单：$\forall 1\leq i<j\leq \sqrt v,\lfloor\frac{v}{i}\rfloor>\lfloor\frac{v}{i}\rfloor$。换句话说，就是前 $\sqrt v$ 个 区间长度都为 $1$。

::::

总时间复杂度 $O(n\sqrt V\log n)$。

```cpp
#include <bits/stdc++.h>
#define FL(i, a, b) for (int i = (a); i <= (b); ++i)
#define FR(i, a, b) for (int i = (a); i >= (b); --i)
using namespace std;
typedef pair<int, int> P;
const int N = 1e5 + 10, M = 650;
const int Q = 2e5 + 10;
const int INF = 2e9 + 10;
int n, q, len[N], ans[Q], f[N][M];
int v, num, id[N], val[M];
P qry[Q]; vector<P> a[N];
template<typename T>
void ChkMax(T &x, T y) {
    if (y > x) x = y;
}
void Solve_DP(int l, int r) {
    int mid = (l + r) >> 1;
    auto Trans = [&](int i, int lst) {
        FL(j, 1, num) {
            f[i][j] = f[lst][j];
            for (auto [x, y]: a[i]) {
                if (val[j] >= y) {
                    ChkMax(f[i][id[val[j] / y]], f[lst][j] + x);
                }
            }
        }
    } ;
    fill(f[0], f[0] + num, -INF);
    FR(i, mid, l) {
        if (i == mid) Trans(i, 0);
        else Trans(i, i + 1);
    }
    FL(i, mid + 1, r) {
        if (i == mid + 1) Trans(i, 0);
        else Trans(i, i - 1);
    }
    FL(i, l, r) {
        FR(j, num - 1, 1) {
            ChkMax(f[i][j], f[i][j + 1]);
        }
    }
}
void Solve(int l, int r, vector<int> idQ) {
    if (l == r || idQ.empty()) {
        return;
    }
    vector<int> idL, idR, Cur;
    int mid = (l + r) >> 1;
    for (int i: idQ) {
        auto [ql, qr] = qry[i];
        if (qr < mid) {
            idL.emplace_back(i);
        } else if (mid + 1 < ql) {
            idR.emplace_back(i);
        } else {
            Cur.emplace_back(i);
        }
    }
    Solve_DP(l, r);
    for (int i: Cur) {
        auto [ql, qr] = qry[i];
        if (qr == mid) {
            ans[i] = f[ql][1];
        } else if (ql > mid) {
            ans[i] = f[qr][1];
        } else {
            FL(j, 1, num) {
                ChkMax(ans[i], f[ql][j] + f[qr][num - j + 1]);
            }
        }
    }
    Solve(l, mid, idL);
    Solve(mid + 1, r, idR);
}
int main() {
    scanf("%d %d", &n, &v);
    FR(i, v, 1) {
        if (v / i != v / (i + 1)) {
            val[++num] = v / i;
            id[v / i] = num;
        }
    }
    FL(i, 1, n) {
        scanf("%d", &len[i]);
        FL(j, 0, len[i] - 1) {
            int x, y;
            scanf("%d %d", &x, &y);
            a[i].emplace_back(x, y);
        }
    }
    vector<int> idQ;
    scanf("%d", &q);
    FL(i, 1, q) {
        auto &[l, r] = qry[i];
        scanf("%d %d", &l, &r);
        idQ.emplace_back(i);
    }
    Solve(1, n, idQ);
    FL(i, 1, q) {
        printf("%d\n", ans[i]);
    }
    return 0;
}
```
