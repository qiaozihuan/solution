给一个在线且好写的方法。

和的限制不好刻画，转化为求差分数组 $a$ 的最长回文长度。

将数组全部乘以 $2$ 并在相邻两个数中间差一个 $0$，那么回文中心一定是在一段中点上面。可以将这一段当作回文中心，用 manacher 算出以第 $i$ 段为回文中心的最长回文半径，就是注意算真正的长度的时候是计算左端点到 $i$ 的中点。

然后变成了这样一个数据结构问题：查询：

$$\max_{i=l}^r\min(x_{i-1}-x_{l-1}+\frac{a_i}{2},x_r-x_i+\frac{a_i}{2},p_i)$$

二分出最大的 $mid$ 使得 $x_{mid-1}-x_{l-1}\le x_r-x_{mid}$，那么 $[l,mid]$ 内的限制由 $x_{i-1}-x_{l-1}+\frac{a_i}{2}$ 取到，$[mid+1,r]$ 则是由 $x_r-x_i+\frac{a_i}{2}$ 取到，接下来以前者为例。

对应不能超过左端点的限制，有一个巧妙的解法：二分答案 $ans$，要求 $i$ 必须在 $[l',mid]$ 之前，要求 $x_{i-1}-x_{l'-1}+\frac{a_i}{2}\ge ans$，这样只需要 check $p_i$ 是否能 $\ge ans$，即查询 $[l',mid]$ 内 $p_i$ 的最大值，可以用 st 表维护一下。

不过由于要找 $l'$ 所以是 $\log^2n$ 的。但都 st 表了，不如直接从 $mid$ 开始倍增，每次如果扩展完 $p_i$ 仍小于上面那个限制就扩展，最后再与刚超出的情况取个 $\max$ 即可。

> 当然还可以线段树二分，复杂度相同，
>
> 讲个笑话，一开始我求区间 $\max$ 想的是用线段树，结果优化第一个想到的不是变成线段树上二分而是直接改成倍增，意思最近几天做了几道倍增题做魔怔了。

这样就是 $O((n+q)\log n)$ 的。代码有细节但挺好写的。

```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
const int N = 4e5 + 5, M = 20;
const int INF = 1e16;
int a[N], b[N], p[N], s[N], f[N][M];
inline int qry(int l, int r) {
    int k = __lg(r - l + 1);
    return max(f[l][k], f[r - (1 << k) + 1][k]);
}
inline int Sl(int l, int r) {
    return l > r ? 0 : s[r] - s[l] + b[l] / 2; 
}
inline int Sr(int l, int r) {
    return l > r ? 0 : s[r - 1] - s[l - 1] + b[r] / 2; 
}
inline int get_mid(int l, int r) {
    int L = l, R = r, res = 0;
    while (L <= R) {
        int mid = L + R >> 1;
        if (Sr(l, mid) <= Sl(mid, r)) res = mid, L = mid + 1;
        else R = mid - 1; 
    }
    return res; 
}
inline int get1(int l, int m) {
    int mx = 0, now = m;
    for (int i = M - 1; ~i; i--) {
        int j = now - (1 << i);
        if (j < l - 1) continue; 
        if (max(mx, f[j + 1][i]) <= Sr(l, j + 1))
            mx = max(mx, f[j + 1][i]), now = j; 
    }
    if (now >= l) mx = max(mx, min(Sr(l, now), f[now][0]));
    return mx; 
}
inline int get2(int m, int r) {
    int mx = 0, now = m;
    for (int i = M - 1; ~i; i--) {
        int j = now + (1 << i);
        if (j > r + 1) continue;
        if (max(mx, f[now][i]) <= Sl(j - 1, r))
            mx = max(mx, f[now][i]), now = j;
    }
    if (now <= r) mx = max(mx, min(Sl(now, r), f[now][0]));
    return mx; 
}
signed main() {
    ios::sync_with_stdio(false);
    cin.tie(0), cout.tie(0);
    int n; cin >> n;
    for (int i = 1; i <= n; i++) cin >> a[i], a[i] *= 2;
    for (int i = 1; i < n; i++) 
        b[i * 2 - 1] = 0, b[i * 2] = a[i + 1] - a[i]; 
    b[n = 2 * n - 1] = 0, b[0] = INF, b[n + 1] = INF + 1; 
    for (int i = 1; i <= n; i++) s[i] = s[i - 1] + b[i];
    for (int i = 1, r = 0, mid; i <= n; i++) {
        if (r >= i) p[i] = min(p[2 * mid - i], r - i + 1);
        while (b[i + p[i]] == b[i - p[i]]) p[i]++;
        if (i + p[i] - 1 > r) r = i + p[i] - 1, mid = i;
    }
    for (int i = 1; i <= n; i++) f[i][0] = Sl(i, i + p[i] - 1);
    for (int j = 1; j < M; j++)
        for (int i = 1; i + (1 << j) - 1 <= n; i++)
            f[i][j] = max(f[i][j - 1], f[i + (1 << j - 1)][j - 1]);
    int q; cin >> q;
    while (q--) {
        int l, r, m; cin >> l >> r;
        r--, l = l * 2 - 1, r = r * 2 + 1, m = get_mid(l, r);
        cout << max(get1(l, m), get2(m + 1, r)) << '\n';
    }
    return 0;
}
```
