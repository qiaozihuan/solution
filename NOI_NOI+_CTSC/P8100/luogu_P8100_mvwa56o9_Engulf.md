若 $i < j, |a_i - a_j| \neq 1$，则 $a_i$ 和 $a_j$ 的相对位置确定了，不可能交换 $a_i$ 与 $a_j$，也就是 $i$ 必须在 $j$ 左侧。

现在题目归约为，给出若干条诸如“$i$ 必须在 $j$ 的左侧”的限制，其他点的位置随意排布，求有多少种排列的方案。

若将每条限制 $(i, j)$ 放到图上，连一条 $i \to j$ 的有向边，会构成一个 DAG，这个 DAG 的拓扑序数量就是答案。

但一般 DAG 拓扑序计数是 NP-hard 问题，这题的数据范围却是 $n \le 5000$，需要多项式复杂度算法。

挖掘一下 DAG 的性质，回忆我们的连边条件是：若 $i < j, |a_i - a_j| \neq 1$，则连边 $i \to j$。

绝对值之差为 $1$ 的两个数奇偶性不同，也就是奇偶性相同的数必定连边，所以整个 DAG 实际上是由一条奇链，一条偶链，两条链之间相互连边组成的。

DAG 的结构很好，可以直接 dp 去计数方案。

设 $f_{i, j}$ 表示走到奇链的第 $i$ 个点，偶链的第 $j$ 个点的拓扑序数量。两种转移（下文中，直接以下标代表对应点的编号）：
- 设 $u$ 是 $i + 1$ 所有入边的起始节点（即找到所有 $u \to i + 1$ 的边），能走 $i + 1$ 当且仅当 $\forall u$，$u$ 在奇链上，或者 $u \le j$。满足条件就 $f_{i + 1, j} \leftarrow f_{i + 1, j} + f_{i, j}$。
- 设 $u$ 是 $j + 1$ 所有入边的起始节点（即找到所有 $u \to j + 1$ 的边），能走 $j + 1$ 当且仅当 $\forall u$，$u$ 在偶链上，或者 $u \le i$。满足条件就 $f_{i, j + 1} \leftarrow f_{i, j + 1} + f_{i, j}$。

边数是 $\mathcal{O}(n^2)$ 的，每次暴力遍历所有入边复杂度会爆炸到 $\mathcal{O}(n^4)$，而其实只需要预处理另一条链指过来的最大点即可做到 $\Theta(n^2)$。

:::success[实现]
```cpp line-numbers
#include <bits/stdc++.h>

using namespace std;

using ll = long long;
using pii = pair<int, int>;

#ifdef ONLINE_JUDGE
#define debug(...) 0
#else
#define debug(...) fprintf(stderr, __VA_ARGS__), fflush(stderr)
#endif

constexpr int N = 5005, mod = 1e9 + 7;

int n;
int a[N];

vector<int> g[N];

int f[N][N];

int mx[N];

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    int tt; cin >> tt;
    while (tt--) {
        cin >> n;
        vector<int> odd, even;
        odd.emplace_back(0), even.emplace_back(0);
        for (int i = 1; i <= n; i++) {
            cin >> a[i];
            if (a[i] & 1) odd.emplace_back(i);
            else even.emplace_back(i);
        }

        for (int i = 1; i <= n; i++)
            for (int j = i + 1; j <= n; j++)
                if (abs(a[i] - a[j]) >= 2 || abs(a[i] - a[j]) == 0) {
                    g[j].emplace_back(i);
                    if (a[i] + a[j] & 1)
                        mx[j] = max(mx[j], i);
                }
        f[0][0] = 1;
        for (int i = 0; i < odd.size(); i++)
            for (int j = 0; j < even.size(); j++) {
                if (i + 1 < odd.size() && mx[odd[i + 1]] <= even[j])
                    f[i + 1][j] = (f[i + 1][j] + f[i][j]) % mod;
                if (j + 1 < even.size() && mx[even[j + 1]] <= odd[i])
                    f[i][j + 1] = (f[i][j + 1] + f[i][j]) % mod;
            }

        cout << f[odd.size() - 1][even.size() - 1] << "\n";

        for (int i = 1; i <= n; i++) {
            g[i].clear();
            mx[i] = 0;
        }
        for (int i = 0; i < odd.size(); i++)
            for (int j = 0; j < even.size(); j++)
                f[i][j] = 0;
    }
    return 0;
}
```
:::

启示：注意力很重要，观察性质很重要。
