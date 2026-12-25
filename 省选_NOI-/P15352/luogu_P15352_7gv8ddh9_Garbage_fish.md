类似题目：[P3295](https://www.luogu.com.cn/problem/P3295)。

考虑用并查集暴力做，每次操作就是将 $[l,l+\mathrm{len}]$ 和 $[r,r+\mathrm{len}]$ 一一对应合并，时间复杂度 $O(QN\alpha(N))$。

考虑 ST 表优化，合并黑色的两个区间，就相当于让红色和红色合并，蓝色和蓝色合并（注意红色和蓝色看作一个“块”）。

![](https://cdn.luogu.com.cn/upload/image_hosting/evg9lu6r.png)

具体地，ST 表的每一层维护一个并查集。如果可以离线，我们只需要在最后不断下传标记。如图，由于左侧红色 `get_father` 得到右侧红色，因此我们把紫色和紫色合并，深蓝色和深蓝色合并，不断递归。

![](https://cdn.luogu.com.cn/upload/image_hosting/ys5qd4si.png)

由于题目要求在线，每次操作都下传一次标记，时间复杂度为 $O(2^{\log N}\times Q\alpha(N))$，不可接受。

考虑并查集的性质，一个大小为 $N$ 的并查集最多有 $(N-1)$ 次合并，ST 表共有 $\log N$ 层，因此有效的合并不会超过 $N\log N$ 次。如上图，若红色和红色已经合并，那么我们直接退出不再下传，操作的时间复杂度 $O(N\log N\alpha(N))$。

询问时直接查询第 $0$ 层（最下层）的并查集，时间复杂度 $O(Q\alpha(N))$。

**AC Code：**

```cpp
#include <bits/stdc++.h>
#define IOS ios::sync_with_stdio(0), cin.tie(0), cout.tie(0)
using namespace std;
const int N = 2e5 + 10;
int n, m;
namespace UDS {
    int lg[N], f[N][18], mn[N], mx[N];
    void init() {
        for (int i = 2; i < N; i++)
            lg[i] = lg[i >> 1] + 1;
        for (int i = 0; i < N; i++) {
            for (int j = 0; j < 18; j++)
                f[i][j] = i;
            mn[i] = mx[i] = i;
        }
    }
    int gf(int x, int k) {
        return x == f[x][k] ? x : f[x][k] = gf(f[x][k], k);
    }
    void un(int x, int y, int k) {
        int fx = gf(x, k), fy = gf(y, k);
        if (fx == fy)
            return;
        f[fx][k] = fy;
        if (!k) {
            mn[fy] = min(mn[fy], mn[fx]);
            mx[fy] = max(mx[fy], mx[fx]);
            return;
        }
        un(x, y, k - 1);
        un(x + (1 << k - 1), y + (1 << k - 1), k - 1);
    }
}
using namespace UDS;
signed main() {
    IOS;
    cin >> n >> m;
    init();
    for (int i = 1, opt, l, r, len; i <= m; i++) {
        cin >> opt >> l;
        if (opt == 1) {
            cout << mn[gf(l, 0)] << " " << mx[gf(l, 0)] << "\n";
        } else {
            cin >> r >> len;
            int k = lg[len];
            un(l, r, k);
            un(l + len - (1 << k), r + len - (1 << k), k);
        }
    }
    return 0;
}
```
