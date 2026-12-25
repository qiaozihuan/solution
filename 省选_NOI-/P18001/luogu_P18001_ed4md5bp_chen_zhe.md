该题解使用 ChatGPT 生成，已经通过测试数据评测验证。

# 题意简述

给出 $n$ 个正整数。选出尽量多的数，使所选的任意两个不同位置上的数之和都不为质数。

# 思路

把相加得到质数的两个位置连边。这样，留下的数必须组成独立集，而且删去的数必须覆盖所有边。直接找这张图的最大独立集比较困难，但连边由数值的奇偶性决定，可以先把图化成二分图。

两个同奇偶性的正整数相加得到偶数，只有 $1+1=2$ 能得到质数。几个值为 $1$ 的点中最多能留下一个，而且无论选哪一个，它与其他数的冲突都相同。于是建图时遇到第一个 $1$ 就保留，跳过后面的 $1$。原图的任意独立集若含一个 $1$，都可以把它换成这个代表，大小保持不变。删完以后，每条边都一端为奇数、一端为偶数。

现在考虑至少要删多少个点。每条边至少要删去一个端点，所以要找的是最小点覆盖。由 König 定理，二分图最小点覆盖的大小等于最大匹配大小。用埃氏筛预处理可能出现的和，再检查每对奇数与偶数是否应该连边。用去重后的点数减去匹配大小，就能得到最多可留下的数量。

求匹配时使用 Hopcroft–Karp 算法。从所有尚未匹配的奇数点一起进行 BFS。走到一个已匹配的偶数点时，沿它的匹配边回到奇数侧，进入下一层。将第一个能连到未匹配偶数点的层记为末层。接下来的 DFS 只沿分层前进，在末层接上未匹配的偶数点，每找到一条增广路就调整沿途的配对。当 BFS 找不到末层时，已经没有增广路，当前匹配就是最大匹配。

# 复杂度分析

令 $P$ 为输入中最大的数，$E$ 为建出的边数。埃氏筛筛到 $2P$，枚举数对建图至多检查 $O(n^2)$ 对。计入 Hopcroft–Karp 算法，时间复杂度为 $O(P\log\log(2P+2)+n^2+E\sqrt n)$，空间复杂度为 $O(P+n+E)$。

# 参考代码

```cpp
#include <algorithm>
#include <iostream>
#include <queue>
#include <vector>
using namespace std;

class Matching {
    const vector<vector<int>>& g;
    vector<int> left, right, dis, cur;
    int last;

    // dis 记录奇数侧的层数，last 是最短增广路上最后一个奇数点的层数。
    bool bfs() {
        queue<int> q;
        fill(dis.begin(), dis.end(), -1);
        for (int u = 0; u < static_cast<int>(left.size()); ++u) {
            if (left[u] == -1) {
                dis[u] = 0;
                q.push(u);
            }
        }
        last = static_cast<int>(left.size());
        while (!q.empty()) {
            int u = q.front();
            q.pop();
            if (dis[u] >= last) {
                continue;
            }
            for (int v : g[u]) {
                int w = right[v];
                if (w == -1) {
                    last = dis[u];
                } else if (dis[w] == -1) {
                    dis[w] = dis[u] + 1;
                    q.push(w);
                }
            }
        }
        return last < static_cast<int>(left.size());
    }

    bool dfs(int u) {
        for (int& i = cur[u]; i < static_cast<int>(g[u].size()); ++i) {
            int v = g[u][i];
            int w = right[v];
            if (w == -1 ? dis[u] == last
                        : dis[u] < last && dis[w] == dis[u] + 1 && dfs(w)) {
                left[u] = v;
                right[v] = u;
                return true;
            }
        }
        dis[u] = -1;
        return false;
    }

public:
    Matching(const vector<vector<int>>& g, int m)
        : g(g), left(g.size(), -1), right(m, -1), dis(g.size()), cur(g.size()) {}

    int solve() {
        int ans = 0;
        while (bfs()) {
            fill(cur.begin(), cur.end(), 0);
            for (int u = 0; u < static_cast<int>(left.size()); ++u) {
                if (left[u] == -1 && dfs(u)) {
                    ++ans;
                }
            }
        }
        return ans;
    }
};

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;
    vector<int> odd, even;
    bool one = false;
    int pmax = 0;
    for (int i = 0; i < n; ++i) {
        int p;
        cin >> p;
        pmax = max(pmax, p);
        if (p == 1) {
            if (one) {
                continue;
            }
            one = true;
        }
        (p % 2 == 1 ? odd : even).push_back(p);
    }

    int lim = 2 * pmax;
    vector<bool> prime(lim + 1, true);
    prime[0] = prime[1] = false;
    for (int i = 2; i * i <= lim; ++i) {
        if (prime[i]) {
            for (int j = i * i; j <= lim; j += i) {
                prime[j] = false;
            }
        }
    }

    vector<vector<int>> g(odd.size());
    for (int i = 0; i < static_cast<int>(odd.size()); ++i) {
        for (int j = 0; j < static_cast<int>(even.size()); ++j) {
            if (prime[odd[i] + even[j]]) {
                g[i].push_back(j);
            }
        }
    }
    int matched = Matching(g, static_cast<int>(even.size())).solve();
    cout << odd.size() + even.size() - matched << '\n';
    return 0;
}
```
