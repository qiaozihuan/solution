感觉这题好难啊，为啥才蓝题。

---

首先一个点的度数可能很大，但是选一个根节点之后每个点的父亲都是唯一的，而我们修改的 $d_k$ 又很小，这启示我们在修改节点的祖先处打标记，询问时候直接枚举祖先统计。

于是设 $f(u,i)$ 代表这样一个标记：将 $u$ 子树里和 $u$ 距离恰好为 $i$ 的点权乘上 $f(u,i)$。询问的时候直接跳 $40$ 个祖先算这个值就好了。考虑修改怎么做。

我们考虑被修改影响到的一个节点 $v$，不妨枚举 $u,v$ 的 LCA，设为 $w$，显然需要被枚举的 $w$ 不超过 $40$ 个。被修改的节点 $v$ 满足 $\text{dis}(w,v) \le d-\text{dis}(u,w)$，并且它应当在 $w$ 的子树里，且不在 $w$ 和 $u$ 路径上 $w$ 的儿子的子树里。设这个儿子为 $s$（事实上这个思想和点分树是类似的？）。

因此我们在 $f(w,0 \le i \le d-\text{dis}(w,v))$ 处打乘法标记，在 $f(s,0 \le i \le d-\text{dis}(w,v)-1)$ 处打除法标记。但是我们发现这样的复杂度是爆炸的，而且模数还可能没有逆元。

考虑在 $f(s,0 \le i \le d-\text{dis}(w,v)-1)$ 处打除法标记相当于是在 $f(s,0 \le i \le d-\text{dis}(s,v)-2)$ 处打除法标记，于是它会和原有的 $f(s,0 \le i \le d-\text{dis}(s,v))$ 的乘法标记抵消，只留下 $f(s,d-\text{dis}(s,v)-1))$ 和 $f(s,d-\text{dis}(s,v))$ 处的乘法标记。因此我们消掉了除法，并且只留下了两个单点的乘法，这样复杂度就不爆炸了！

最终我们在 $O(n+qd)$ 的复杂度解决了这一问题。

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
int n, m, P;
struct Edge {
    int to, next;
} e[400005];
int head[200005], len;
void Insert(int u, int v) {
    e[++len] = { v, head[u] };
    head[u] = len;
}
ll w[200005], f[200005][45];
int prt[200005];
void Prework(int u, int fa) {
    prt[u] = fa;
    for (int i = head[u]; i; i = e[i].next) {
        int v = e[i].to;
        if (v == fa) continue;
        Prework(v, u);
    }
}
int main() {
    scanf("%d%d", &n, &P);
    for (int i = 1; i < n; i++) {
        int u, v; scanf("%d%d", &u, &v);
        Insert(u, v); Insert(v, u);
    }
    Prework(1, 0);
    for (int i = 1; i <= n; i++) {
        scanf("%lld", w + i);
        for (int j = 0; j <= 40; j++) f[i][j] = 1;
    }
    scanf("%d", &m);
    while (m--) {
        int tp; scanf("%d", &tp);
        if (tp == 1) {
            int x, y; ll v;
            scanf("%d%d%lld", &x, &y, &v);
            while (x && ~y) {
                if (prt[x] && y > 1) f[x][y] = f[x][y] * v % P, f[x][y - 1] = f[x][y - 1] * v % P;
                else for (int i = 0; i <= y; i++) f[x][i] = f[x][i] * v % P;
                x = prt[x]; y--;
            }
        }
        else {
            int x; scanf("%d", &x);
            ll res = w[x];
            for (int i = 0; x && i <= 40; i++) {
                res = res * f[x][i] % P;
                x = prt[x];
            }
            printf("%lld\n", res);
        }
    }
    return 0;
}
```
