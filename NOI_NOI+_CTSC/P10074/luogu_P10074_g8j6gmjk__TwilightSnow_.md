# 题解：P10074 \[GDKOI2024 普及组] 刷野 III

斜优，启动！！！

## 解法

考虑动态规划。

不难发现，主人翁有两种策略：

1. 逮住一个怪物 $x$，一直肘到死。
2. 逮住一个怪物 $x$，并选择一个血量线 $a_i$，如若肘了 $a_i$ 下还没有肘死，我们就扔掉换一只肘。

那么，在最劣的情况下，我们就要把血量 $\ge a_i$ 的全部肘一遍。所以，我们可以从小到大排个序，那么就有 $n-i+ 1$ 个怪物被肘了 $a_i$ 下，代价就是 $a_i \times (n-i+1)$。

设 $f_{i,j}$ 表示在前 $i$ 个怪物中，有 $j$ 个怪物已经被肘死了，并且钦定 $a_i$ 为血量线。假设前面在 $k$ 时已经划分过一次血量线，那么此时 $a_i$ 其实已经被肘掉了 $a_k$ 的血量了，所以，转移方程就是 $f_{i,j} = \min_{k < i} \left\{ f_{k,j-1} + (a_i-a_k) \times (n-i+1) \right\}$。

但是这还没完，$O(n^3)$ 次方还不足以通过此题（~~为啥我总感觉洛谷神机可以过？~~），所以，斜率优化即可。不会斜率优化的小伙伴可以看看这篇[题解](https://www.luogu.com.cn/article/8v0t07uz)。

## 代码

```
#include <bits/stdc++.h>

using namespace std;

#define int long long
#define db double
#define up(i, s, t) for (int i = s; i <= t; i++)
#define down(i, s, t) for (int i = s; i >= t; i--)

const int N = 2010;

int n, m;
int a[N], f[N][N], s[N];

int y(int ix, int iy, int j) { return f[ix][j] - f[iy][j]; }
int x(int ix, int iy) { return a[ix] - a[iy]; }
int l(int i) { return n - i + 1; }
db k(int ai, int bi, int j) { return 1.0 * y(ai, bi, j) / x(ai, bi); }

signed main() {
    ios::sync_with_stdio(0);
    cin.tie(0);

    cin >> n >> m;
    up(i, 1, n) cin >> a[i];

    sort(a + 1, a + n + 1);
    memset(f, 0x3f, sizeof f);
    f[0][0] = 0;

    up(j, 1, m) {
        int t = 0;
        up(i, 1, n) {
            while (t > 1 && k(s[t - 1], s[t], j - 1) >= k(i - 1, s[t], j - 1)) t--;
            s[++t] = i - 1;
            while (t > 1 && k(s[t - 1], s[t], j - 1) >= l(i)) t--;
			int kk = s[t];
            f[i][j] = f[kk][j - 1] + (a[i] - a[kk]) * l(i);
        } 
    }

    int res = 1e18;
    up(i, 1, n) res = min(res, f[i][m]);
    cout << res << '\n';
    
    return 0;
}
```
