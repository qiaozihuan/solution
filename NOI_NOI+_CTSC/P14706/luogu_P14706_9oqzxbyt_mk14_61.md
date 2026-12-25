## 思路

观察到最终答案路径一定是 $1$ 到 $v$ 的路径上分出若干链，一种可能的正解路径如下图（终点为 $5$）：

![](https://s41.ax1x.com/2026/03/02/pepSsZd.png)

为了方便我们设 $x$ 为当前幸福度，$dis_i$ 表示 $i$ 到根的路径长度，$a_1=1$。

观察到可以处理出 $v_i$ 表示子树内最近的茶馆距离，题意转化为在 $1$ 到 $v$ 的路径上选择若干点 $i$ 喝茶，喝茶后幸福感为 $k - v_i$ 并消耗 $2v_i$ 的代价，注意条件为 $x \ge v_i$。

然后我就拿着这个东西推了一场的贪心……

事实贪心不了就考虑 DP，设，$f_i$ 表示从 $1$ 到 $i$ 并选择 $i$ 喝茶的最小代价，$ans_i$ 表示答案，枚举上一次喝茶的位置 $j$，有递推式：

$$
f_i = \min f_j+ dis_i - dis_j + 2v_i\quad (k - v_j - dis_i + dis_j \ge v_i) \\
ans_i = \min f_j + dis_i - dis_j\quad (k - v_j - dis_i + dis_j \ge 0)
$$

将已知量堆到一边，有

$$
f_i = dis_i + 2v_i + f_j - dis_j \quad (k + dis_j - v_j \ge v_i + dis_i) \\
ans_i = dis_i + f_j - dis_j\quad (k + dis_j - v_j \ge dis_i)
$$

就是一个一维偏序求最小值问题，每次在树状数组的位置 $k + dis_i - v_i$ 存 $f_i - dis_i$ 即可。

注意到树状数组是不支持撤销的，而且查的是后缀，但因为每次只会撤销最后一次修改，所以我们可以记录修改产生的影响并反转序列存储即可。

## 代码

```cpp
#include <bits/stdc++.h>
#define int long long
#define pii pair<int, int>
#define st first
#define nd second
using namespace std;
const int N = 3e5 + 7, INF = 1e13;
int n, k;
int f[N], ans[N], a[N];
int dis[N], c[N];
int lsh[N], cnt;
vector<pii> tr[N];
void dfs(int u, int fa) {
    if (a[u])
        c[u] = 0;
    else
        c[u] = INF;
    for (pii i : tr[u]) {
        int v = i.st, w = i.nd;
        if (v == fa)
            continue;
        dis[v] = dis[u] + w;
        dfs(v, u);
        c[u] = min(c[u], c[v] + w);
    }
    lsh[++ cnt] = k + dis[u] - c[u];
}
struct Bit {
    int tr[N];
    vector<vector<pii>> tmp;
    int lowbit(int x) {return x & -x;}
    void init() {
        for (int i = 1; i <= cnt; i ++)
            tr[i] = INF;
    }
    void update(int w, int x) {
        w = cnt - w + 1;//反转序列
        tmp.push_back({});
        for (int i = w; i <= cnt; i += lowbit(i)) {
            tmp.back().push_back({i, tr[i]});//记录影响
            tr[i] = min(tr[i], x);
        }
    }
    int query(int w) {
        w = cnt - w + 1;
        int res = INF;
        for (int i = w; i; i -= lowbit(i))
            res = min(res, tr[i]);
        return res;
    }
    void Delete() {
        for (pii i : tmp.back())
            tr[i.st] = i.nd;
        tmp.pop_back();
    }
}bit;
void DP(int u, int fa) {
    if (u == 1)
        bit.update(lower_bound(lsh + 1, lsh + cnt + 1, k) - lsh, 0);
    else {
        int x = lower_bound(lsh + 1, lsh + cnt + 1, c[u] + dis[u]) - lsh;
        f[u] = bit.query(x) + dis[u] + 2 * c[u];
        x = lower_bound(lsh + 1, lsh + cnt + 1, dis[u]) - lsh;
        ans[u] = bit.query(x) + dis[u];
        x = lower_bound(lsh + 1, lsh + cnt + 1, k + dis[u] - c[u]) - lsh;
        bit.update(x, f[u] - dis[u]);
    }
    for (pii i : tr[u]) {
        if (i.st == fa)
            continue;
        DP(i.st, u);
    }
    bit.Delete();
}
signed main() {
    cin >> n >> k;
    for (int i = 1, u, v, c; i < n; i ++) {
        cin >> u >> v >> c;
        tr[u].push_back({v, c});
        tr[v].push_back({u, c});
    }
    for (int i = 1; i <= n; i ++)
        cin >> a[i];
    a[1] = 1;
    dfs(1, 0);
    lsh[++ cnt] = 1e18;
    sort(lsh + 1, lsh + cnt + 1);
    cnt = unique(lsh + 1, lsh + cnt + 1) - lsh - 1;
    bit.init();
    DP(1, 0);
    for (int i = 2; i <= n; i ++) {
        if (ans[i] >= INF)
            cout << -1 << ' ';
        else
            cout << ans[i] << ' ';
    }
    return 0;
}
```
