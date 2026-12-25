读完题直接看怎么把空格处理掉。

题目里所有模式串 $T_i$ 只有大写字母，没有空格，而每次算前缀收益的时候只会删掉末尾连续的空格。所以在两个字母中间塞了空格，后面再放字母，这个空格就永远删不掉了。

由于模式串里没空格，跨过这个空格的所有后缀匹配直接全部是不优的。

另一方面，如果我们在某个位置填了空格，它的花费是 $0$，而且删掉末尾空格后，当前前缀完全等价于上一个字母结尾的前缀，相当于白嫖了一次那个位置的收益 $R$。

既然能白嫖，那我们肯定是在收益最高的时候一直填空格直到结尾，如果把空格塞到中间一定不优。所以最优解的形态非常固定：前面放一段长度为 $L$ 的纯大写字母，后面剩下的 $n - L$ 个位置全填空格。

接下来考虑 $L$ 最大能是多少。

先把所有模式串扔进 AC 自动机。假设前面纯字母的步数 $L > tot$，根据抽屉原理，在自动机上走的路径肯定绕出了环。而在环上走一步最多赚 $val_v - d_c$，肯定不如直接停在环上 $val$ 最大的那个节点填空格。所以纯字母部分根本不需要绕环，$L$ 的上界直接锁死在 $\min(n, tot)$。


所以做法就是建出 AC 自动机，在 fail 树上把每个点的权值累加好，然后设 $dp_u$ 表示走了 $L$ 步停在节点 $u$ 的最大收益，直接暴力枚举步数 $L \in [0, \min(n, tot)]$。每一步先用 $dp_u + (n - L) \times val_u$ 更新答案，代表从这里开始后面全填空格，然后再枚举 $26$ 个字母往后转移一步即可。复杂度 $O(26 m \min(n, m))$。


```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N = 1005;
const ll inf = 4e18;
int tr[N][26], fl[N], q[N], tot = 0;
ll val[N], d[26], dp[N], ndp[N];
void ins(string &s, int v) {
    int u = 0;
    for (char ch : s) {
        int c = ch - 'A';
        if (!tr[u][c]) tr[u][c] = ++tot;
        u = tr[u][c];
    }
    val[u] += v;
}
void bld() {
    int hh = 0, tt = -1;
    for (int i = 0; i < 26; ++i) {
        if (tr[0][i]) q[++tt] = tr[0][i];
    }
    while (hh <= tt) {
        int u = q[hh++];
        val[u] += val[fl[u]];
        for (int i = 0; i < 26; ++i) {
            if (tr[u][i]) {
                fl[tr[u][i]] = tr[fl[u]][i], q[++tt] = tr[u][i];
            } else {
                tr[u][i] = tr[fl[u]][i];
            }
        }
    }
}
int main() {
    ll n, m, k;
    if (!(cin >> n >> m >> k)) return 0;
    for (int i = 0; i < k; ++i) {
        string s;
        int v;
        cin >> s >> v;
        ins(s, v);
    }
    for (int i = 0; i < 26; ++i) cin >> d[i];
    bld();
    for (int u = 1; u <= tot; ++u) dp[u] = -inf;
    dp[0] = 0;
    ll ans = 0, lim = min(n, (ll)tot);
    for (ll s = 0; s <= lim; ++s) {
        for (int u = 0; u <= tot; ++u) {
            if (dp[u] > -inf / 2) {
                ans = max(ans, dp[u] + (n - s) * val[u]);
            }
        }
        if (s == lim) break;
        for (int u = 0; u <= tot; ++u) ndp[u] = -inf;
        for (int u = 0; u <= tot; ++u) {
            if (dp[u] <= -inf / 2) continue;
            for (int c = 0; c < 26; ++c) {
                int v = tr[u][c];
                ll nv = dp[u] + val[v] - d[c];
                if (nv > ndp[v]) {
                    ndp[v] = nv;
                }
            }
        }
        for (int u = 0; u <= tot; ++u) dp[u] = ndp[u];
    }
    cout << ans << "\n";
    return 0;
}
```
