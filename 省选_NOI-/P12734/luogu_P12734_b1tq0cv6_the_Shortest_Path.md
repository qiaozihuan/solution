[题传](https://www.luogu.com.cn/problem/P12734)
## 形式化题意
一个具有点权和边权的森林，求出一个子图满足其中每棵树根结点的点权与所有边的边权的和最小且包含所有关键点，同时满足 $k$ 合法。
## Subtask 1 骗分
直接暴力，时间复杂度 $O(T2^n)$。
## Subtask 2 / 4 骗分
形成了链 / 菊花图，我们只需要不断地加入子节点并删除父节点 / 子节点即可，所以只要 $k\ge 2$ 即可遍历。

记 $dp_{x,0/1}$ 表示选或不选 $x$， $son(x)$ 为 $x$ 的子节点序列。前者的转移方程：
$$dp_{i,0}\gets\min(dp_{i+1,0},dp_{i+1,1}+r_{i+1})$$
$$dp_{i,1}\gets\min(dp_{i+1,0},dp_{i+1,1}+\min(r_{i+1},t_{i+1}))$$
后者的转移方程：
$$dp_{i,0}\gets\sum_{j\in son(i)}\min(dp_{j,0},dp_{j,1}+r_{j})$$
$$dp_{i,1}\gets\sum_{j\in son(i)}\min(dp_{j,0},dp_{j,1}+\min(r_{j},t_{j}))$$
时间复杂度都是 $O(Tn)$。
## 注意事项
特判 $k=1$，此时答案为 $r_i$ 的和。

当 $i$ 为关键点时，$dp_{i,0}$ 应初始化为 $\infty$。

虽然这个图并没有根节点，但我们可以增加一个 $0$ 号点作为每个森林的根节点的父节点，从而得到“根节点”。
### $x$ 合法的定义
指维护一个集合，初始化为**只含根结点**的集，可以进行两种操作：
1. 删除集合中任意一个元素（即“忘记”，**被删除的元素不能再加入集合**）。
2. 加入元素（即“回想”）或集合中一个元素的子节点（即“联想”）。

若存在一种遍历该图的方式，使得该图上的所有结点均加入过集合一次，并且集合的大小始终不超过 $x$，则该图满足 $x$ 合法。
## 正解
若树满足以下情况：

![](https://cdn.luogu.com.cn/upload/image_hosting/cmfozl2x.png)

则可以保留根结点，并依次遍历所有满足 $k−1$ 合法的子树，最后删除根并遍历满足 $k$ 合法的子树，那么全树就是满足 $k$ 合法的了。

如果同时有两个以上 $k$ 合法的子树，在遍历其中一个 $k$ 合法子树时，因为根节点未删除，所以在最后集合的大小会变成 $k+1$，此时不满足 $k$ 合法。

综上我们可以得出以下转移方程：
- $dp_{i,0}\gets\sum_{j\in son(i)}\min(dp_{j,0},dp_{j,k}+r_{j})$，$dp_{i,1}$ 同理。

- $dp_{i,x}(x\ge2)$ 分三种情况讨论，对于每个 $j\in son(i)$：
  1. $j$ 不选，则为 $dp_{j,0}$；
    
  2. $j$ 是子图中某棵树的根，则为 $dp_{j,k}+r_j$；
 
  3. $j$ 是子图中 $i$ 的子节点，则为 $dp_{j,x−1}+t_j$，或存在一个 $j$ 是 $dp_{j,x}+t_j$。
 
  - 转移以上三者中的最小值。若没有最小值，则选取满足与以上三者最小值的差最小的 $dp_{j,x}+t_j$，将差值转移即可。

时间复杂度 $O(Tnk)$。

最后再提醒一句：**十年 OI 一场空，不开 `long long` 见祖宗。**
## Code
```cpp
#include <bits/stdc++.h>
#define int long long // 一定要开 long long！！！
using namespace std;
const int inf = 1e18;
int n, m, k;
int r[100005], t[100005];
int dp[100005][15], g[100005][15];
vector <int> G[100005];
set <int> p;
void init() {// 初始化
    p.clear();
    memset(dp, 0, sizeof(dp));
    memset(g, 0, sizeof(g));
    for (int i = 0; i <= n; i++) G[i].clear();
}
void read() {// 读入
    for (int i = 1, x; i <= n; i++) cin >> x, G[x].push_back(i);// 无需维护数组
    for (int i = 1; i <= n; i++) cin >> r[i];
    for (int i = 1; i <= n; i++) cin >> t[i];
    for (int i = 1, x; i <= m; i++) cin >> x, p.insert(x), dp[x][0] = inf;// 注意初始化为 inf
}
void DP() {// dp 方程在前文中分析过
    for (int i = n; i > 0; i--) {// 倒序遍历
        if (G[i].size()) {// 特判没有子节点
            for (auto j : G[i]) {
                for (int x = 2; x <= k; x++) {
                    int qwq = min(dp[j][0], min(dp[j][k] + r[j], dp[j][x - 1] + t[j]));
                    dp[i][x] += qwq;
                    g[i][x] = min(g[i][x], dp[j][x] + t[j] - qwq);
                }
                dp[i][1] += min(dp[j][0], dp[j][k] + r[j]);
            }
            for (int x = 2; x <= k; x++) {
                dp[i][x] += g[i][x];
                dp[i][x] = min(dp[i][x], dp[i][x - 1]);
            }
            if (!p.count(i)) dp[i][0] = dp[i][1];// 注意记得赋值
        }
    }
    // 这里直接定义一个变量（比如 ans）求和也行
    for (auto x : G[0]) dp[0][0] += min(dp[x][0], dp[x][k] + r[x]);
}
signed main() {
    int T;
    cin >> T;
    while (T--) {
        cin >> n >> m >> k;
        init();
        read();
        DP();
        cout << dp[0][0] << endl;
    }
    return 0;
}
```
