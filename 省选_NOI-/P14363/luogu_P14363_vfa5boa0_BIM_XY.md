考场想的垃圾做法，0人和我一样

# 题解

首先想到将同一位的 $s_i$ 和 $t_i$ 压成一个字符，于是发现问题几乎转成了模式串字串计数，于是建 AC 自动机

先判掉 $|S|\neq|T|$ 的情况，设 $L=|S|$， $ok1_i,ok2_i$ 分别表示是否满足 $S[1..i]=T[1..i]$ 与 $S[i..L]=T[i..L]$

在 AC 自动机上走，走到第 $i$ 位，$u$ 为走到的节点，$v$ 为最长的 $u$ 在 fail 树上的祖先，满足 $\lnot ok1_{i-len_v}$ （$len_i$ 表示 $i$ 节点对应的串长），答案即为 fail 树上 $u$ 到 $v$ 路径（不含 $v$）单词节点个数

不要对于每个 $u$ 找 $v$ 而是同时对 $u,v$ 走指针，用 hash 来村 trie 树儿子，复杂度为串总长（不知道为什么1楼说要乘以字符集大小）

**注：用 std::unordered_map 可能被卡常，建议手写 hash**

# 题外话
1. 为什么所有人都觉得 T2 简单 T3 难，我的 T2 拥有高贵的 $\le32$ 分
2. 发现在串总长不变的情况下 $n,q$ 变大就会变慢，求解答
3. 考场上自造极限数据跑出 1.3s，卡了超过 1h 的时间卡常（也导致没时间想 T2 部分分），考完后才发现是因为我加了 -fsanitize=undefined

# code
```cpp
#include <bits/stdc++.h>
typedef long long ll;
const int N = 5e6 + 10, V = N + 13;
std::vector <int> ch[N], e[N];
int fail[N], cnt[N], n, q, tot, fa[N], fa_w[N], dep[N];
int id (char x, char y) { return (x - 'a') * 26 + (y - 'a'); }
int head[V], nex[N], fir[N], sec[N], val[N], top;
int hash (int x, int y) { return (x * 400 % V + y + 1145) % V; }
int find (int x, int y) {
    int H = hash (x, y) % V;
    for (int i = head[H]; i; i = nex[i])
        if (fir[i] == x && sec[i] == y)
            return val[i];
    return 0;
}
void modify (int x, int y, int z) {
    int H = hash (x, y) % V;
    nex[++top] = head[H];
    head[H] = top, val[top] = z, fir[top] = x, sec[top] = y;
}
char s[N], t[N];
std::queue <int> Q;
bool ok1[N], ok2[N];
void dfs (int u) { for (int v : e[u]) cnt[v] += cnt[u], dfs (v); }
int main () {
    scanf ("%d%d", &n, &q);
    for (int i = 1; i <= n; i++) {
        scanf (" %s %s ", s + 1, t + 1);
        int len = strlen (s + 1), u = 0;
        for (int i = 1; i <= len; i++) {
            int w = id (s[i], t[i]);
            if (!find (u, w)) {
                modify (u, w, ++tot);
                fa[tot] = u, fa_w[tot] = w, dep[tot] = dep[u] + 1;
                ch[u].push_back (tot);
                // printf ("%d %d %d\n", u, tot, w);
            }
            u = find (u, w);
        }
        cnt[u]++;
    }
    for (int v : ch[0]) Q.push (v);
    while (Q.size ()) {
        int u = Q.front ();
        Q.pop ();
        int x = fail[fa[u]], w = fa_w[u], y = find (x, w);
        while (x && !y) x = fail[x], y = find (x, w);
        if (y) fail[u] = y;
        if (!fa[u]) fail[u] = 0;
        for (int v : ch[u]) Q.push (v);
    }
    // for (int i = 0; i <= tot; i++) printf ("%d %d\n", i, fail[i]);
    // printf ("\n");
    for (int i = 1; i <= tot; i++) e[fail[i]].push_back (i);
    dfs (0);
    // for (int i = 1; i <= tot; i++) printf ("%d ", cnt[i]);
    // printf ("\n");
    for (int i = 1; i <= q; i++) {
        scanf (" %s %s ", s + 1, t + 1);
        ll ans = 0;
        int len1 = strlen (s + 1), len2 = strlen (t + 1);
        if (len1 != len2) {
            printf ("0\n");
            continue;
        }
        int len = len1;
        ok1[0] = ok2[len + 1] = 1;
        for (int i = 1; i <= len; i++) ok1[i] = ok1[i - 1] && (s[i] == t[i]);
        for (int i = len; i >= 1; i--) ok2[i] = ok2[i + 1] && (s[i] == t[i]);
        for (int i = 1, u = 0, v = 0; i <= len; i++) {
            int w = id (s[i], t[i]);
            while (!find (u, w) && u) u = fail[u];
            if (find (u, w)) u = find (u, w);
            while (!find (v, w) && v) v = fail[v];
            if (find (v, w)) v = find (v, w);
            while (ok1[i - dep[v]] && v) v = fail[v];
            if (ok2[i + 1]) ans += (cnt[u] - cnt[v]);
        }
        printf ("%lld\n", ans);
    }
    return 0;
}
```
