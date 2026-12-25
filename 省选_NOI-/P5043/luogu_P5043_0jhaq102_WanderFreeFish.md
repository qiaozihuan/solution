## Analysis

题目要求我们判断两棵树是否可以通过重新标号变得相同。换句话说，就是判断两棵树是否同构。容易发现，对于每棵无根树，选择不同的根会得到不同的树形结构。因此我们需要考虑如何高效比较有根树。

我们可以使用数值哈希方法，令 $f(x)$ 表示以 $x$ 为根的子树的哈希值。对于树同构问题，我们需要满足：

- 两棵树的最大深度相同。

- 对于每个节点 $u$ 的所有子节点 $v_i$，要求它们的哈希值集合相同（因为可以任意交换子节点顺序）。

- 对于哈希值相同的子树，它们的深度相同。

设条件 $p$ 表示两棵树同构，条件 $q$ 表示以上三个条件同时成立。

显然 $p$ 是 $q$ 的充分条件，但在模意义下，$q$ 也几乎是 $p$ 的必要条件，哈希冲突的概率很低。

接下来考虑如何比较两棵无根树。我们可以计算每棵树以所有节点为根时的哈希值，由于顺序不重要，使用集合或和哈希就能快速比较两棵树。



## Details

接下来具体考虑 $f(u)$ 怎么写。我们设 $u$ 的儿子为 $v_i$。联想到字符串 hash 中的，我们将之前的 hash 值乘上 $base$ 再加上当前位置的权值，那我们把深度看成权值，就可以得到下面这个式子：
$$
f(u) = \sum{f(v)} \times base + dep_u
$$
其中 $base$ 是一个质数，注意要取模。

对于两棵无根树 $T_1, T_2$，我们设 $f(root_1)$ 是 $T_1$ 在以 $root$ 为根时的 hash 值。同理可得 $f(root_2)$ 是 $T_2$ 在以 $root$ 为根时的 hash 值。那么就有：
$$
\sum{f(root_1)} = \sum{f(root_2)} \Rightarrow T_1 \cong T_2
$$
当然，如果你觉得和 hash 不够强，异或 hash 也可以。
$$
\oplus{f(root_1)} = \oplus{f(root_2)} \Rightarrow T_1 \cong T_2
$$
至于询问，就写一个映射，找到第一个出现这棵树的位置，如果找不到就把这棵树设为第一个。



## Code

```cpp
#include <iostream>
#include <algorithm>
#include <vector>
#include <map>

using ll = long long int;
const int MAXN = 55, base = 131, mod = 217636919;

int n, T;

std::vector <int> g[MAXN];
std::map <int, int> cnt;

ll dfs (int u, int fa, int dep) {
    ll ans = 0;
    for (int v : g[u]) {
        if (v == fa) continue;
        ans = (ans + dfs(v, u, dep + 1)) % mod;
    }
    ans = base * ans % mod;
    ans = (ans + dep) % mod;
    return ans;
}

ll get_hashing () {
    for (int i = 0; i < MAXN; i++)
        g[i].clear();

    std::cin >> n;
    for (int u = 1; u <= n; u++) {
        int v; std::cin >> v;
        if (v == 0) continue;
        g[u].push_back(v);
        g[v].push_back(u);
    }

    ll sum = 0;

    for (int root = 1; root <= n; root++)
        sum = (sum + dfs(root, 0, 1)) % mod;
    return sum;
}

int main () {
    std::cin >> T;

    for (int i = 1; i <= T; i++) {
        ll hash = get_hashing();
        if (cnt.count(hash)) std::cout << cnt[hash] << '\n';
        else {
            cnt[hash] = i;
            std::cout << cnt[hash] << '\n';
        }
    }


    return 0;
}
```
