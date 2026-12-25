> 原作者：Avnith Vijayram，由 GPT-5.4 Thinking 翻译

为方便起见，下文用 `PBT` 表示 perfect binary tree（满二叉树）。

把整棵树以节点 $1$ 为根。先只考虑这样一种计数方式：构造出若干棵 $PBT$ 组成的森林，并且每棵 $PBT$ 的根，都是这棵 $PBT$ 中在原树里距离节点 $1$ 最近的点。由于所有 $PBT$ 的朝向都相同，所以要构造更大的 $PBT$，就需要在根处把两个更小的 $PBT$ 合并起来。这启发我们设计如下 DP。

- $dp[x][h]$：从节点 $x$ 的子树中删去若干边后，得到一棵以 $x$ 为根、高度为 $h$（$0 \le h \le \log_2 N$）的 $PBT$ 的方案数。
- $ans[x]$：节点 $x$ 的子树的答案。

在节点 $x$ 处，我们既可以新建一棵高度为 $0$ 的 $PBT$，也可以从 $x$ 的两个儿子处各取一棵高度为 $h-1$ 的 $PBT$ 合并。对于所有没有被用于构造 $x$ 处这棵 $PBT$ 的儿子 $c$，我们都要乘上这些子树各自的 $ans[c]$ 之积。于是得到如下递推式。

$$
dp[x][0] \leftarrow \prod_{c \in C} ans[c]
$$

$$
dp[x][h] \leftarrow \sum_{c_1, c_2 \in C} \left( dp[c_1][h-1] \cdot dp[c_2][h-1] \cdot \prod_{c \in C \setminus \{c_1, c_2\}} ans[c] \right)
$$

这里，$C$ 表示节点 $x$ 的儿子集合，第二个求和是对节点 $x$ 的所有无序儿子对 $c_1, c_2$ 进行的。节点 $x$ 处的答案可写为

$$
ans[x] \leftarrow \sum_h dp[x][h]
$$

现在，我们需要把上面的做法推广到这样一种情况：$PBT$ 的根并不是其中距离节点 $1$ 最近的点。设有一棵高度为 $h$、根为节点 $r$ 的 $PBT$，但距离节点 $1$ 最近的点是某个满足 $s \ne r$ 的节点。记

$$
r = x_0, x_1, \ldots, x_{d-1}, x_d = s
$$

为从节点 $r$ 到节点 $s$ 的路径，其中 $d$ 是节点 $r$ 与节点 $s$ 之间的距离。相对于以节点 $1$ 为根的原树，我们可以观察到如下结构。

- 节点 $x_0 = r$ 有一个儿子，是一棵高度为 $h-1$ 的 $PBT$。
- 对于每个 $1 \le i < d$，节点 $x_i$ 有两个儿子：$x_{i-1}$ 和一棵高度为 $h-i-1$ 的 $PBT$。
- 节点 $x_d = s$ 有一个儿子 $x_{d-1}$。另外，如果 $d \ne h$，那么 $x_d$ 还会有两棵高度为 $h-d-1$ 的 $PBT$ 作为儿子。

这启发我们定义如下 DP。

- $pd[x][h]$：从节点 $x$ 的子树中删去若干边后，若再在节点 $x$ 上接上一棵高度为 $h$ 的 $PBT$，整棵树就会变成一棵 $PBT$ 的方案数。

关于 $PBT$ 结构的这些观察，现在可以直接翻译成转移式：

$$
pd[x][h-1] \leftarrow \sum_{c_1 \in C} \left( dp[c_1][h-1] \cdot \prod_{c \in C \setminus \{c_1\}} ans[c] \right)
$$

$$
pd[x][h-1] \leftarrow \sum_{c_1, c_2 \in C} \left( pd[c_1][h] \cdot dp[c_2][h-1] \cdot \prod_{c \in C \setminus \{c_1, c_2\}} ans[c] \right)
$$

$$
ans[x] \leftarrow \sum_{c_1 \in C} \left( pd[c_1][0] \cdot \prod_{c \in C \setminus \{c_1\}} ans[c] \right)
$$

