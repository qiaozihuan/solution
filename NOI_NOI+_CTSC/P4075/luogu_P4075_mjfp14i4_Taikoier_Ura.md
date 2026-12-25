## 说在前面

第一次写黑题题解！

我就不信你看不懂，包教包会。

前置芝士：点分治、字符串 hash。

## 题目分析

思路其实不难，难的是代码，好写难调。

面对这种要求统计路径的题目，我们首先考虑树形 DP，发现不好做，于是换一种思路，使用擅长处理路径问题的点分治。

### 如何食用点分治

点分治，既然把分治都写出来了，又是“点”，所以就肯定是确定一个分治中心，然后把树化成几个连通块，再进行递归解决。

类似于序列的分治，我们把子树内的问题交给递归解决，于是我们只需要解决跨越子树的问题即可。

---

回归本题，我们考虑如何使用二叉合并法解决跨子树的区间贡献。

跨子树的路径，可以简单地转化为**两条不同子树内、从根节点开始垂直向下的路径**通过根节点拼在一起。

说的有点绕，看个图片：

![](https://cdn.luogu.com.cn/upload/image_hosting/c49z6y5s.png)

注意！这里的 Path 1 和 Path 2 都没有包含 $root$！

我们拼接 Path 1 和 Path 2（以后简称 $p _ 1$ 和 $p _ 2$）就能得到一条跨子树路径（不唯一）。

由于我们无法同时枚举 $p _ 1$ 和 $p _ 2$，所以考虑定一求一。假设 $p_2$ 在 $p_1$ 之后，那么我们从前往后合并，每到到达一个子树，计算该子树所有的 $p _ 2$ 对应的合法的 $p _ 1$ 的数量，然后累加进答案。

这样这个问题的大致解决框架就搞定了。现在考虑如何求 $p _ 1$。

---
我们目前的难点有两个：
1. 如何拼接路径。
2. 如何统计答案。

由于题目中的模式串 $S$ 是给定的，所以说对于所有的 $p$，它能参加贡献，首先得满足：它是 $SSS\cdots$ 这种循环的一部分，大不了倒过来。

举个栗子：

假设某一 $p$（从根往下，之后默认）$=\text{23123123}$，且 $S = \text{123}$，该 $p$ 就有可能能参加贡献。

再假设某一 $p=\text{23124123}$ 或 $\text{12123123}$，且 $S = \text{123}$，该 $p$ 就不能参加贡献。第一种是比较好懂的，第二种不能，是因为 $\text{12}$ 和 $\text{123}$ 不连续，无论再其前后加入什么字符串，都不可能合法。

同理，$p = \text{12312312}$ 也是不行的，因为拼接点在根节点上，不在子树内。

现在依次解决两个问题。

对于一条合法路径，它一定是由两条能参与统计的 $p$ 拼接在一起的。既然 $p$ 都是合法的，那么 $p$ 就是这种形式构成的：$Suf_S + S + S + \cdots + S$，$Suf$ 表后缀。

或者另一种：$\operatorname{Rev}(Pre_S) + \operatorname{Rev}(S) + \operatorname{Rev}(S) + \cdots + \operatorname{Rev}(S)$，$\operatorname{Rev}()$ 表示反转字符串。

大关键：为什么是两种情况？

答：因为它可能是正着走，也可能是倒着走。

给一个图：

![](https://cdn.luogu.com.cn/upload/image_hosting/mluqx183.png)

当 $S = \text{123}$ 时，左边的 $p$ 是正着的，右边的 $p$ 是倒着的。

不难发现 $p$ 中的若干个 $S$ 是无用的，因为我们只关心拼接部分，所以考虑将 $p$ 中的 $S$ 吃掉。只剩拼接部分。

这一部分，我们可以使用哈希来解决。我们预处理一个 $hash$ 和 $hash\_rev$ 数组。表示无限字符串 $SSS\cdots$ 与 $\operatorname{Rev}(S)\operatorname{Rev}(S) \cdots$ 的前 $i$ 位的哈希值。反正 $p$ 是 $SSS\cdots$ 这种循环的一部分，大不了倒过来。

由于我们预处理的哈希值是类似于 $\text{12312312}$ 的这种，但实际的 $p$ 是 $\text{23123123}$ 的这种，所以我们做 $p$ 的哈希时做**后缀哈希**，而计算两个数组时使用前缀哈希。这样做相当于将 $p$ 反向，使得上图左侧的 $p$ 对应 $hash$，右侧的 $p$ 对应 $hash\_rev$。

这样我们通过比较两个数组的哈希值与 $p$ 的哈希值就能判断 $p$ 的合法性。那么冗余部分的长度我们就知道了，是 $p$ 的长度和 $m$ 取模。

拼接？由于两个 $p$ 都合法，又是点权，不好处理。我们不妨把 $root$ 算进 $p _ 2$ 里，这样我们就能直接拼接 $p_1$ 与 $p_2$。

拼接时，一定是一个正着的和一个反着的拼在一起，因为走过 $root$ 时会拐弯。只要长度加起来模 $m$ 为 $0$，就是合法的。

统计答案的话，我们只需要拿一个桶 $mp _ {i, 0/1}$，表示前面有没有出现过长度为 $i$，且正向/反向的字符串，然后累加答案即可。

## 注意事项

修改桶时，我们相当于把 $p_1$ 加进去，不包含 $root$，所以要先减掉 $root$，再判断合法性，然后再加进去。

## 完整代码
:::success[AC 代码]
```cpp
#include <bits/stdc++.h>

#define int long long

using namespace std;

namespace zcq_qwq {
    const int N = 1e6 + 5, inf = 0x3f3f3f3f3f3f3f3f;

    const int base = 13331, mod = 1e9 + 7, inv = 598004655;

    int n, m, root, t, ans;

    string s;

    vector<int> G[N];

    int sz[N], mx[N], dep[N], mp[N][2]; // dep[u] 是统计字符串长度
    
    int d[N], hash[N], hash_rev[N];

    int ba[N];

    char a[N];

    bool vis[N];

    queue<pair<int, bool> > mem, val;

    void dfs(int u, int fa, int siz) {
        sz[u] = 1;
        mx[u] = 0;
        for (auto i : G[u]) {
            if (i != fa && !vis[i]) {
                dfs(i, u, siz);
                sz[u] += sz[i];
                mx[u] = max(mx[u], sz[i]);
            }
        }
        mx[u] = max(mx[u], siz - sz[u]);
        if (mx[u] < mx[root]) {
            root = u;
        }
    }

    void dfs_dist(int u, int fa, char c) {
        int tmp = d[u];
        if (tmp == hash[dep[u]]) {
            ans += mp[(m - dep[u] % m) % m][1];
        } 
        if (tmp == hash_rev[dep[u]]) {
            ans += mp[(m - dep[u] % m) % m][0];
        }
        tmp = (tmp - (c - 'A' + 1) + mod) % mod * inv % mod; // 这是后缀 hash
        if (tmp == hash[dep[u] - 1]) {
            mem.push({(dep[u] - 1) % m, 0});
            val.push({(dep[u] - 1) % m, 0});
        } 
        if (tmp == hash_rev[dep[u] - 1]) {
            mem.push({(dep[u] - 1) % m, 1});
            val.push({(dep[u] - 1) % m, 1});
        }
        for (auto i : G[u]) {
            if (i != fa && !vis[i]) {
                dep[i] = dep[u] + 1;
                d[i] = (d[u] + (a[i] - 'A' + 1) * ba[dep[i] - 1] % mod) % mod;
                dfs_dist(i, u, c);
            }
        }
    }

    void solve(int u, int fa) {
        d[u] = (a[u] - 'A' + 1);
        dep[u] = 1;
        mp[0][0] = mp[0][1] = 1;
        for (auto i : G[u]) {
            if (i != fa && !vis[i]) {
                dep[i] = dep[u] + 1;
                d[i] = (d[u] + (a[i] - 'A' + 1) * ba[dep[i] - 1] % mod) % mod;
                dfs_dist(i, u, a[u]);
                while (!val.empty()) {
                    mp[val.front().first][val.front().second]++;
                    val.pop();
                }
            }
        }
        while (!mem.empty()) {
            mp[mem.front().first][mem.front().second] = 0;
            mem.pop();
        }
    }

    void T_dfs(int u, int fa) {
        solve(u, fa);
        vis[u] = true;
        for (auto i : G[u]) {
            if (i != fa && !vis[i]) {
                root = 0;
                dfs(i, u, sz[i]);
                T_dfs(root, u);
            }
        }
    }

    void solve() {
        cin >> n >> m;
        ans = 0;
        for (int i = 1; i <= n; i++) {
            G[i].clear();
            cin >> a[i];
            vis[i] = false;
        }
        for (int i = 1; i < n; i++) {
            int u, v;
            cin >> u >> v;
            G[u].push_back(v);
            G[v].push_back(u);
        }
        cin >> s;
        for (int i = 1; i <= n; i++) {
            hash[i] = (hash[i - 1] * base % mod + (s[(i % m + m - 1) % m] - 'A' + 1)) % mod;
        }
        for (int i = 1; i <= n; i++) {
            hash_rev[i] = (hash_rev[i - 1] * base % mod + (s[(m - i % m) % m] - 'A' + 1)) % mod;
        }
        ba[0] = 1;
        for (int i = 1; i <= n; i++) {
            ba[i] = ba[i - 1] * base % mod;
        }
        mx[0] = inf;
        dfs(1, 0, n);
        T_dfs(root, 0);
        if (n == 1 && a[1] == s[0]) {
            cout << 1 << endl;
        } else cout << ans << endl;
    }

    void main() {
        cin >> t;
        while (t--) {
            solve();
        }
    }
}

signed main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    zcq_qwq::main();
    return 0;
}
```
:::

## 说在后面

~~又水一道黑。~~

若代码、思路讲解有误，欢迎提出！
