验题人题解。

？！串串！？ 本题 intend 其实是 Z 函数，但是因为要放 D2T4，不得已肘了个 Trie 做法，把原本的 Z 函数相关给 del 了，结果 Trie 把 Z 函数做法爆掉了，更幽默的是，在加强了数据之后，更爆了。

**upd 8.6 题解诞生。**  
**upd 8.7 做法超纲，临时改成 Trie。**  
**upd 8.8 增加部分分做法。**  
**upd 8.19 数据史诗级加强，卡掉两位验题人的做法。**

## 部分分

- **sub1** 直接爆搜。  
- **sub2** 按位 dp。  
- **sub3** 只会二分哈希求 `LCP` 但是会 `dp` 的。

## Sol

设 $K$ 为 $k$ 的字符串，$L=|K|$。

## 背包部分的预处理

合并相同串，记录每种串 $s$ 的出现次数 $w(s)$，共 $m$ 种。记 `"0"` 的次数为 $cnt_0$。  
若 $K=\texttt{"0"}$，答案为 $0$。

计算“自由填充”方案数：

$$
dp[0]=1,\qquad dp[len]=\sum_{i=1}^{m} dp[len-|s_i|]\times w_i\quad(|s_i|\le len).
$$

前缀和 $pre[len]=\sum_{t=0}^{len}dp[t]$。

## 分讨部分

**① 单独一个 `"0"`。**  
若 $K \neq \texttt{"0"}$，贡献 $cnt_0$。

**② 长度 $<L$ 且非零开头。**  
枚举非零首串 $s_i$（$|s_i|<L$），后面任意拼接且总长 $<L$，贡献：

$$
\sum_{s_i\neq\texttt{"0"},\,|s_i|<L} w_i \times pre[L-1-|s_i|].
$$

**③ 长度 $=L$ 且 $T<K$。**  

先计算完美匹配 $K$ 前缀的方案数 $f[i]$：用这些串恰好拼出 $K[0\ldots i-1]$，且无前导零。  
$f[0]=1$，转移：

$$
f[i+|s|] \gets f[i+|s|] + f[i] \times w(s),\quad \text{当 } s = K[i\ldots i+|s|-1].
$$

（$i=0$ 时 $s$ 不能是 `"0"`。）

得到 $f$ 后，枚举第一个与 $K$ 不同的位置 $i$（$0\le i<L$，$f[i]>0$）。在该位置放一个串 $s$，要求：

- $|s| \le L-i$。  
- $i=0$ 时 $s \neq \texttt{"0"}$。  
- $s$ 不等于 $K[i\ldots i+|s|-1]$。  
- $s$ 严格小于 $K$ 的那个子串。

之后剩余长度 $L-i-|s|$ 用 $dp$ 任意填充。贡献：

$$
\sum_{i=0}^{L-1} \sum_{\text{合法 }s} f[i]\times w(s)\times dp[L-i-|s|].
$$

## 求 LCP

作为 D2T3，这里提供 Trie 的做法，但是我相信赛时这题会被各种高级字符串算法过掉。

### 方法一：Z 函数

其实是 intend 做法，但这里不做说明。

**复杂度**：$O\bigl(\sum|A_i| + mL\bigr)$。

### 方法二：Trie + dfs 序

对去重后的串建 Trie。对 Trie 做 dfs，记录每个节点子树内包含的串的区间 $[L,R]$。

**计算 $f$**：  
对每个位置 $pos$（$f[pos]>0$），从根沿 $K[pos\ldots]$ 走。每走到一个节点 $u$，若 $u$ 是一个串的结尾（且不违反前导零规则），就用它更新 $f[pos+len]$。

**求 LCP**：  
对每个 $pos$（$f[pos]>0$），再次沿 $K[pos\ldots]$ 走。维护当前匹配长度 $len$ 和节点 $u$。设当前字符 $c=K[pos+len]$：

- 对所有 $d < c$，若存在子节点 $v$，则 $v$ 子树内所有串的 LCP 就是 $len$（因为第 $len+1$ 位比 $K$ 小）。利用区间 $[L_v,R_v]$ 直接赋值。  
- 若 $u$ 有结束串，该串的 LCP 也是 $len$。  
- 沿 $c$ 子节点继续，若不存在则停止。

最终留在的节点 $u$ 的子树内还未赋值的串，LCP 设为最终的 $len$。整个过程中每个串只被赋值一次。

**复杂度**： $O(Lm+\sum|A_i|)$。

