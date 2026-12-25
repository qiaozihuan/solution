该题解使用 ChatGPT 生成，已经通过测试数据评测验证

# 题意简述

有一串长度为 $M$ 的密码，字符互不相同。给定 $N$ 次猜测的颜色提示，每次恰好有 $k$ 个黄色位置，其余都是灰色。黄色表示猜中的字符放错了位置，灰色表示字符不在密码中。每次猜测都必须符合之前的提示。求一种猜测序列及相应的密码，或报告不存在方案。按官方样例和评测器的输入约定，$N$ 表示猜测次数，$M$ 表示密码长度。

# 思路

先看每次猜测中的黄色字符。第一轮得到提示后，就知道其中的 $k$ 个黄色字符一定在密码里。后面的猜测都必须带上它们。由于每轮都刚好有 $k$ 个黄格，所有轮次的黄格都填这同一组字符。一个黄色字符在某列出现后，就知道它不可能位于密码的这一列，因此不能再把它放到同列的下一轮猜测里。我们也不能在密码的这一列放它，否则对应的提示会变成绿色。

把真实密码当作第 $N+1$ 行，先解决这组黄色字符应填在哪些位置。猜测行的位置由输入给定，密码行还需要选 $k$ 个位置。如果原来某列已有 $d_j$ 个黄格，填写后该列最多容纳 $k$ 个黄格，每个字符各出现一次。因此原来不能有 $d_j>k$，而密码行的 $k$ 个位置应从 $d_j<k$ 的列中选。只要这样的列足够，任选 $k$ 列都能完成后续构造。

把行和列作为二分图两侧的点，每个待填黄色字符的位置对应一条边。同一个字符在每行必须恰好出现一次，同列至多出现一次，所以分给它的边要组成一个覆盖全部行的匹配。此时每个行点的度数都是 $k$，列点度数至多为 $k$。若 $k=0$，没有边需要分配。否则用总边数比较两侧的度数之和，可知行数至多为 $M$。补入虚行，让两侧都有 $M$ 个点，再给度数不足的列点连上虚行。列点总共缺的度数恰好等于虚行数乘以 $k$，所以可以依次填满每个虚行。虚行只用来辅助求匹配，允许它和同一列之间有重边。

现在所有点的度数都是 $k$。只要当前公共度数 $r$ 为正，任选一个行点集合 $S$，从它出发的 $r|S|$ 条边全部连向邻居集合 $T$。由于 $T$ 至多接收 $r|T|$ 条边，有 $|T|\ge |S|$，由 Hall 定理存在完美匹配。删去这份匹配后，每个点的度数都减一，还可以继续求下一份。这样求出 $k$ 份匹配，各分配一种黄色字符，答案中只记录真实的猜测行和密码行。任意两个真实格只要在同一列，所属的匹配就不同。

最后处理字符表大小 $\Sigma$。灰色字符不能出现在密码中，也不能在之后的猜测里重用。同一次猜测的字符也要互异，所以 $N(M-k)$ 个灰格都需要不同的字符。再加上密码的 $M$ 个字符，至少需要 $M+N(M-k)$ 种字符。若有这么多字符，就能给全部未填的位置各分配一种新字符。于是每轮猜测都有此前确认的黄色字符，遵守它们已知的位置限制，也没有重用被排除的灰色字符。

# 复杂度分析

补成正则图后有 $2M$ 个点和 $Mk$ 条边。用 Hopcroft–Karp 算法求 $k$ 次完美匹配，重边用计数保存。总时间复杂度为 $O(NM+M^2+Mk^2\sqrt M)$，空间复杂度为 $O(NM+M^2)$。

# 参考代码

