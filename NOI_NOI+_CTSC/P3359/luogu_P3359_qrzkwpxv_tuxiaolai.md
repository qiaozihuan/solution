根据套路，这种按顺序分裂的题肯定是要反过来合并的。那么就不难想到用并查集，并用哈希表记录到根节点的异或和。利用 $a \oplus a = 0$ 的性质，我们可以记录每个节点 $i$ 到并查集的根的异或和 $sum_i$，于是两个节点 $u$ 和 $v$ 的路径异或和就是 $sum_u \oplus sum_v$。

我们对每个并查集的根节点用哈希表 $mp$ 记录其子树中 $sum_i=v$ 的 $i$ 的数量，合并节点 $u$ 和 $v$ 且边权为 $w$ 时先计算 $s = sum_u \oplus sum_v \oplus w$，然后遍历其中一个节点的哈希表。对于一个 $i$，让答案累加上 $mp_{u_i} \times mp_{v_{i \oplus s}}$，并让 $mp_{v_{i \oplus s}}$ 加上 $mp_{u_i}$。最后解决复杂度问题，我们启发式合并即可。不会启发式合并的看后面。

```cpp
// ^_~ Accepted  
// All-Kill Automaton   RP++  
// [AC] WA CE RE TLE MLE...  
  
#include <bits/stdc++.h>  
using namespace std;  
using ll = long long;  
  
const int N = 1e5 + 10;  
  
int n;  
int u[N], v[N], w[N], p[N];  
  
ll res = 0;  
  
namespace Dsu {  
    int fa[N], siz[N], sum[N];  
    unordered_map<int, int> mp[N];  
    vector<int> h[N];  
  
    void init() {  
        for (int i = 1; i <= n; i++) {  
            fa[i] = i;  
            siz[i] = 1;  
            mp[i][0] = 1;  
            h[i].push_back(i);  
        }  
    }  
  
    int find(int u) {  
        return u == fa[u] ? u : fa[u] = find(fa[u]);  
    }  
  
    ll merge(int u, int v, int w) {  
        w ^= sum[u] ^ sum[v];  
        u = find(u), v = find(v);  
        if (siz[u] > siz[v]) {  
            swap(u, v);  
        }  
        for (auto i: mp[u]) {  
            res += i.second * mp[v][i.first ^ w];  
            mp[v][i.first ^ w] += i.second;  
        }  
        for (int i: h[u]) {  
            h[v].push_back(i);  
            sum[i] ^= w;  
        }  
        fa[u] = v, siz[v] += siz[u];  
        return res;  
    }  
};  
  
ll ans[N];  
  
int main() {  
    ios_base::sync_with_stdio(false);  
    cin.tie(nullptr);  
    cout.tie(nullptr);  
  
    cin >> n;  
    for (int i = 1; i < n; i++) {  
        cin >> u[i] >> v[i] >> w[i];  
    }  
    for (int i = 1; i < n; i++) {  
        cin >> p[i];  
    }  
  
    Dsu::init();  
  
    for (int i = n - 1; i >= 1; i--) {  
        ans[i] = Dsu::merge(u[p[i]], v[p[i]], w[p[i]]);  
    }  
  
    for (int i = 1; i <= n; i++) {  
        cout << ans[i] << '\n';  
    }  
  
    return 0;  
}
```

# 启发式合并
有 $n$ 个集合，初始时每个集合有一个元素，每次合并两个集合，复杂度为较小的那个集合的大小，合并到只有一个集合为止，那么总复杂度是多少呢？

这里面“较小的集合的大小”放在复杂度上看似好像只是一个常数优化。我们可以认为是合并时较小的集合中每个元素贡献了 1 的复杂度。那么对于每个元素，它贡献了复杂度就意味着它所在的集合与一个不比它小的集合合并了，那么这个集合的大小至少会 $\times 2$，所以最多能够这样合并 $\log n$ 次，则总复杂度就是 $O(n log n)$。