## 代码（Trie）

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
const int MOD = 998244353;
struct TRIE {
    vector<array<int, 10>> tr;
    vector<int> end_id, L, R;
    int tot;
    TRIE() {
        tot = 0;
        tr.emplace_back(array<int, 10>{});
        end_id.push_back(-1);
        L.push_back(-1);
        R.push_back(-1);
    }
    void Ins(const string &s, int id) {
        int u = 0;
        for (char ch : s) {
            int c = ch - '0';
            if (!tr[u][c]) {
                tr[u][c] = ++tot;
                tr.emplace_back(array<int, 10>{});
                end_id.push_back(-1);
                L.push_back(-1);
                R.push_back(-1);
            }
            u = tr[u][c];
        }
        end_id[u] = id;
    }
    int timer = 0;
    void dfs(int u, vector<int> &order) {
        L[u] = timer;
        if (end_id[u] != -1) {
            order[timer] = end_id[u];
            ++timer;
        }
        for (int c = 0; c < 10; ++c) {
            if (tr[u][c]) dfs(tr[u][c], order);
        }
        R[u] = timer - 1;
    }
};
void solve() {
    int n; string K;
    cin >> n >> K;
    if (K == "0") { cout << "0\n"; return; }
    int L = K.size();
    map<string, int> cnt;
    for (int i = 0; i < n; ++i) {
        string a; cin >> a;
        cnt[a]++;
    }
    vector<string> S;
    vector<int> w, len_s;
    int cnt0 = 0;
    for (auto &p : cnt) {
        S.push_back(p.first);
        w.push_back(p.second);
        len_s.push_back(p.first.size());
        if (p.first == "0") cnt0 = p.second;
    }
    int m = S.size();
    TRIE trie;
    for (int i = 0; i < m; ++i) trie.Ins(S[i], i);
    vector<int> order(m);
    trie.timer = 0;
    trie.dfs(0, order);
    vector<int> dp(L + 1, 0), pre(L + 1, 0);
    dp[0] = 1;
    for (int len = 1; len <= L; ++len) {
        int sum = 0;
        for (int i = 0; i < m; ++i) {
            int sl = len_s[i];
            if (sl <= len) sum = (sum + dp[len - sl] * w[i]) % MOD;
        }
        dp[len] = sum;
    }
    pre[0] = dp[0];
    for (int i = 1; i <= L; ++i) pre[i] = (pre[i - 1] + dp[i]) % MOD;
    vector<int> f(L + 1, 0);
    f[0] = 1;
    for (int pos = 0; pos < L; ++pos) {
        if (!f[pos]) continue;
        int u = 0;
        for (int len = 0; pos + len < L; ++len) {
            if (trie.end_id[u] != -1) {
                int sid = trie.end_id[u];
                if (!(pos == 0 && S[sid] == "0")) {
                    int nxt = pos + len;
                    f[nxt] = (f[nxt] + f[pos] * w[sid]) % MOD;
                }
            }
            int c = K[pos + len] - '0';
            if (!trie.tr[u][c]) break;
            u = trie.tr[u][c];
        }
    }
    int ans = 0;
    if (cnt0 > 0) ans = (ans + cnt0) % MOD;
    for (int i = 0; i < m; ++i) {
        if (S[i] == "0") continue;
        int sl = len_s[i];
        if (sl < L) {
            int rest = L - 1 - sl;
            ans = (ans + w[i] * pre[rest]) % MOD;
        }
    }
    for (int pos = 0; pos < L; ++pos) {
        if (!f[pos]) continue;
        vector<int> lcp(m, -1);
        int u = 0, len = 0;
        while (pos + len < L) {
            int c = K[pos + len] - '0';
            for (int d = 0; d < c; ++d) {
                int v = trie.tr[u][d];
                if (v) {
                    for (int idx = trie.L[v]; idx <= trie.R[v]; ++idx) {
                        int sid = order[idx];
                        if (lcp[sid] == -1) lcp[sid] = len;
                    }
                }
            }
            if (trie.end_id[u] != -1) {
                int sid = trie.end_id[u];
                if (lcp[sid] == -1) lcp[sid] = len;
            }
            int nxt = trie.tr[u][c];
            if (!nxt) break;
            u = nxt;
            ++len;
        }
        for (int idx = trie.L[u]; idx <= trie.R[u]; ++idx) {
            int sid = order[idx];
            if (lcp[sid] == -1) lcp[sid] = len;
        }
        for (int i = 0; i < m; ++i)
            if (lcp[i] == -1) lcp[i] = 0;
        for (int sid = 0; sid < m; ++sid) {
            if (!w[sid]) continue;
            if (pos == 0 && S[sid] == "0") continue;
            int sl = len_s[sid];
            if (pos + sl > L) continue;
            int l = lcp[sid];
            if (l == sl) continue;
            if (l < sl && S[sid][l] < K[pos + l]) {
                int add = f[pos] * w[sid] % MOD;
                add = add * dp[L - pos - sl] % MOD;
                ans = (ans + add) % MOD;
            }
        }
    }
    cout << ans % MOD << "\n";
}
signed main() {
    ios::sync_with_stdio(false);
    cin.tie(0), cout.tie(0);
    int T = 1;
    while (T--) solve();
    return 0;
}
```

事实上，本题存在相当精细的哈希做法。
