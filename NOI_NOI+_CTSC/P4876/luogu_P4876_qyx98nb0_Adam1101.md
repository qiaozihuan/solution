### 题意简述
平面上有 $n$ 个点，寻找一个起点使得与起点曼哈顿距离 $\le k$ 的点的牧草总量最大。

### 思路
题面一看就很像扫描线，但是还有点不同。

画出平面直角坐标系中与原点曼哈顿距离为 $k$ 的点，发现大概长这样：

![](https://cdn.luogu.com.cn/upload/image_hosting/3f9bnl58.webp)

显然这样不太好搞，如果我们想用扫描线的话，图必须长成这样：

![](https://cdn.luogu.com.cn/upload/image_hosting/f87mxc7u.webp)

是不是很像？其实就是把头歪过来。

我们稍稍推一下公式：

把原坐标轴逆时针旋转 $\theta$，则原来的点 $(x, y)$ 变为 $(x', y')$，满足：
$$
\begin{aligned}
x' = x \cos \theta - y \sin \theta \\
y' = x \sin \theta + y \cos \theta
\end{aligned}
$$
取 $\theta = 45^\circ$，得
$$
\begin{aligned}
x' = \frac{\sqrt{2}}{2} \cdot x - \frac{\sqrt{2}}{2} \cdot y \\
y' = \frac{\sqrt{2}}{2} \cdot x + \frac{\sqrt{2}}{2} \cdot y 
\end{aligned}
$$
由于观察图可得，要进行一下缩放，把原图放大 $\sqrt{2}$ 倍，所以公式变成
$$
\begin{aligned}
x' = x - y \\
y' = x + y
\end{aligned}
$$
所以把所有输入的点 $(x, y)$ 变成 $(x - y, x + y)$，再仿照 [P1502 窗口的星星](https://www.luogu.com.cn/problem/P1502)的方法，把每个点看成一个矩形，扫描线即可。

### 代码实现
::::success[AC 代码]
```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
#define mid (l + r >> 1)
#define lid (i << 1)
#define rid (i << 1 | 1)

const int N = 1e5 + 10;
struct Dot {
    int x1;
    int x2;
    int y;
    int f;
}d[N * 2];
int lsh[N * 2], tr[N * 8], tag[N * 8];

bool cmp(Dot x, Dot y) {
    if (x.y == y.y) return x.f > y.f;
    return x.y < y.y;
}

// 线段树操作：
void ad(int i, int k) {
    tr[i] += k;
    tag[i] += k;
}

void pd(int i) {
    ad(lid, tag[i]);
    ad(rid, tag[i]);
    tag[i] = 0;
}

void pu(int i) {
    tr[i] = max(tr[lid], tr[rid]);
}

void add(int i, int l, int r, int L, int R, int k) {
    if (R < lsh[l] || L > lsh[r]) return ;
    if (L <= lsh[l] && lsh[r] <= R) {
        ad(i, k);
        return ;
    }
    pd(i);
    add(lid, l, mid, L, R, k);
    add(rid, mid + 1, r, L, R, k);
    pu(i);
}

signed main() {
    int n, k;
    cin >> n >> k;
    k *= 2;
    for (int i = 1; i <= n; i++) {
        int x, y, z;
        cin >> z >> x >> y;
        int x1 = x - y, y1 = x + y;  // 坐标变换
        int x2 = x1 + k, y2 = y1 + k;
        d[i * 2 - 1] = Dot{x1, x2, y1, z};
        d[i * 2] = Dot{x1, x2, y2, -z};
        lsh[i * 2 - 1] = x1, lsh[i * 2] = x2;
    }
    n = n + n;
    sort(lsh + 1, lsh + n + 1);  // 离散化
    int m = unique(lsh + 1, lsh + n + 1) - lsh - 1;
    sort(d + 1, d + n + 1, cmp);
    int ans = 0;
    for (int i = 1; i <= n; i++) {  // 扫描线
        add(1, 1, m, d[i].x1, d[i].x2, d[i].f);
        ans = max(ans, tr[1]);
    }
    cout << ans << "\n";
    return 0;
}
```
::::
