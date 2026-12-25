### [P9368 [ICPC 2022 Xi'an R] Streets](https://www.luogu.com.cn/problem/P9368)

设 $n, m$ 同阶。

设选取矩形的左右边界横坐标为 $x_1, x_2(x_1\leq x_2)$，权值为 $a_1, a_2$，上下边界的纵坐标为 $y_1, y_2(y_1\leq y_2)$，权值为 $b_1, b_2$，则矩形的代价为 $(x_2 - x_1)(b_1 + b_2) + (y_2 - y_1)(a_1 + a_2)$。

固定 $x_2 - x_1$，为最小化矩形的代价，需要最小化 $a_1 + a_2$。设 $va_i$ 表示当 $x_2 - x_1 = i$ 时 $a_1 + a_2$ 的最小值，同理设 $vb_i$。这部分是 $\mathcal{O}(n ^ 2)$，因为有 $\min + $ 卷积的限制所以做不到更快。

枚举 $i$，则要求最大的 $j$，使得 $f(i, j) = i\times vb_j + j\times va_i\leq c$。

考虑二分答案，相当于对所有 $j\geq mid$ 求 $f(i, j)$ 的最小值。固定 $i$ 之后，$f(i, j) = i(\frac {va_i} i\times j + vb_j)$。把 $(j, vb_j)$ 看成平面上的点，那么就是求一段后缀的点在给定斜率 $\frac {va_i} i$ 下的截距最小值。

用线段树维护区间凸包结合凸包二分，单次询问 $\mathcal{O}(v\log v\log ^ 2n)$，其中 $v$ 是坐标的范围。

对每个 $i$ 都二分太浪费了。注意到答案是 $\max_{f(i, j) \leq c} ij$，考虑从大到小枚举 $i$，并维护指针 $p$ 表示对所有 $j\geq p$，$f(i, j) > c$。当 $i$ 减小的时候，如果存在 $j\geq p$ 使得 $f(i, j) > c$，那么使用 $ij$ 更新答案，并让 $p\gets j + 1$。因为 $i$ 是降序枚举，所以只有 $p$ 增加才有可能更新答案，这保证了正确性。此时单次询问 $\mathcal{O}(v\log ^ 2 n)$。

现在后缀凸包的左端点 $p$ 单调不降，所以先从右往左做一遍凸包，并记录每个点弹出哪些点，这样在左端点右移时即可快速还原凸包。时间复杂度 $\mathcal{O}(n ^ 2 + Tv\log n)$。

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

constexpr int N = 5e3 + 5;
constexpr int V = 1e5 + 5;

int n, m, T;
ll a[N], b[N], X[N], Y[N], x[V], y[V];

int top, stc[V];
vector<int> buc[V];
ll cross(int i, int j, int k) {
  return (j - i) * (x[k] - x[j]) - (k - j) * (x[j] - x[i]);
}

int main() {
  cin >> n >> m >> T;
  for(int i = 0; i < V; i++) x[i] = y[i] = 1e13;
  for(int i = 1; i <= n; i++) cin >> X[i];
  for(int i = 1; i <= n; i++) cin >> a[i];
  for(int i = 1; i <= m; i++) cin >> Y[i];
  for(int i = 1; i <= m; i++) cin >> b[i];
  for(int i = 1; i <= n; i++) {
    for(int j = i + 1; j <= n; j++) {
      x[X[j] - X[i]] = min(x[X[j] - X[i]], a[i] + a[j]);
    }
  }
  for(int i = 1; i <= m; i++) {
    for(int j = i + 1; j <= m; j++) {
      y[Y[j] - Y[i]] = min(y[Y[j] - Y[i]], b[i] + b[j]);
    }
  }
  stc[1] = V - 1;
  for(int i = V - 2; i; i--) {
    while(top > 2 && cross(i, stc[top], stc[top - 1]) <= 0) {
      buc[i].push_back(stc[top--]);
    }
    reverse(buc[i].begin(), buc[i].end());
    stc[++top] = i;
  }
  while(T--) {
    static int tmp[V];
    memcpy(tmp, stc, V << 2);
    ll c, ans = 0, pt = 1, ttop = top;
    cin >> c;
    auto ok = [&](ll a, ll b) {
      int l = 1, r = top;
      while(l < r) {
        int m = l + r >> 1;
        if(a * x[stc[m]] + b * stc[m] <= a * x[stc[m + 1]] + b * stc[m + 1]) r = m;
        else l = m + 1;
      }
      if(a * x[stc[l]] + b * stc[l] <= c) {
        ans = max(ans, a * pt), top--;
        for(int it : buc[pt]) stc[++top] = it;
        return pt++, 1;
      }
      else return 0;
    };
    for(int i = V - 1; i; i--) {
      while(ok(i, y[i]));
    }
    cout << ans << "\n";
    memcpy(stc, tmp, V << 2), top = ttop;
  }
  return 0;
}
```
