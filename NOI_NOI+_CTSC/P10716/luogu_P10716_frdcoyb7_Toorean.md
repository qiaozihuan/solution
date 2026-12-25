> 给出字符串 $S$，每次询问给出 $(i,k)$，求在 $S[1,i]$ 不重地出现至少 $k$ 次的 border $A$ 个数。

这个 $A$ 必然是 $S$ 的某个前缀，而长度为 $k$ 的前缀在 $S$ 的不重的出现次数至多是 $\left\lfloor \dfrac nk\right\rfloor$，一共有 $\sum\limits_{i=1}^n\left\lfloor \dfrac ni\right\rfloor\approx n\ln n$ 个状态。每次取越靠前的出现位置，答案一定不劣。因此考虑维护出每个前缀出现的位置。初始集合都是 $S_i=\{i\}$，在失配树上启发式合并即可，复杂度 2log。

下面讨论如何求解答案。对于前缀 $S[1,i]$ 的最长 border，合法的 $A$ 只能在其于失配树到根的链上。另外，若一个 border 已经满足答案，那么其到根上的所有 border 也满足答案。于是考虑找到最深的满足出现次数 $\ge k$ 的 border，该 border 在失配树上的深度即所求，可以直接倍增加上二分实现。

::::info[code]
```cpp
#include <set>
#include <vector>
#include <cstring>
#include <iostream>
#include <algorithm>

using namespace std;

const int N = 2e5 + 10;

int n;
char s[N];
int nxt[N], dep[N], fa[20][N];
vector <int> g[N];
vector <int> in[N];
set <int> ok[N];

void dfs (int u) {
    for (int i = 1; i <= 17; i ++) fa[i][u] = fa[i - 1][ fa[i - 1][u] ];
    auto& bec = ok[u];
    for (const auto& v : g[u]) {
        fa[0][v] = u; dep[v] = dep[u] + 1;
        // fprintf (stderr, "%d from %d\n", v, u);
        dfs (v);
        if (ok[v].size () > bec.size ()) swap (ok[v], bec);
        for (auto& x : ok[v]) bec.insert (x);
    }
    if (!u) return ;
    int cnt = 0; 
    auto it = bec.begin ();
    while (it != bec.end ()) {
        in[u].push_back (*it);
        it = bec.lower_bound (*it + u);
    }
}

int main (void) {

    scanf ("%d", &n);
    scanf ("%s", s + 1);
    for (int i = 1; i <= n; i ++) ok[i].insert (i);
    for (int i = 2; i <= n; i ++) {
        int j = nxt[i - 1];
        while (j && s[j + 1] != s[i]) j = nxt[j];
        if (s[j + 1] == s[i]) nxt[i] = ++ j;
    }
    for (int i = 1; i <= n; i ++) g[nxt[i]].push_back (i);

    dfs (0);

    // for (int i = 1; i <= n; i ++) {
    //     fprintf (stderr, "for %d: ", i);
    //     for (auto [x,y] : in[i]) fprintf (stderr, "(%d, %d) ", x, y);
    //     fprintf (stderr, "\n");
    // }

    auto getrank = [&](int pos, int x) {
        if (pos >= in[x].back ()) return (int)in[x].size ();
        // if (it == in[x].end ()) return (int)in[x].size ();os, x, it -> second - 1);
        int SB = upper_bound (in[x].begin (), in[x].end (), pos) - in[x].begin ();
        return SB;
    };

    auto getfa = [&](int ed, int u, int k) {
        // fprintf (stderr, "now queried [%d, %d, %d]\n", ed, u, k);
        if (!u) return 0;
        if (getrank (ed, u) >= k) return u;
        for (int i = 17; ~i; i --) if (fa[i][u] && getrank (ed, fa[i][u]) < k) u = fa[i][u]; 
        // fprintf (stderr, "found %d last.\n", fa[0][u]);
        return fa[0][u];
    };

    int q; scanf ("%d", &q);
    while (q --) {
        int i, k;
        scanf ("%d%d", &i, &k);
        if (k == 1) printf ("1\n"); 
        else printf ("%d\n", dep[ getfa (i, nxt[i], k) ]);
    }

    return 0;
}
```
::::
