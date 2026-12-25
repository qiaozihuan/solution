题目关键在于发现排列 $T$ 对答案没有影响。

很容易证明因为如果 $a$ 在 $b$ 后面，可以将 $a$ 和 $b$ 交换，那么 $T$ 就没有任何作用了。

那么题目转变为一个很模板的三维偏序，时间复杂度 $O(n \log^2 n)$，可以直接套 cdq 板子，据说卡常可过，但还是考虑如何单 $\log$ 解决这个问题。

一个比较容易想到的可能是，单 $\log$ 可以对应偏序维度的降低，即仅使用二维偏序做容斥来解决。

考虑两个两个序列做二维偏序，并对其求交集同样可以得到答案。

此时如果对应到三维偏序上有几种情况：

1. 偏序了三维的数对，在三次二维偏序中计算了三次。

2. 偏序了二维的数对，在二维偏序中计算了恰好一次。

3. 偏序了一维和零维的数对，无法对答案产生贡献。

同时由于三次二维偏序显然具有对称性，因此前两种数对的数量之和与第三种数对的数量相等。

因此从答案总数中减去 $\frac{n(n - 1)}{2}$，并除以二消去仅偏序二维的情况数之后就是三维偏序的情况数。

这种做法仅使用三次二维偏序，时间复杂度 $O(n \log n)$。

:::success[code]
```cpp
#include <bits/stdc++.h>
#define int long long
#define lowbit(x) (x & -x)
using namespace std;
const int N = 5e5 + 5;
int t[N << 1], n, x, a[N], b[N], c[N], p[N];
int query(int x) {
    int ans = 0;
    while (x) ans += t[x], x -= lowbit(x);
    return ans;
}
void add(int x, int y) {
    while (x <= 1e6) t[x] += y, x += lowbit(x);
}
int C (int A[], int B[]) {
    fill(t, t + n + 1, 0);
    for (int i = 1; i <= n; i++) p[B[i]] = A[i];
    int ans = 0;
    for (int i = 1; i <= n; i++) ans += query(p[i]), add(p[i], 1);
    return ans;
}
signed main() {
    ios::sync_with_stdio(0);
    cin.tie(0); cout.tie(0);
    cin >> n;
    for (int i = 1; i <= n; i++) cin >> x;
    for (int i = 1; i <= n; i++) cin >> x, a[x] = i;
    for (int i = 1; i <= n; i++) cin >> x, b[x] = i;
    for (int i = 1; i <= n; i++) cin >> x, c[x] = i;
    cout << (C(a, b) + C(b, c) + C(c, a) - (n * (n - 1) / 2)) / 2 << "\n";
    return 0;
}
```
:::