二分图建模可与 NCPC 2024 [官方题包中的参考实现](https://nordic.icpc.io/ncpc2024/) 对照。这里补入虚行，使每轮都可以直接找完美匹配。

```cpp
#include <bits/stdc++.h>
using namespace std;

struct Matcher {
    int m, limit;
    vector<vector<int>> cnt, adj;
    vector<int> left, right, dis, it;

    explicit Matcher(vector<vector<int>> edges)
        : m(edges.size()), cnt(move(edges)), adj(m), left(m), right(m), dis(m), it(m) {
        for (int i = 0; i < m; ++i)
            for (int j = 0; j < m; ++j)
                if (cnt[i][j]) adj[i].push_back(j);
    }

    bool bfs() {
        fill(dis.begin(), dis.end(), -1);
        queue<int> q;
        for (int i = 0; i < m; ++i) {
            if (left[i] == -1) {
                dis[i] = 0;
                q.push(i);
            }
        }
        limit = m + 1;
        while (!q.empty()) {
            int i = q.front();
            q.pop();
            if (dis[i] >= limit) continue;
            for (int j : adj[i]) {
                if (!cnt[i][j]) continue;
                int v = right[j];
                if (v == -1) {
                    limit = dis[i] + 1;
                } else if (dis[v] == -1 && dis[i] + 1 < limit) {
                    dis[v] = dis[i] + 1;
                    q.push(v);
                }
            }
        }
        return limit <= m;
    }

    // 沿最短增广路重排匹配，失败的行本轮不再进入。
    bool dfs(int i) {
        for (int& p = it[i]; p < static_cast<int>(adj[i].size()); ++p) {
            int j = adj[i][p], v = right[j];
            if (!cnt[i][j]) continue;
            if (v == -1) {
                if (dis[i] + 1 != limit) continue;
            } else if (dis[v] != dis[i] + 1 || !dfs(v)) {
                continue;
            }
            left[i] = j;
            right[j] = i;
            return true;
        }
        dis[i] = -1;
        return false;
    }

    const vector<int>& perfect() {
        fill(left.begin(), left.end(), -1);
        fill(right.begin(), right.end(), -1);
        while (bfs()) {
            fill(it.begin(), it.end(), 0);
            for (int i = 0; i < m; ++i)
                if (left[i] == -1) dfs(i);
        }
        return left;
    }
};

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n, m, sigma;
    cin >> n >> m;
    vector<string> colours(n);
    vector<int> deg(m);
    for (string& row : colours) {
        cin >> row;
        for (int j = 0; j < m; ++j)
            if (row[j] == 'Y') ++deg[j];
    }
    cin >> sigma;
    int k = count(colours[0].begin(), colours[0].end(), 'Y');
    vector<int> pos;
    for (int j = 0; j < m; ++j)
        if (deg[j] < k) pos.push_back(j);
    if (m + n * (m - k) > sigma || static_cast<int>(pos.size()) < k ||
        *max_element(deg.begin(), deg.end()) > k) {
        cout << "Bugged!\n";
        return 0;
    }

    vector<vector<int>> ans(n + 1, vector<int>(m));
    if (k > 0) {
        vector<vector<int>> edges(m, vector<int>(m));
        for (int i = 0; i < n; ++i)
            for (int j = 0; j < m; ++j)
                edges[i][j] = (colours[i][j] == 'Y');
        for (int t = 0; t < k; ++t) {
            int j = pos[t];
            edges[n][j] = 1;
            ++deg[j];
        }
        // 顺次填补列的缺度，每个虚行恰好放 k 条边。
        int row = n + 1, used = 0;
        for (int j = 0; j < m; ++j) {
            for (int d = deg[j]; d < k; ++d) {
                ++edges[row][j];
                if (++used == k) {
                    ++row;
                    used = 0;
                }
            }
        }

        Matcher mat(move(edges));
        for (int c = 1; c <= k; ++c) {
            const auto& match = mat.perfect();
            for (int i = 0; i < m; ++i) {
                int j = match[i];
                --mat.cnt[i][j];
                if (i <= n) ans[i][j] = c;
            }
        }
    }

    int id = k;
    for (auto& row : ans) {
        for (int j = 0; j < m; ++j) {
            if (!row[j]) row[j] = ++id;
            cout << row[j] << (j + 1 == m ? '\n' : ' ');
        }
    }
    return 0;
}
```
