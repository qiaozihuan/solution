### [P10210 [CTS2024] 水镜](https://www.luogu.com.cn/problem/P10210)

记 $T=2L$。

水位固定时，位置 $i$ 能取的高度只有 $h_i$ 和 $T-h_i$ 两个。相邻两项想严格递增，四种取法各自要求：

- 取 $(h_i,\ h_{i+1})$ 需要 $h_i<h_{i+1}$；
- 取 $(T-h_i,\ T-h_{i+1})$ 需要 $h_i>h_{i+1}$；
- 取 $(h_i,\ T-h_{i+1})$ 需要 $T>h_i+h_{i+1}$；
- 取 $(T-h_i,\ h_{i+1})$ 需要 $T<h_i+h_{i+1}$。

固定 $T$ 之后，这四条会把一部分位置的取值固定住：

- $h_i<h_{i+1}$ 且 $T<h_i+h_{i+1}$：含 $T-h_i$ 的两种都不成立，$r_{i+1}$ 只能取 $h_{i+1}$；
- $h_i<h_{i+1}$ 且 $T>h_i+h_{i+1}$：含 $T-h_{i+1}$ 的两种都不成立，$r_i$ 只能取 $h_i$；
- $h_i>h_{i+1}$ 且 $T<h_i+h_{i+1}$：$r_i$ 只能取 $T-h_i$；
- $h_i>h_{i+1}$ 且 $T>h_i+h_{i+1}$：$r_{i+1}$ 只能取 $T-h_{i+1}$。

归纳一下，矛盾只有三类：

- 单点：$$h_i=h_{i+1},\ h_i+h_{i+1}=T$$。
- 峰处冲突：$$h_{i-1}\le h_i,\ h_{i-1}+h_i\ge T,\quad h_i\ge h_{i+1},\ h_i+h_{i+1}\ge T$$。
- 谷处冲突：$$h_{i-1}\ge h_i,\ h_{i-1}+h_i\le T,\quad h_i\le h_{i+1},\ h_i+h_{i+1}\le T$$


第一类：两侧取值刚好重合，做不出严格递增，只在 $T=h_i+h_{i+1}$ 这一个点发生。

第二类：前两个条件固定 $r_i=h_i$，后两个条件固定 $r_i=T-h_i$，同一位置被要求取两个值，所以峰要求 $T>\min(h_{i-1}+h_i,\ h_i+h_{i+1})$。

第三类对称，所以谷要求 $T<\max(h_{i-1}+h_i,\ h_i+h_{i+1})$。

单调三点两个条件是反方向，交集为空，永不矛盾。

于是 $(u,v)$ 合法当且仅当所有下界的最大值严格小于所有上界的最小值。

接下来思考如何计数。

因为右端点右移时左边最大值只增、右边最小值只减，所以固定左端点后合法的右端点是一段前缀，二分出断点即可。

区间最大值、最小值各用一个 ST 表，总时间复杂度 $O(n\log n)$。

:::success[Code]

```cpp
# include <bits/stdc++.h>
using namespace std;
const int N = 5e5 + 10;
const long long INF = 1e18;
long long h[N], f[N][22], g[N][22];
long long query1(int l, int r) {
    return max(f[l][__lg(r - l + 1)], f[r - (1 << __lg(r - l + 1)) + 1][__lg(r - l + 1)]);
}
long long query2(int l, int r) {
    return min(g[l][__lg(r - l + 1)], g[r - (1 << __lg(r - l + 1)) + 1][__lg(r - l + 1)]);
}
int main() {
    int n;
    scanf("%d", &n);
    for (int i = 1; i <= n; i++) {
        scanf("%lld", &h[i]);
    }
    for (int i = 2; i < n; i++) {
        f[i][0] = -INF;
        g[i][0] = INF;
        if (h[i - 1] <= h[i] && h[i] >= h[i + 1]) {
            f[i][0] = min(h[i - 1] + h[i], h[i] + h[i + 1]);
        }
        if (h[i - 1] >= h[i] && h[i] <= h[i + 1]) {
            g[i][0] = max(h[i - 1] + h[i], h[i] + h[i + 1]);
        }
    }
    for (int i = 1; (1 << i) <= n; i++) {
        for (int j = 1; j + (1 << i) - 1 <= n; j++) {
            f[j][i] = max(f[j][i - 1], f[j + (1 << (i - 1))][i - 1]);
            g[j][i] = min(g[j][i - 1], g[j + (1 << (i - 1))][i - 1]);
        }
    }
    long long ret = 0;
    for (int i = 1; i < n; i++) {
        int l = i + 1, r = n, pos = -1;
        while (l <= r) {
            int mid = (l + r) >> 1;
            if (i + 1 >= mid || query1(i + 1, mid - 1) < query2(i + 1, mid - 1)) {
                l = mid + 1;
                pos = mid;
            } else {
                r = mid - 1;
            }
        }
        ret += pos - i;
    }
    printf("%lld", ret);
    return 0;
}
```
:::
