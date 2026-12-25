模拟赛放了这道题，还好。

:::info[题意简述]

给定 $n$ 个字符串 $s_i$ 和 $m$ 个字符串 $t_i$，有 $q$ 个询问，每个询问给定一个数组 $a_i$，令 $u$ 为所有 $t_{a_i}$ 相拼接，求 $u$ 与所有 $s_i$ 的最长公共前缀的和。

:::

因为要求前缀，所以考虑把所有 $s$ 插入到 Trie 树中。

先不管别的就按照题目要求的把 $t_{a_i}$ 拼起来，查询时就沿着这个字符串查询，查到一条路径，首先一个非常显然的结论是答案正好是路径上所有非根点的 $cnt_u$ 和。~~相信做到这道题的读者应该明白这是为什么这里就不多赘述了。~~

稍微说一下，就是假设 $u$ 的深度为 $i$ 也就是它代表的是字符串第 $i$ 位，那么 $u$ 贡献了 $cnt_u$ 个第 $i$ 位匹配的 $s$。

于是直接在插入完所有的 $s_i$ 后直接处理出所有点到根节点的路径上所有非根节点的 $cnt$ 的和，记为 $sum_u$。

注意到 $t$ 拼起来可能非常大，甚至可能爆 `int`，肯定不能直接拼起来，考虑哈希。

首先把 Trie 树上每个结点代表的字符串的哈希和它的编号存进一个 `map` 或者 `unordered_map` 里。

预处理出所有 $t_i$ 的前缀哈希，然后在查询的时候处理出前 $i$ 个 $t_{a_i}$ 拼起来的长度和哈希值，就可以 $\mathcal{O}(\log m)$ 求出每个位置的哈希值了。

接着我们尝试二分最长公共前缀的长度（即 Trie 树上结点的深度），每次先求出这个前缀的哈希值，然后查一下 `map` 里面的编号是什么，然后直接输出它的 `sum` 就行了。

:::success[AC 代码]

# 代码

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

const int N = 2e5 + 5;

// 双哈希计算：h1 + h2 * Q
const ll BS1 = 131, P = 1e9 + 7;
const ll BS2 = 13331, Q = 998244353;

int n, m;
string t[N];

// Trie 节点
struct Nod {
    int cnt, sum;
    int son[26];
} tr[N];
int tot;

// 存储哈希值、节点编号
unordered_map<ll, int> mp;

// 每个 t 的前缀哈希（basic_string 比 vector 稍快）
basic_string<ll> hash1[N], hash2[N];

void insert(string x) {
    int now = 0;
    tr[0].cnt++;
    ll h1 = 0, h2 = 0;
    for (int i = 0; i < x.size(); i++) {
        int d = x[i] - 'a';
        if (!tr[now].son[d]) {
            tr[now].son[d] = ++tot;
        }
        h1 = (h1 * BS1 + x[i]) % P;
        h2 = (h2 * BS2 + x[i]) % Q;
        now = tr[now].son[d];
        tr[now].cnt++;
        mp[h1 + h2 * Q] = now;
    }
}

// 计算每个点 sum
void dfs(int x) {
    for (int i = 0; i < 26; i++) {
        if (tr[x].son[i]) {
            tr[tr[x].son[i]].sum = tr[x].sum + tr[tr[x].son[i]].cnt;
            dfs(tr[x].son[i]);
        }
    }
}

ll pre1[N], pre2[N];
ll pw1[N], pw2[N];
ll slen[N];
int a[N];

int main() {
    ios::sync_with_stdio(false);
    cin.tie(0); cout.tie(0);

    cin >> n;
    for (int i = 1; i <= n; i++) {
        string s;
        cin >> s;
        insert(s);
    }
    dfs(0);

    cin >> m;
    int len = 0;
    for (int i = 1; i <= m; i++) {
        cin >> t[i];
        len += t[i].size();
        hash1[i].resize(t[i].size());
        hash2[i].resize(t[i].size());
        for (int j = 0; j < t[i].size(); j++) {
            ll lst1, lst2;
            if (j) {
                lst1 = hash1[i][j - 1];
                lst2 = hash2[i][j - 1];
            } else {
                lst1 = 0;
                lst2 = 0;
            }
            hash1[i][j] = (lst1 * BS1 + t[i][j]) % P;
            hash2[i][j] = (lst2 * BS2 + t[i][j]) % Q;
        }
    }
    pw1[0] = pw2[0] = 1;
    for (int i = 1; i < N; i++) {
        pw1[i] = pw1[i - 1] * BS1 % P;
        pw2[i] = pw2[i - 1] * BS2 % Q;
    }

    int q;
    cin >> q;
    mp[0] = 0;
    while (q--) {
        int k;
        cin >> k;
        for (int i = 1; i <= k; i++) {
            cin >> a[i];
            pre1[i] = (pre1[i - 1] * pw1[t[a[i]].size()] + hash1[a[i]].back()) % P;
            pre2[i] = (pre2[i - 1] * pw2[t[a[i]].size()] + hash2[a[i]].back()) % Q;
            slen[i] = slen[i - 1] + t[a[i]].size();
        }

        int l = 0, r = slen[k], ans = 0;
        while (l <= r) {
            int mid = (l + r) >> 1;
            int x = upper_bound(slen + 1, slen + k + 1, mid) - slen;
            // 计算长度为 mid 的前缀的哈希
            ll h1 = pre1[x - 1], h2 = pre2[x - 1];
            if (mid > slen[x - 1]) {
                h1 = (h1 * pw1[mid - slen[x - 1]] + hash1[a[x]][mid - slen[x - 1] - 1]) % P;
                h2 = (h2 * pw2[mid - slen[x - 1]] + hash2[a[x]][mid - slen[x - 1] - 1]) % Q;
            }
            ll h = h1 + h2 * Q;
            if (mp.count(h)) {
                // 该前缀存在于 Trie 中
                ans = mp[h];
                l = mid + 1;
            } else {
                r = mid - 1;
            }
        }
        cout << tr[ans].sum << endl;
    }
    return 0;
}
```

:::
