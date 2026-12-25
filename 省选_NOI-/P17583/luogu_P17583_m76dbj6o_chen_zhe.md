固定的移动会让普通的坐标偏序失效，但它们可以被直接扣掉。宝箱 $(a,b)$ 只可能在第 $t=a+b$ 步到达。预处理前 $t$ 步中固定的向右、向上次数 $R_t,U_t$，要经过这个箱子，前面的问号必须恰有 $x=a-R_t$ 个选成向右、$y=b-U_t$ 个选成向上。若有一项为负，箱子不可达；否则 $x+y$ 自动等于前 $t$ 步的问号总数，所以这两个数确实能实现。

现在将宝箱的坐标改成 $(x,y)$，只记录自由选择所贡献的步数。经过一个状态后再经过另一个状态，恰好要求两维都不减少。必要性来自累计次数不能减少；充分性也直接成立：将两时刻之间新增的问号分别分配为两维的增量即可。对于两个不同的状态，两维之和增加，也就保证了原时刻先后关系正确。因此问题成为二维偏序上的最大权链。

有一个容易忽略的细节：不同原坐标可能变成同一个状态。这意味着经过这些宝箱的时刻之间没有新的问号，只是在执行固定移动。一旦选择到达这个状态，就会经过其中的全部宝箱，所以应当把它们的权值合并。

将合并后的点按第一维、第二维的字典序排序，用树状数组维护第二维前缀的最大收益。当前点 $(x,y)$ 的最佳收益，就是已经处理的点中第二维不超过 $y$ 的最大收益，加上当前权值；算完立即在 $y$ 处更新。排序保证这些前驱的第一维不超过 $x$。特别地，第一维相同、第二维递增的点也可以依次经过，不需要像严格偏序问题那样延迟更新。所有价值为正，允许从零收益开始，最终取最大状态值即可。

### 复杂度分析

前缀统计为 $O(m)$，排序为 $O(n\log n)$，树状数组查询与更新为 $O(n\log m)$。总时间复杂度为 $O(m+n\log n+n\log m)$，空间复杂度为 $O(m+n)$。总价值可达 $3\times10^{14}$，需用 `long long` 保存。

### 参考代码

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

struct Point { int x, y; ll w; };
struct BIT {
    vector<ll> t;
    BIT(int n) : t(n + 1) {}
    void add(int x, ll v) {
        for (++x; x < (int)t.size(); x += x & -x) t[x] = max(t[x], v);
    }
    ll query(int x) {
        ll ans = 0;
        for (++x; x; x -= x & -x) ans = max(ans, t[x]);
        return ans;
    }
};

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    int m, n;
    string s;
    cin >> m >> n >> s;
    vector<int> r(m + 1), u(m + 1);
    for (int i = 1; i <= m; ++i) {
        r[i] = r[i - 1] + (s[i - 1] == 'R');
        u[i] = u[i - 1] + (s[i - 1] == 'U');
    }
    vector<Point> a;
    for (int i = 0; i < n; ++i) {
        int x, y;
        ll w;
        cin >> x >> y >> w;
        int time = x + y;
        x -= r[time];
        y -= u[time];
        if (x >= 0 && y >= 0) a.push_back({x, y, w});
    }
    sort(a.begin(), a.end(), [](Point a, Point b) {
        return tie(a.x, a.y) < tie(b.x, b.y);
    });
    BIT bit(m + 1);
    ll ans = 0;
    for (int i = 0; i < (int)a.size();) {
        int j = i;
        ll w = 0;
        // 同一变换坐标间只有强制移动，可以收集其中所有宝箱。
        while (j < (int)a.size() && a[j].x == a[i].x && a[j].y == a[i].y) w += a[j++].w;
        ll cur = bit.query(a[i].y) + w;
        bit.add(a[i].y, cur);
        ans = max(ans, cur);
        i = j;
    }
    cout << ans << '\n';
}
```
