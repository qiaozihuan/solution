## 思路
首先我们可以发现题目要先求 $1$ 号点到 $n$ 号点最短路，那么这里直接用**最短路算法**不难实现，然后，我们可以发现题目要求长度不大于最短路长度 $k$ 的道路条数，因为 $k \le 50$ 非常小，那么我们就顺利成章的想到用**动态规划**并把 $k$ 作为一维状态，设 $f_{i, j}$ 表示 $1$ 到 $i$ 的最短路中，长度为 $d_i + j$ 的最短路个数，其中 $0 \le j \le k$，那么可以得到转移：
$$
f_{i, k} = f_{i, k} + \sum_{(j, i) \in E}f_{j, d_i + k - d_j - w_i}
$$
注意，此时状态转移是在**反图**中进行，原因是从转移不难得出当图中不存在权值为 0 的环时，**状态没有后效性**，所以可以进行**记忆化搜索**提高效率，这样也解决了什么时候有无穷种情况了，也就是搜索时**两次遇到同一个点等待更新**，我们只需要特判即可。

## 时间复杂度
$O(TNK)$

## Code

```cpp
#include <bits/stdc++.h>
#define x first
#define y second
using namespace std;
typedef pair<int, int> pii;
const int N = 2e5 + 10;
int e[N * 2], ne[N * 2], w[N * 2], h[N], h2[N], idx;
int n, m, k, P;
int f[N][51], d[N];
bool st[N][51], flag;

void add(int h[], int a, int b, int c)
{
    e[idx] = b, ne[idx] = h[a], w[idx] = c, h[a] = idx ++ ;
}

int dp(int u, int y)
{
	if (st[u][y]) 
    {
        flag = 0;
        return 0;
    }
    if (f[u][y] != -1) return f[u][y];
    st[u][y] = 1;
    f[u][y] = 0;
    for (int i = h2[u]; i != -1; i = ne[i])
    {
        int j = e[i];
        int v = d[u] + y - d[j] - w[i];
        if (v < 0 || v > k) continue;
        f[u][y] = (f[u][y] + dp(j, v)) % P;
    } 
    if (u == 1 && !y) f[u][y] = 1;
    st[u][y] = 0;
    return f[u][y];
}	

void dij()
{
	bool st1[N] = {};
    memset(d, 0x3f, sizeof d);
    d[1] = 0;
    priority_queue<pii, vector<pii>, greater<pii>> q;
    q.push({0, 1});
    while (q.size())
    {
        auto t = q.top();
        q.pop();
        if (st1[t.y]) continue;
        st1[t.y] = 1;
        for (int i = h[t.y]; i != -1; i = ne[i])
        {
            int j = e[i];
            if (d[j] > d[t.y] + w[i])
            {
                d[j] = d[t.y] + w[i];
                q.push({d[j], j});
            }
        }
    }
}

int main()
{
    //freopen("1.txt", "r", stdin);
    int t;
    cin >> t;
    while (t -- )
    {
        flag = 1;
        cin >> n >> m >> k >> P;
        idx = 0;
        memset(h, -1, sizeof h);
        memset(h2, -1, sizeof h2);
        memset(st, 0, sizeof st);
        while (m -- )
        {
            int a, b, c;
            cin >> a >> b >> c;
			add(h, a, b, c), add(h2, b, a, c);																														
        }
        dij();
        memset(f, -1, sizeof f);
        int ans = 0;
        for (int i = 0; i <= k; i ++ ) ans = (ans + dp(n, i)) % P;
        if (flag) cout << ans << endl;
        else cout << -1 << endl;
    }
    return 0;
}
```
