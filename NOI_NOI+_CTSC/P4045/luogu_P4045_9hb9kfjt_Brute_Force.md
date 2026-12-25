AC 自动机结合状压 DP 的基本题。

多匹配串问题想到 AC 自动机，这题显然可以通过在 AC 自动机上行走来刻画字符串。那这题主要求的是方案数，然后我们又注意到 $1 \le N \le 10$，考虑状压 DP。我们令 $dp_{u,i,s}$ 表示当前走到 AC 自动机编号为 $u$ 的节点上，当前在密码第 $i$ 位上，已有匹配串集合 $s$ 的情况总数。显然，我们可以写出状态转移方程：

$$dp_{v, i + 1, s | s_1} + dp_{u, i, s} \to dp_{v, i + 1, s | s_1}$$

其中 $v$ 表示 $u$ 的儿子，$s1$ 表示走到 AC 自动机节点 $v$ 上所能匹配成功字符串集合，初始时 $dp_{0, 0, 0} = 1$。

:::warning[错误]
不会有和我一样傻把方程式变成：

$$dp_{v, i + 1, s | s_1} \to dp_{v, i + 1, s | s_1}$$

的人吧，注意啊，$s | s_1$ 有时同一位或运算两个 $1$ 和一个 $1$ 的结果是一样的，所以必须是累和，~~我反正是这么唐~~。
:::

最后的答案为：

$$\sum^{tot}_{i = 1} dp_{L, i, 2^N-1}$$

这么大的数记得开 `long long`。

接下来是搜索环节。由于总数不超过 42，但是状态很多，一定要开一个辅助数组 $f$ 来剪枝，通过终点反向递推状态是否可行。时间复杂度能过。

代码：
```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
const int N = 105;
int m, dp[30][N][(1 << 10) + 5], f[30][N][(1 << 10) + 5];
map <string, int> mp;
struct AC {
    struct node {
        int id, son[26];
    } tr[N];
    int fail[N], tot;
    char lis[N];
    inline void insert (const string &s, int vl) {
        int p = 0;
        for (auto c : s) {
            int v = c - 'a';
            if (!tr[p].son[v])
                tr[p].son[v] = ++tot;
            p = tr[p].son[v];
        }
        tr[p].id = 1 << (vl - 1);
    }
    inline void build () {
        queue <int> q;
        for (int i = 0; i < 26; i++) {
            int v = tr[0].son[i];
            if (v) {
                q.push (v);
                fail[v] = 0;
            }
        }
        while (!q.empty ()) {
            int u = q.front ();
            q.pop ();
            for (int i = 0; i < 26; i++) {
                int v = tr[u].son[i];
                if (v) {
                    q.push (v);
                    fail[v] = tr[fail[u]].son[i];
                }
                else tr[u].son[i] = tr[fail[u]].son[i];
                tr[u].id |= tr[fail[u]].id;
            }
        }
    }
    inline int solve (int len) {
        dp[0][0][0] = 1;
        for (int i = 0; i < len; i++) {
            for (int u = 0; u <= tot; u++) {
                for (int s = 0; s < (1 << m); s++) {
                    for (int k = 0; k < 26; k++) {
                        int v = tr[u].son[k];
                        dp[i + 1][v][s | tr[v].id] = dp[i][u][s];
                    }
                }
            }
        }
        int ret = 0;
        for (int u = 0; u <= tot; u++) {
            ret += dp[len][u][(1 << m) - 1];
            f[len][u][(1 << m) - 1] = 1;
        }
        for (int i = len; i > 0; i--) {
            for (int u = 0; u <= tot; u++) {
                for (int s = 0; s < (1 << m); s++) {
                    for (int k = 0; k < 26; k++) {
                        int v = tr[u].son[k];
                        f[i - 1][u][s] |= f[i][v][s | tr[v].id];
                    }
                }
            }
        }
        return ret;
    }
    inline void dfs (int pos, int u, int s, int len) {
        if (!f[pos][u][s]) return;
        if (pos == len) {
            for (int i = 1; i <= pos; i++)
                cout << lis[i];
            cout << "\n";
            return;
        }
        pos++;
        for (int i = 0; i < 26; i++) {
            lis[pos] = 'a' + i;
            int v = tr[u].son[i];
            dfs (pos, tr[u].son[i], s | tr[v].id, len);
        } 
    }
} ac;
int n, len, ans;
signed main () {
    ios :: sync_with_stdio (0);
    cin.tie (0), cout.tie (0);
    cin >> len >> n;
    for (int i = 1; i <= n; i++) {
        string s;
        cin >> s;
        if (mp[s]) continue;
        mp[s] = ++m;
        ac.insert (s, m);
    }
    ac.build ();
    cout << (ans = ac.solve (len)) << "\n";
    if (ans <= 42) ac.dfs (0, 0, 0, len);
    return 0;
}
```
