**题目大意：**

给定长度为 $n$ 的正整数序列，区间 $[l,\,r]$ 合法当且仅当满足以下条件：

- 存在实数 $L$，使得区间 $[l,\,r]$ 中任意一个元素 $a_i$，可以使得其变为 $2L - a_i$（也可以不变），存在一种方案使得 $[l,\,r]$ 递增。

求序列中合法的区间个数。

------------

大力分讨题。

首先有一个入门结论是区间 $[l,\,r]$ 若存在区间 $[l',\,r']$ 满足 $l' \le l \le r \le r'$，则若区间 $[l',\,r']$ 合法则区间 $[l,\,r]$ 合法。否则若 $[l,\,r]$ 不合法，则 $[l',\,r']$ 必然不合法。

那么就有一个显然的双指针把枚举区间的复杂度优化成 $\Theta(n)$，每次我们相当于加入/删除端点，求当前区间是否合法

不妨考虑三个 $a_{i - 1},\,a_i,\,a_{i + 1}$。

钦定 $a_{i - 1} < a_{i + 1}$，反过来的情况只是全部取 $2L - a_i$ 后的镜像。

考虑 $a_i < a_{i - 1} < a_{i + 1}$ 的情况。

- 显然两边不变的情况下，只能考虑选择 $2L - a_i$，此时要满足 $a_{i - 1} < 2L - a_i < a_{i + 1}$，即 $a_{i - 1} + a_i < 2L < a_{i + 1} + a_i$；或者令 $2L - a_{i - 1} < a_i < a_{i + 1}$，即 $2L < a_{i - 1} + a_i$；或者令 $2L - a_{i - 1} < 2L - a_{i} < a_{i + 1}$，此时 $2L < a_{i} + a_{i + 1}$。

注意到因为 $a_{i + 1} > a_{i - 1}$，所以最后一种取法 $L$ 的可能取值包含了前两种取法。

即 $a_i < a_{i - 1} < a_{i + 1}$ 的时候，令 $a_{i - 1},\,a_i$ 都变为自身的镜像最优。

当 $a_{i - 1} < a_i < a_{i + 1}$ 的时候，显然都取原来的值最优。

考虑 $a_{i - 1} < a_{i + 1} < a_{i}$。我们发现取 $a_i$ 变为 $2L - a_i$，$a_{i + 1}$ 变为 $2L - a_{i + 1}$ 最优。此时 $2L > a_i + a_{i - 1}$。

发现什么了吗？连续上升和连续下降都可以直接全部不变或者全部变为镜像，而在上面的讨论中我们已经把峰和谷的情况给讨论完了。

那么接下来考虑 $[l,\,r - 1]$ 是合法的，加入 $r$ 的情况。

- $a_r > a_{r - 1} > a_{r - 2}$，直接作为原值即可。

- $a_r < a_{r - 1} < a_{r - 2}$，全部取镜像即可。

- $a_{r - 1} \ge \max(a_r,\,a_{r - 2})$，形成了一个以 $a_{r - 1}$ 为顶的峰顶，根据上述讨论，$L$ 的下界 $L_{\text{min}}$ 变为 $\max(L_{\text{min}},\,a_{r - 1} + \min(a_{r - 2},\,a_{r}))$。

- $a_{r - 1} \le \min(a_r,\,a_{r - 2})$，形成了一个以 $a_{r - 1}$ 为底的谷底，根据上述讨论，$L$ 的上界 $L_{\text{max}}$ 变为 $\min(L_{\text{max}},\,a_{r - 1} + \max(a_{r - 2},\,a_{r}))$。

注意到这个东西本质上是一个开区间 $\max$ 和一个开区间 $\min$，直接做即可。

最后只需要判断 $L$ 的下界是否小于 $L$ 的上界即可，时间复杂度 $\Theta(n \log n)$，代码中求 RMQ 使用了 zkw 树。

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long int ll;
using pll = pair<ll, ll>;
const int maxn = 2e6 + 10;
const ll mod = 1e9 + 7;
const ll inf = 114514191981052013LL;
ll a[maxn], b[maxn], c[maxn], ans = 0; int n, M = 1;
inline int qry(int l, int r) {
    if (l > r) return 1;
    ll pb = -inf, pc = inf;
    for (l = l + M - 1, r = r + M + 1; l ^ r ^ 1; l >>= 1, r >>= 1) {
        if (~l & 1) pb = max(pb, b[l ^ 1]), pc = min(pc, c[l ^ 1]);
        if (r & 1) pb = max(pb, b[r ^ 1]), pc = min(pc, c[r ^ 1]);
    }
    return pb < pc;
}
int main() {
    memset(b, 0xcf, sizeof(b));
    memset(c, 0x3f, sizeof(c));
    scanf("%d", &n); while (M <= n) M <<= 1;
    for (int i = 1; i <= n; i++) scanf("%lld", &a[i]);
        for (int i = 2; i < n; i++) {
        if (a[i] >= max(a[i - 1], a[i + 1])) b[i + M] = a[i] + min(a[i - 1], a[i + 1]);
        if (a[i] <= min(a[i - 1], a[i + 1])) c[i + M] = a[i] + max(a[i - 1], a[i + 1]);
    }
    for (int i = M; i >= 1; i--) b[i] = max(b[i << 1], b[i << 1 | 1]), c[i] = min(c[i << 1], c[i << 1 | 1]);
    for (int i = 1, r = 1; i <= n; i++) {
        while (r < n && qry(i + 1, r)) ++r;
        ans += r - i;
    }
    printf("%lld\n", ans);
    return 0;
}
```