$$
ans[x] \leftarrow \sum_{c_1, c_2, c_3 \in C} \left( pd[c_1][h] \cdot dp[c_2][h-1] \cdot dp[c_3][h-1] \cdot \prod_{c \in C \setminus \{c_1, c_2, c_3\}} ans[c] \right)
$$

注意，在最后一个转移中，$c_2$ 和 $c_3$ 是不可区分的，因此它们的顺序无关紧要；但其他儿子都是可区分的。为了高效计算这些和，对于每个节点 $x$，我们可以定义如下表。

- $sums[h][i][j]$：把节点 $x$ 的所有儿子划分成大小分别为 $i$、$j$ 和 $|C|-i-j$ 的三组时，对所有划分方案，把下面这些贡献的乘积求和得到的值：
  - 第一组中每个儿子 $c$ 贡献 $dp[c][h-1]$；
  - 第二组中每个儿子 $c$ 贡献 $pd[c][h]$；
  - 第三组中每个儿子 $c$ 贡献 $ans[c]$。

我们可以用 DP 在 $0 \le i \le 2$、$0 \le j \le 1$ 的范围内，通过一次处理一个儿子的方式来计算这张表。我们在转移中所需要的所有求和，都可以在这张表中的某个位置找到。

由于每个节点上计算 DP 的复杂度是 $O(|C| \log N)$，所以总时间复杂度为 $O(N \log N)$。

## 代码

```cpp
#include <bits/stdc++.h>
using namespace std;

using ll = long long;
template<class T> using V = vector<T>;
const ll M = 1e9+7;
const int LGN = 17;

void solve() {
    int n; cin >> n;
    V<V<int>> adj(n);
    for (int i = 0; i < n-1; i++) {
        int u, v; cin >> u >> v; u--; v--;
        adj[u].push_back(v);
        adj[v].push_back(u);
    }

    V<ll> ans(n, 0);
    V<V<ll>> dp(LGN, V<ll>(n, 0)), pd(LGN, V<ll>(n, 0));

    auto dfs = [&](auto&& dfs, int x, int p) -> void {
        ll sums[LGN][3][2];
        memset(sums, 0, sizeof(sums));
        for (int i = 0; i < LGN; i++) sums[i][0][0] = 1;

        for (auto y : adj[x]) {
            if (y == p) continue;
            dfs(dfs, y, x);

            for (int i = 0; i < LGN; i++) {
                for (int j = 2; j >= 0; j--) {
                    for (int k = 1; k >= 0; k--) {
                        if (j < 2) {
                            sums[i][j+1][k] += (i > 0 ? dp[i-1][y] : 0LL) * sums[i][j][k] % M;
                            sums[i][j+1][k] %= M;
                        }                        
                        if (k < 1) {
                            sums[i][j][k+1] += pd[i][y] * sums[i][j][k] % M;
                            sums[i][j][k+1] %= M;
                        }
                        sums[i][j][k] *= ans[y];
                        sums[i][j][k] %= M;
                    }
                }
            }
        }

        dp[0][x] += sums[0][0][0];
        for (int i = 0; i < LGN; i++) {
            if (i < LGN-1) dp[i+1][x] += sums[i+1][2][0];

            if (i < LGN-1) pd[i][x] += sums[i+1][1][0];
            if (i > 0) pd[i-1][x] += sums[i][1][1];

            ans[x] += dp[i][x];
            if (i == 0) ans[x] += sums[i][0][1];
            else ans[x] += sums[i][2][1];
        }
        for (int i = 0; i < LGN; i++) {
            dp[i][x] %= M;
            pd[i][x] %= M; 
        }
        ans[x] %= M;
    };

    dfs(dfs, 0, -1);
    cout << ans[0] << endl;
}

signed main() {
    ios_base::sync_with_stdio(false);
    cin.tie(nullptr);

    int t; cin >> t;
    while (t--) solve();
}
```
