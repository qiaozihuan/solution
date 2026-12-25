# [P9225 寻宝](https://www.luogu.com.cn/problem/P9225)

推销我的[博客园。](https://www.cnblogs.com/wnsyou-blog/p/22223835/P9225_solution)
## 题意

给定一个整数 $n$，随后给出 $n$ 个数对 $(a_i,b_i)$。

现在你可以进行若干次操作，每次操作选择一个 $i$，其收益为 $2^i$，代价为 $a_i+(k_i-1)\times b_i$，其中 $k_i$ 表示这是第几次选择 $i$ 操作。

问收益达到 $2^n$ 至少需要多少代价。

### 数据范围

- $1\leqslant n\leqslant 10^3$。
- $1\leqslant a_i,b_i\leqslant 10^7$。

## 思路

考虑贪心，首先答案不会超过 $a_n$，那么我的 $k_i$ 也就是 $O(\sqrt{V})$ 级别的。

然后考虑去转移，注意到 $2^i+2^i=2^{i+1}$，即两个 $i$ 操作可以代替一个 $i+1$ 操作，那么考虑从小到大去合并。

在合并 $i-1$ 与 $i$ 的情况时，不难想到贪心地双指针选择较小的优先操作，同时当和超过 $a_n$ 时直接退出即可。

### 复杂度

- 时间：$O(n\sqrt{V})$。
- 空间：$O(\sqrt{V})$。

## Code

```cpp
#include <iostream>
#define _1 (__int128)1

using namespace std;
using ll = long long;
using pii = pair<int, int>;

void FileIO (const string s) {
  freopen((s + ".in").c_str(), "r", stdin);
  freopen((s + ".out").c_str(), "w", stdout);
}

const int N = 1e4 + 10;

int n, a[N], b[N], ti[N], ti_[N], now;

signed main () {
  ios::sync_with_stdio(0), cin.tie(0);
  // FileIO("");
  cin >> n;
  for (int i = 1; i <= n; i++)
    cin >> a[i];
  for (int i = 1, t; i <= n; i++) {
    cin >> b[i];
    if (i != 1) {
      for (int j = 1; j <= now / 2; j++)
        ti[j] = ti[j * 2 - 1] + ti[j * 2]; // 将上一行的结果两两合并
      t = 1;
      for (int x = 1, y = a[i], all = 0; all <= a[n]; all += ti_[t], t++) {
        if (x <= now / 2 && ti[x] <= y) ti_[t] = ti[x++];
        else ti_[t] = y, y += b[i];
        // 双指针选择较小值操作
      }
      now = t - 1;
      for (int j = 1; j <= now; j++) ti[j] = ti_[j];
    } else {
      t = 1;
      for (int x = a[i], all = 0; all <= a[n]; all += ti[t], t++) ti[t] = x, x += b[i]; // 第一行不用合并
      now = t - 1;
    }
  }
  cout << ti[1];
  return 0;
}
```
