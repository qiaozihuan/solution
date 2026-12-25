可能有点类似 CF 交互题（？

首先考虑 A 性质。模拟一下走的过程，大概是这样 $[1,d],[d+1,2d],[2d+1,3d]\cdots$。可以发现，我们不管向左走还是向右走，也只能询问形如 $[(k-1)d+1,kd]$ 的区间。

因此，若 $d\ne 1$，我们只能够查询一些连续的长度为 $d$ 的区间。这样的信息是无法复合出单个点的信息的。我们只能知道答案在某个区间里面。

若 $d=1$，最坏情况下，我们需要走 $n-1$ 格才能知道答案。

至此获得高达 5 分。（笑

考虑更多走法的情况。从 $1$ 开始，你可以发现，走了 $p$ 步之后，即可获得这一个区间的信息，由于我们一开始有 $[1,n]$ 的信息，所以可以推出得到 $[p+1,n]$ 的信息。现在我们就可以根据回答处理左边或者右边。你可以发现实际上，左边的问题和右边的问题都是一个新的 $[1,n]$ 的问题。首先右边的问题转化成目前在 $p+1$，在 $[p+1,n]$ 里有答案，将所有坐标减 $p$ 后，变为 $[1,n-p]$ 的原问题。然后对于右边，目前在 $p+1$，在 $[1,p]$ 有答案。你把位置看作在 $p$，然后操作变换后，向左走即为获得 $(p-d,p]$ 的信息，向右走即为获得 $(p,p+d]$ 的信息。区间左右翻转之后，变为 $[1,p]$ 的原问题。

因此设状态 $f_{i}$ 为一开始在 $1$，答案在 $[1,i]$ 中，得到答案所需要的最小代价。

能够向右走 $a_{i}$ 步，这样花费是 $b_{i}$，得到两个子问题，由于放答案的人非常邪恶，所以要答案在两边的处理代价的最大值。

$$
\begin{aligned}
f_{i}=\min_{j}\{\max(f_{i-a_{j},f_{a_{j}}})+b_{j}\} \quad a_{j} < i
\end{aligned}
$$

但是你考虑一点，在子问题中，可能出现一个问题，就是未考虑到 $a_{j}>i$ 的情况（$a_{j}=i$ 的查询没有收益） 。所有的 $a_{j}$ 它们能拿来干嘛呢？它们可以互相复合左右走，最终得到一些有用的信息，在这个过程中，$a_{j}<i$ 同样可以参与。若最终到了位置 $p$，则我们可以知道 $[1,p-1]$ 的信息。如果我们能够准确的算出到达 $1\sim \min(n,\max\{a_{i}\})$ 每个位置的最小代价，即可通过类似的上述转移方程来刻画 $a_{j}>i$ 的作用。

类似同余最短路去做。

现在问题变成了，在数轴上，给定一些 $a_{i},b_{i}$，一开始在点 $1$，每次向左或向右走 $a_{i}$，花费 $b_{i}$，求到 $1\sim m$ 的最小代价，$m\ge a_{i}$。

由于 $a_{i} \le m$，所以一个终点在 $[1,m]$ 的路径均可以通过在点 $[-m,m]$ 中的路径刻画。原因是调整法，在每次快要超限的时候将后面的返回操作提前，由于终点在 $[1,m]$，因此这样的返回操作一定存在。

因此这个子问题我们可以在 $O(m^2 \log(m^2))$ 中做完。由于类似同余最短路，所以跑 SPFA 大概率没啥问题还会快点。

然后将 $a_{i}=i+1,b_{i}=dist_{i+1}$ 代入到刚才的方程中即可。容易发现，这些转移涵盖了上面的转移，因为在最短路的过程中，同样考虑了只走 $a_{i}$ 的情况。

代码：

```cpp
// 朝武芳乃天下第一Ciallo～(∠・ω< )⌒☆
#include <bits/stdc++.h>
#define int long long
#define upp(a, x, y) for (int a = x; a <= y; a++)
#define dww(a, x, y) for (int a = x; a >= y; a--)
#define pb emplace_back
#define x first
#define y second
#define PII pair<int, int>
using namespace std;
const int N = 1e3 + 10, INF = 0x3f3f3f3f3f3f3f3f, M = 1e3 + 10;
int f[N * 10], n, m, cid, base;
int a[N * 10], b[N * 10];
bool st[N * 10];
int dist[N * 2 + 100];
bool vis[N * 2 + 100];
vector<PII> e[N * 4 + 100];
void spfa() {
    queue<int> qq;
    qq.push(N + 1);
    memset(dist, 0x3f, sizeof dist);
    dist[N + 1] = 0;
    upp(i, -N, N) {
        e[i + N].clear();
        upp(j, 1, m) {
            if (i - a[j] > -N) e[i + N].pb((PII){i - a[j] + N, b[j]});
            if (i + a[j] < N) e[i + N].pb((PII){i + a[j] + N, b[j]});
        }
    }
    while (qq.size()) {
        auto iter = qq.front();
        qq.pop();
        vis[iter] = 0;
        for (auto [j, w] : e[iter]) {
            if (dist[j] > dist[iter] + w) {
                dist[j] = dist[iter] + w;
                if (!vis[j]) {
                    vis[j] = 1;
                    qq.push(j);
                }
            }
        }
    }
}
int solvef(int u) {
    if (st[u]) return f[u];
    upp(i, 1, min(u - 1, (int)1000)) {
        f[u] = min(f[u], max(solvef(u - i), solvef(i)) + dist[i + N + 1]);
    }
    st[u] = 1;
    return f[u];
}
void solve() {
    cin >> n >> m;
    int minn = INF;
    upp(i, 1, m) cin >> a[i];
    upp(i, 1, m) cin >> b[i], minn = min(minn, b[i]);
    if (cid == 1) {
        if (a[1] != 1)
            cout << -1 << endl;
        else
            cout << minn * (n - 1) << endl;
        return;
    }
    spfa();
    memset(f, 0x3f, sizeof f);
    memset(st, 0, sizeof st);
    f[1] = 0;
    st[1] = 1;
    solvef(n);
    if (f[n] <= INF / 2)
        cout << f[n] << endl;
    else
        cout << -1 << endl;
}
signed main() {
    ios::sync_with_stdio(0);
    cin.tie(0), cout.tie(0);
    int tt;
    cin >> cid >> tt;
    while (tt--) solve();
    return 0;
}
```
