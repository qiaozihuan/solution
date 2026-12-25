[link](https://www.luogu.com.cn/problem/P10149)


# 题意

给出序列 $a$，每次询问 $[l,r]$ 中有多少个三元组 $l\le i<j<k\le r$ 满足 $a_i=a_k>a_j$。

$n,m\le 5\times 10^5,a_i\le n$。

# 题解

第一道 Ynoi！

观察到这个题容易维护单点，不好维护区间，考虑莫队。

考虑如何快速计算加入一个点的贡献。容易发现前缀和一下就行了。具体地，每个点维护一个 $f_i$ 表示 $[1,i-1]$ 中小于 $a_i$ 的有多少个。这个可以树状数组预处理得出。那么两个相同的点之间的贡献就是 $f_i-f_j$。

设当前 $[l,r]$ 中 $f_x$ 的总和为 $s_x$，出现 $x$ 的次数为 $c_x$，那么在右侧加入一个点的贡献就是 $c_{a_i}f_i-s_{a_i}$。左侧同理。删除一个点同理。

于是这题就做完了。

时间复杂度 $O(n\sqrt n)$。不卡常。

# 实现

注意计算贡献时的顺序。

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long LL;
const int N = 500005;
int n, m, a[N], f[N], tr[N], cnt[N];
LL s[N], ans[N];
struct qry {
    int l, r, id, b;
    bool operator< (const qry &T) const { return b < T.b || (b == T.b && ((b & 1 && r < T.r) || (!(b & 1) && r > T.r))); }
} q[N];
#define lowbit(x) x & (-x)
void update(int x, int val) { for (; x <= n; x += lowbit(x)) tr[x] += val; }
int gsum(int x) {
    int sum = 0;
    for (; x; x -= lowbit(x)) sum += tr[x];
    return sum;
}
void adl(int x, LL &sum) {
    if (cnt[a[x]]) sum += s[a[x]] - 1ll * cnt[a[x]] * f[x];
    s[a[x]] += f[x], cnt[a[x]]++;
}
void adr(int x, LL &sum) {
    if (cnt[a[x]]) sum += 1ll * cnt[a[x]] * f[x] - s[a[x]];
    s[a[x]] += f[x], cnt[a[x]]++;
}
void dl(int x, LL &sum) {
    cnt[a[x]]--, s[a[x]] -= f[x];
    if (cnt[a[x]]) sum -= s[a[x]] - 1ll * cnt[a[x]] * f[x];
}
void dr(int x, LL &sum) {
    cnt[a[x]]--, s[a[x]] -= f[x];
    if (cnt[a[x]]) sum -= 1ll * cnt[a[x]] * f[x] - s[a[x]];
}
int main() {
    scanf("%d%d", &n, &m);
    for (int i = 1; i <= n; i++) scanf("%d", &a[i]), f[i] = gsum(a[i] - 1), update(a[i], 1);
    int B = n / sqrt(m);
    for (int i = 1; i <= m; i++) scanf("%d%d", &q[i].l, &q[i].r), q[i].id = i, q[i].b = (q[i].l - 1) / B + 1;
    sort(q + 1, q + m + 1);
    LL sum = 0;
    for (int i = 1, l = 1, r = 0; i <= m; i++) {
        while (l > q[i].l) l--, adl(l, sum);
        while (r < q[i].r) r++, adr(r, sum);
        while (l < q[i].l) dl(l, sum), l++;
        while (r > q[i].r) dr(r, sum), r--;
        ans[q[i].id] = sum;
    }
    for (int i = 1; i <= m; i++) printf("%lld\n", ans[i]);
    return 0;
}
```
