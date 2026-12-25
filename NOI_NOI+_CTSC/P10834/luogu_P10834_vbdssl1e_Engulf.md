注意到无论怎么合并，正方形都是中心对称、轴对称的，不妨只维护左上角的正方形区域，合并的代价 $\times 4$ 就是答案。

进而发现到中心水平或竖直距离相等的点颜色总是一样的，也就是这个样子：![](https://cdn.luogu.com.cn/upload/image_hosting/eh96kuzv.png)

可以看作是许多 L 顺时针旋转 $90$ 度的位似图形的叠加。

用一个序列 $a_i$ 表示到中心水平（或竖直）距离为 $i$ 的黑色面积，容易发现 $a_i$ 只有两种取值：
- 如果这个区域是白色，$a_i=0$
- 如果这个区域是黑色，$a_i = i^2-(i-1)^2$

现在考虑怎么维护正方形的叠加，不妨用线段树维护序列 $a$，一开始对于每个正方形 $i$，在第 $i$ 棵线段树上将区间 $[1, \dfrac{a_i}{2}]$ 异或 $1$（白置为黑），然后线段树合并，在叶子节点计算贡献，若均为黑就加上面积。

这在时间和空间上都无法承受，因为动态开点线段树做区间操作时为了下放懒标记，会不断新增节点，直接就把线段树补满为 $O(n)$ 个节点了，合并 $n$ 次复杂度 $O(n ^ 2)$。

解决方案是对于那些没有儿子的节点，直接把这个修改打到合并的对应节点上，效果是一样的。

![](https://cdn.luogu.com.cn/upload/image_hosting/7j0cjxrn.png)

如图，由于 $x$ 没有子节点，整个 $x$ 子树的操作都是一样的，与其一个一个补出一样的节点合并过去，还不如直接在 $y$ 那里打上 $x$ 的标记。

这样，最多补一层节点，时空复杂度就都是 $O(n\log n)$ 了。

```cpp
#include <bits/stdc++.h>

using namespace std;

using ll = long long;
using pii = pair<int, int>;

#ifdef ONLINE_JUDGE
#define debug(...) 0
#else
#define debug(...) fprintf(stderr, __VA_ARGS__), fflush(stderr)
#endif

const int N = 1e5 + 5, M = 5e5 + 5;

int n;

int root[2 * N];
int ls[M * 20], rs[M * 20], idx;
int rev[M * 20];
ll area[M * 20];

void pushdown(int p, int l, int r) {
    if (!rev[p]) return;

    if (!ls[p]) ls[p] = ++idx;
    if (!rs[p]) rs[p] = ++idx;

    int mid = l + r >> 1;
    rev[ls[p]] ^= 1, area[ls[p]] = 1ll * mid * mid - 1ll * (l - 1) * (l - 1) - area[ls[p]];
    rev[rs[p]] ^= 1, area[rs[p]] = 1ll * r * r - 1ll * mid * mid - area[rs[p]];

    rev[p] ^= 1;
}

void reverse(int &p, int l, int r, int L, int R) {
    if (!p) p = ++idx;
    if (L <= l && r <= R) {
        area[p] = 1ll * r * r - 1ll * (l - 1) * (l - 1) - area[p];
        rev[p] ^= 1;
        return;
    }
    pushdown(p, l, r);
    int mid = l + r >> 1;
    if (L <= mid) reverse(ls[p], l, mid, L, R);
    if (mid < R) reverse(rs[p], mid + 1, r, L, R);
    area[p] = area[ls[p]] + area[rs[p]];
}

int merge(int x, int y, int l, int r, ll &ans) {
    if (!x || !y) return x + y;
    if (l == r) {
        ans += min(area[x], area[y]);
        area[x] ^= area[y];
        return x;
    }

    if (!ls[x] && !rs[x]) {
        ans += min(area[x], area[y]);
        if (rev[x]) {
            area[y] = 1ll * r * r - 1ll * (l - 1) * (l - 1) - area[y];
            rev[y] ^= 1;
        }
        return y;
    }
    if (!ls[y] && !rs[y]) {
        ans += min(area[x], area[y]);
        if (rev[y]) {
            area[x] = 1ll * r * r - 1ll * (l - 1) * (l - 1) - area[x];
            rev[x] ^= 1;
        }
        return x;
    }

    pushdown(x, l, r), pushdown(y, l, r);
    int mid = l + r >> 1;
    ls[x] = merge(ls[x], ls[y], l, mid, ans);
    rs[x] = merge(rs[x], rs[y], mid + 1, r, ans);
    area[x] = area[ls[x]] + area[rs[x]];
    return x;
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    cin >> n;

    for (int i = 1, a; i <= n; i++) {
        cin >> a;
        reverse(root[i], 1, 5e5, 1, a / 2);
    }

    for (int i = 1; i < n; i++) {
        int x, y;
        cin >> x >> y;
        ll ans = 0;
        root[i + n] = merge(root[x], root[y], 1, 5e5, ans);
        cout << ans * 4 << "\n";
    }

    return 0;
}
```
