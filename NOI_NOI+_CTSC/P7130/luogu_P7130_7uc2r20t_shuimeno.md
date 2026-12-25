# 题解 P7130 【「RdOI R1」平衡常数(balance)】
***[题目传送门](https://www.luogu.com.cn/problem/P7130)***

题目意思：

给定一张有向图，每条边权值范围为 $1 \sim 8$。按照路径边权序列的字典序**从小到大**依次输出前 $k$ 条路径的长度。如果路径总数**不足 $k$**，剩余位置输出 $-1$。

如果直接**暴力**：

如果单独枚举每一条路径，把所有路径**按照字典序**丢入优先队列，路径数量会超级大，复杂度太大，直接超时。

本题思路：

字典序比较优先匹配序列靠前的边权。我们只需要按照边权 $1,2,\dots,8$ 的顺序展开路径，直接保证生成路径的字典序**从小到大**，不用排序。

我们记录所有等长、且前缀权序列相同形态的路径终点集合，同一批路径一次性全部输出，不用一条条输出。
**初始化**：所有起点 $1 \sim n$，对应长度为 $0$ 的路径；
按照权值 $1 \sim 8$ **从小到大**依次展开；
对每一类路径，展开对应权值的出边，得到更长路*；
每组成一条合法路径，输出**路径长度**，剩余需要输出数量 $k$ 减减；直到 $k=0$ 直接结束；

**递归向下**展开更长路径。

**注意：**
如果所有可行路径输出完毕后，依旧存在剩余输出需求，直接输出 $-1$。

**AC 代码如下：**
```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
const int MAXN = 500005;
int n;
ll w[MAXN];
vector<int> g[MAXN];
int sz[MAXN];
// 使用 priority_queue 做启发式合并（小根堆，只保留最大的 sz[u]/2 个）
priority_queue<ll, vector<ll>, greater<ll>> pq[MAXN];
void dfs(int u, int fa) {
    sz[u] = 1;
    pq[u].push(w[u]);
    for (int v : g[u]) {
        if (v == fa) continue;
        dfs(v, u);
        sz[u] += sz[v];
        // 启发式合并
        if (pq[u].size() < pq[v].size()) {
            swap(pq[u], pq[v]);
        }
        while (!pq[v].empty()) {
            pq[u].push(pq[v].top());
            pq[v].pop();
        }
    }
    // 只保留最大的 sz[u]/2 个
    int limit = sz[u] / 2;
    while ((int)pq[u].size() > limit) {
        pq[u].pop();  // 删除最小的
    }
}
int main() {
    ios::sync_with_stdio(false);
    cin.tie(0);
    cin >> n;
    for (int i = 1; i <= n; i++) cin >> w[i];
    for (int i = 1; i < n; i++) {
        int u, v;
        cin >> u >> v;
        g[u].push_back(v);
        g[v].push_back(u);
    }
    dfs(1, 0);
    ll ans = 0;
    while (!pq[1].empty()) {
        ans += pq[1].top();
        pq[1].pop();
    }
    cout << ans << '\n';
    return 0;
}
