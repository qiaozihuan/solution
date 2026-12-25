## 异或套路题

（注：本文中的“距离”“长度”均指异或距离、异或长度）

### 排除环的干扰

我们想想如果这是一棵联通树应该怎么做。

我们发现，如果钦定一个点为根，并 $\text O(n)$ 地预处理点 $u$ 到根的距离 $d_u$，那么节点 $u, v$ 间的距离 $dist(u, v) = d_u \operatorname{xor} d_v$。

于是问题就变成了：给出每个点的到根的距离 $d_u$，求

$$
\sum_{u = 1}^n \sum_{v = 1}^n d_u \operatorname{xor} d_v
$$

由于异或运算的各个二进制位之间互不影响，所以容易想到对于每一个 $d_u$ 进行二进制拆分。

每一位中，**只有 $0 \operatorname{xor} 1$（或 $1 \operatorname{xor} 0$）才能产生贡献**，所以如果有 $sum1$ 个 $d$ 从低到高第 $k$ 位是 $1$，那么这一位对答案的贡献是

$$
2^k sum1(n - sum1) \cdot 2
$$

逐位将贡献相加即可得到答案。

### 环能帮我们做什么

显然，如果图中存在环，那么两点间的路径及两点“距离”就不唯一了。可以绕一大圈走到一个环，然后沿着环走一圈，最后沿原路返回。

我们惊喜地发现：**除了环本身的长度，来回的路程对答案是没有贡献的。**

也就是说，我们可以选择一颗生成树，将两点在树上的距离 $dist(u, v)$，异或上这两点在原图能到达的任意一些环的长度，以得到这两点在图上所有的“距离”。

为了将两点的贡献分开计算，我们依然使用联通树的方法，预处理生成树中所有的 $d_u$ 和图中所有的环长，这时再对每一个 $d_u$ 进行如下操作：

- 异或上一些环长，使异或后的结果尽可能最小，将结果记为 $f_u$；
- 将所有的 $f_u$ 二进制拆分，像联通树做法一样，分别求贡献再求和。

但是这里有一个正确性的疑问：为何 $f_u \operatorname{xor} f_v$ 就一定是 $dist(u, v)$ 异或一些环长之后的最小可能值呢？

这里用反证法。设 $S$ 为所有环长异或得到的集合。

假设存在 $x\in S$，使得

$$ (f_u \operatorname{xor} f_v) \operatorname{xor} x < f_u\operatorname{xor} f_v. $$

设 $k$ 为 $x$ 的最高位为 $1$ 的位置。由于异或后数值变小，必有 $f_u \operatorname{xor} f_v$ 的第 $k$ 位为 $1$。

因此，$f_u, f_v$ 在第 $k$ 位不同。设 $f_u$ 的第 $k$ 位为 $0$，$f_v$ 的第 $k$ 位为 $1$。

于是 $f_u \operatorname{xor} x$ 在第 $k$ 位由 $0$ 变为 $1$，数值变大；而 $f_v \operatorname{xor} x$ 在第 $k$ 位由 $1$ 变为 $0$，数值变小。

由于 $f_v$ 是 $d_v$ 异或若干环长得到的最小值，而 $x\in S$，所以 $f_v \operatorname{xor} x$ 仍属于这一集合。这与 $f_v$ 的最小性矛盾。

故不存在这样的 $x$，即 $ f_u \operatorname{xor} f_v $ 就是两点距离异或若干环长后能得到的最小值。得证。

有了这个结论，上述做法的正确性得以保证。

### 环长和线性基

但还有两个问题：如何处理所有环长？如何得到 $f_u$？

我们只需考虑含有一条非树边的环即可。这些环可以在 DFS 找生成树时预处理。

其他的环均可通过以下方法得到：找出环中所有的非树边，然后把这些非树边对应的环长异或起来，即可得到这个环的环长。

可以把所有含有一条非树边的环的长度插入到[线性基](https://oi-wiki.org/math/linear-algebra/basis/)里，然后通过 $d_u$ 求出 $f_u$。

时间复杂度：DFS 生成树 $\text O(n + m)$，预处理线性基 $\text O(m \log w)$，计算 $f$ 数组 $\text O(n \log w)$，计算答案 $\text O(n \log w)$。总体为 $\text O((n + m) \log w)$。

空间复杂度：$\text O(n + m + \log w)$。

### 代码实现

```cpp
#include <bits/stdc++.h>
#define sint static int
#define cint const int
#define ll long long
#define sll static ll
#define cll const ll
#define pil pair<int, ll>
#define svoid static void
#define isd(x) ((x) >= '0' && (x) <= '9')
#define rep(_, start, stop) for (int _ = (start); _ <= (stop); ++_)
#define per(_, start, stop) for (int _ = (start); _ >= (stop); --_)
using namespace std; constexpr int N = 2e5; constexpr ll P = 998244353;
sint n, m, vis[N + 5]; sll val[N + 5];
static vector<pair<pil, bool>> adj[N + 5]; static stack<int> st;
sint cnt[64], tot; sll base[64], ans;
svoid add(cint u, cint v, cll w)
{ adj[u].emplace_back(make_pair(v, w), false); adj[v].emplace_back(make_pair(u, w), false); }
svoid ins(ll x)  // 线性基插入操作
{
    per(b, 61, 0)
    {
        if (x & (1ll << b))
        { if (!base[b]) { base[b] = x; return; } x ^= base[b]; } 
    }
}
svoid clear() { rep(i, 0, 61) { cnt[i] = 0; base[i] = 0; } }
svoid dfs(cint u)  // 生成树，处理环长
{
    vis[u] = 1; st.push(u); if (u <= n) { ++tot; }
    for (const pair<pil, bool>& p : adj[u])
    {
        cint v = p.first.first; cll w = p.first.second;
        if (vis[v]) { ins(val[v] ^ val[u] ^ w); continue; }
        val[v] = val[u] ^ w; dfs(v);
    }
}
sll read()
{
    ll res = 0; int c = getchar(); while (!isd(c)) { c = getchar(); }
    while (isd(c)) { res = (res << 1) + (res << 3) + c - '0'; c = getchar(); } return res;
}
svoid write(cll x) { if (x >= 10) { write(x / 10); } putchar(x % 10 + '0'); }
int main()
{
    n = read(); m = read();
    rep(i, 1, m) { cint u = read(), v = read(); cll w = read(); add(u, v, w); }
    rep(i, 1, n)
    {
        if (vis[i]) { continue; }
        tot = 0; clear(); dfs(i);
        while (!st.empty())
        {
            cint u = st.top(); st.pop();
            if (u > n) { continue; }
            ll k = val[u];
            per(j, 61, 0)
            {
                if (k & (1ll << j)) { k ^= base[j]; }
                cnt[j] += (k >> j) & 1;
            }
        }
        rep(j, 0, 61) { (ans += (ll)cnt[j] * (tot - cnt[j]) % P * ((1ll << (j + 1)) % P)) %= P; }
    } write(ans); putchar('\n');
    return 0;
}
```

### 完结撒花！٩(ˊᗜˋ)و✧*
