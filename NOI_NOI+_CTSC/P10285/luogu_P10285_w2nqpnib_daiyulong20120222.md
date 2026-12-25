此题解为 USACO 官方[题解](https://usaco.org/current/data/sol_prob3_platinum_open24.html)。

## Subtask 1

我们只需要激活一个机器人。让我们对所有可能的激活点进行迭代。如果激活点是 $x$，那么我们花费 $\min(x,L-x)$ 时间来达到该点。然后我们需要等待原始机器人到达圆上的点 $y=x+\Large\frac{L}{2}$。假设 $0≤y<L$（必要时取模），则原始机器人在 $Ky$ 首次到达 $y$。如果在到达 $x$ 之前发生这种情况，则我们需要等待另一个周期的时间 $K(y+L)$。所有激活点的最小值就是答案。

```C++
#include <bits/stdc++.h>
using namespace std;

const int64_t INF = numeric_limits<int64_t>::max();

void chmin(int64_t& x, int64_t y) {
  x = min(x, y);
}

int main () {
  ios_base::sync_with_stdio(0); cin.tie(0);
  int l, r, n, k;
  cin >> l >> r >> n >> k;
  vector<int> a(n);
  for (int& x: a) cin >> x;
  int64_t ans = INF;
  for (int x: a) {
    int t = min(x, l-x);
    int opposite_position = (x + l/2) % l;
    int64_t time_to_reach = 1LL * opposite_position * k;
    if (time_to_reach < t) time_to_reach += 1LL * l * k; // definitely >= t now
    chmin(ans, time_to_reach);
  }
  cout << ans << '\n';
}
```
## Subtask 2

我们需要激活 $R-1$ 机器人。标记这些额外的机器人 $0,1,…,R-2$，使机器人 $i$ 与原始机器人的距离为逆时针 $\Large\frac{L}{R}$ $(i+1)$。对于子集 $S⊆\{0,1,…,R-2\}$ 和 $1≤i≤n$，设 $dp[S][i]$ 是到达激活点 $a_i$ 的最短时间，并激活 $S$ 中的所有机器人。转换如下：从状态 $(S,i)$，我们可以为下一步选择激活点 $a_j$ 和机器人 $k$。我们尽可能快地从 $a_i$ 走到 $a_j$，然后下次发现机器人k应该在的位置与 $a_j$ 对齐。然后我们可以转换到状态 $(S∪\{k\},j)$。基本情况的实现略有不同，因为原始位置 $0$ 不一定是激活点。

时间复杂度为 $O(2^RRN^2)$。

```C++
#include <bits/stdc++.h>
using namespace std;

const int64_t INF = numeric_limits<int64_t>::max();

void chmin(int64_t& x, int64_t y) {
  x = min(x, y);
}

int main () {
  ios_base::sync_with_stdio(0); cin.tie(0);
  int l, r, n, k;
  cin >> l >> r >> n >> k;
  vector<int> a(n);
  for (int& x: a) cin >> x;
  const int64_t ROBOT_PERIOD = 1LL*l*k;

  auto dist = [&] (int x, int y) {
    return min(abs(x - y), l - abs(x - y));
  };
  auto get_next_time = [&] (int i, int j, int64_t t) {
    // given the ith robot after the initial robot, find the next time >= t
    // when it lines up with activiation point j

    // the time must be congruent to k*(a[j] - (l/r) * (i+1)) modulo l*k
    int64_t residue = 1LL * k * (a[j] - (l/r) * (i+1)) % ROBOT_PERIOD;
    if (residue < 0) residue += ROBOT_PERIOD;
    int64_t z = ROBOT_PERIOD * (t/ROBOT_PERIOD) + residue;
    if (z >= t) return z;
    else return z + ROBOT_PERIOD;
  };

  vector<vector<int64_t>> dp(1<<(r-1), vector<int64_t>(n, INF));
  // dp[mask][i] = shortest amount of time to be at a[i] and
  // have all the robots in the set represented by mask placed
  for (int i = 0; i < r-1; i++) {
    for (int j = 0; j < n; j++) {
      dp[1<<i][j] = get_next_time(i, j, dist(0, a[j]));
    }
  }
  for (int mask = 1; mask < (1<<(r-1)); mask++) {
    for (int i = 0; i < n; i++) {
      for (int j = 0; j < n; j++) {
        for (int k = 0; k < r-1; k++) {
          if (mask & (1<<k)) continue;
          chmin(
            dp[mask|1<<k][j],
            get_next_time(k, j, dp[mask][i] + dist(a[i], a[j]))
          );
        }
      }
    }
  }
  int64_t ans = INF;
  for (int i = 0; i < n; i++) {
    chmin(ans, dp[(1<<(r-1))-1][i]);
  }
  cout << ans << '\n';
}
```

## Subtask 3

处理这一部分的一种方法是将 $\Large\frac1K$ 的顺时针速度应用于问题中的所有内容，这样机器人就不会移动。然后激活点以 $\Large\frac1K$ 的速度顺时针移动，我们可以以 $\Large\frac{K-1}{K}$ 逆时针或 $\Large\frac{K+1}{K}$ 顺时针的速度移动。现在的关键观察结果是，以前我们要去一个激活点，等待激活下一个机器人，而现在我们应该做的是去机器人的位置，等待下一个激活点通过。（注意，$K≥1$ 很重要，否则我们将始终顺时针移动，无法选择在机器人的位置等待。）

设 $dp[S][i]$ 表示使S中的所有机器人被激活并处于机器人i的位置的最短时间。从状态 $(S,i)$，我们选择下一个要激活的机器人 $j$，并尽可能快地从机器人 $i$ 的位置走到机器人 $j$ 的位置（记住，我们以逆时针和顺时针不同的速度走）。然后我们找到下一个激活点经过的时间。这可以通过对激活点进行二进制搜索来完成。

时间复杂度为 $O(N\log N+2^RR^2\log N)$，用于对初始激活点进行排序，然后将转换次数乘以二进制搜索步骤的 $\log N$ 因子。

```C++
#include <bits/stdc++.h>
using namespace std;

const int64_t INF = numeric_limits<int64_t>::max();

void chmin(int64_t& x, int64_t y) {
  x = min(x, y);
}

int64_t ceil(int64_t x, int64_t y) {
  return (x + y - 1) / y;
}

int main () {
  ios_base::sync_with_stdio(0); cin.tie(0);
  int l, r, n, k;
  cin >> l >> r >> n >> k;
  vector<int> a(n);
  for (int& x: a) cin >> x;
  sort(a.begin(), a.end());

  auto dist = [&] (int x, int y) {
    int cw_dist = (x - y + l) % l;
    int64_t ans = ceil(1LL*k*cw_dist, k+1);
    if (k > 1) chmin(ans, ceil(1LL*k*(l-cw_dist), k-1));
    return ans;
  };
  vector<int> diff_to_dist(r);
  for (int i = 0; i < r; i++) diff_to_dist[i] = dist(0, (l/r)*i);
  auto get_next_time = [&] (int i, int64_t t) {
    // given the ith robot after the initial robot, find the next time >= t
    // when it lines up with some activation point

    // robot is at position (l/r) * (i+1) + t/k on the circle, we are looking for the next activation point after that
    int residue = ((l/r) * (i+1) + ceil(t, k)) % l;
    auto it = lower_bound(a.begin(), a.end(), residue);
    int dist_to_next = (it == a.end() ? l + a[0] : *it) - residue;
    return 1LL * k * (dist_to_next + ceil(t, k));
  };

  vector<vector<int64_t>> dp(1<<(r-1), vector<int64_t>(r-1, INF));
  // dp[mask][i] = shortest amount of time to have robots in the set represented by mask placed
  // and be aligned with the ith robot after the original
  for (int i = 0; i < r-1; i++) {
    dp[1<<i][i] = get_next_time(i, dist(0, (l/r)*(i+1)));
  }

  for (int mask = 0; mask < (1<<(r-1)); mask++) {
    for (int i = 0; i < r-1; i++) {
      if (!(mask & (1<<i))) continue;
      for (int j = 0; j < r-1; j++) {
        if (mask & (1<<j)) continue;
        chmin(
          dp[mask|1<<j][j],
          get_next_time(j, dp[mask][i] + diff_to_dist[(j-i+r)%r])
        );
      }
    }
  }
  cout << *min_element(dp.back().begin(), dp.back().end()) << '\n';
}
```

请注意，此实现预先计算阵列 $\tt diff\_to\_list$ 中机器人位置之间的移动时间，这是相对于执行每个转换的计算而言相当显著的常数因子改进。

## 完整解决方案

我们只需要对子任务 $3$ 的解决方案进行一点改进。对于给定的状态 $(S,i)$，达到该状态的时间是从过渡到该状态的最小时间。对于每个过渡，我们必须计算一个时间，然后进行二进制搜索，将其增加到下一个激活点到达的时间。相反，我们可以重新排序这些步骤：在没有等待下一个激活点的步骤的情况下找到最短时间，然后只执行一次二进制搜索步骤来等待下一激活点。时间复杂度为 $O(N\log N+2^RR(R+\log N))$。

为了便于说明，我们将仅显示与子任务 $3$ 解决方案（即主循环）相比的差异：

```C++
...
  for (int mask = 0; mask < (1<<(r-1)); mask++) {
    for (int i = 0; i < r-1; i++) {
      if (!(mask & (1<<i))) continue;
      dp[mask][i] = get_next_time(i, dp[mask][i]);
      for (int j = 0; j < r-1; j++) {
        if (mask & (1<<j)) continue;
        chmin(
          dp[mask|1<<j][j],
          dp[mask][i] + diff_to_dist[(j-i+r)%r]
        );
      }
    }
  }
...
```

## 总体时间复杂度

尝试在 $O(N\log N+(N+2^R)R)$ 时间复杂度内解决这个问题。
