比较不牛的 $O(N\log N)$ 的做法。

令 $K$ 为最小的整数满足 $2^K\ge N$。

先特判 $2^K=N$ 的情况。

容易发现，现在只有 $N, M$ 的 $0\sim K-1$ 位有用。

考虑 $[0, N)$ 和 $[M, M+N)$ 后 $K$ 位的取值，将它画在数轴上。有以下情况：

1. $M$ 的后 $K$ 位在 $N$ 的后 $K$ 位左边。

![](https://cdn.luogu.com.cn/upload/image_hosting/cuc03mc1.png)

对于这种情况，将中间重叠的部分对应匹配，然后就转换成 $N$ 更小的子问题。

2. $M$ 的后 $K$ 位在 $N$ 的后 $K$ 位右边。

![](https://cdn.luogu.com.cn/upload/image_hosting/19uzf06l.png)

首先因为 $N\ge 2^{K-1}+1$，所以 $M$ 的后 $K$ 位一定包含 $2^K-1$。

对于紫色线段，先两两匹配。对于绿色线段和蓝色线段两两匹配，即对于 $i$ 满足它被蓝色线段包含，将 $i$ 和 $i+2^{K-1}$ 匹配。然后将 $N'\gets N-2^{K-1}$，$M'\gets M-2^{K-1}$，就变成了一个子问题。递归求解即可。

**注意：** 上述情况可能会有不存在蓝色线段（紫色线段包含了 $2^{K-1}$），需要特殊处理，方法与不存在该情况的相似。

时间复杂度：由于每一次 $2$ 操作会让 $K$ 减 $1$。进行一次操作 $1$ 后必然变成操作 $2$。所以时间复杂度为 $O(N\log N)$。

### 代码

```cpp
#include <bits/stdc++.h>

using i64 = long long;

int main() {
  std::ios::sync_with_stdio(false);
  std::cin.tie(nullptr);

  int N, M;
  std::cin >> N >> M;

  auto work = [&](auto self, int N, int M) -> std::vector<std::pair<int, int>> {
    int logn = std::__lg(N);
    std::vector<std::pair<int, int>> ans;
    if ((1 << logn) == N) {
      for (int i = M; i < N + M; i++) {
        ans.emplace_back(i & (1 << logn) - 1, i);
      }
      return ans;
    }
    logn++;
    int K = M & ((1 << logn) - 1);
    if (K >= N) {
      int c = 0;
      for (int i = M + (K ^ (1 << logn) - 1) + 1; i < M + N; i++) {
        c++;
        ans.emplace_back(i & (1 << logn) - 1, i);
      }

      while (c < N && !(c >> (logn - 1) & 1)) {
        ans.emplace_back(c, M - K + c + (1 << logn - 1));
        c++;
      }

      while (ans.size() > (1 << logn - 1)) {
        ans.pop_back();
      }

      auto res = self(self, N - (1 << logn - 1), M - (1 << logn - 1));
      for (auto [x, y] : res) {
        x += 1 << logn - 1;
        y += 1 << logn - 1;
        if ((y & (1 << logn) - 1) >= (1 << logn - 1)) {
          ans.emplace_back(x, y);
        } else {
          ans.emplace_back(x, M + (K ^ (1 << logn) - 1) + 1 + (1 << logn - 1) + (y & (1 << logn) - 1));
        }
      }
    } else {
      for (int i = K; i < N; i++) {
        ans.emplace_back(i, M + i - K);
      }
      int t = N - K;
      N -= t;
      M += t;
      auto res = self(self, N, M);
      for (auto [x, y] : res) {
        ans.emplace_back(x, y);
      }
    }
    return ans;
  };

  auto ans = work(work, N, M);
  for (auto [x, y] : ans) {
    std::cout << x << " " << y << "\n";
  }

  return 0;
}
```
