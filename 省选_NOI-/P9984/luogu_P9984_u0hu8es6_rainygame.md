给一个 $O(n\alpha(n))$ 而且特别好写的做法！

首先发现这个算法实际上就是 Prim。注意到边权互不相同，所以 MST 是唯一的。所以只需要考虑这个 MST 即可。

这个 Prim 做法很难优化，考虑转换成 Kruskal。计算一条边对于每个节点的贡献。假设这条边是第 $i$ 条，连接了 $(u,v)$，那么对于目前 $u$ 所在的连通块，它们 Prim 的过程必定先经过所有本连通块的节点，再经过第 $i$ 条边，再通过 $v$ 走到 $v$ 所在连通块。所以设 $x,y$ 分别为 $u,v$ 连通块中的某个点，$siz$ 表示连通块大小，$v$ 和 $v^\prime$ 分别表示合并前后权值，那么有：

$$
\begin{aligned}
v^\prime_x &= 10^{siz_v}v_x+10^{siz_v-1}i+v_v\\
v^\prime_y &= 10^{siz_u}v_y+10^{siz_u-1}i+v_u
\end{aligned}
$$

考虑带权并查集，对于一次合并，先给两边都打上加法和乘法标记。然后将 $x$ 的标记统一成 $y$ 的标记，最后再合并。

对于统一标记这个过程，令 $a_1,b_1$ 分别表示 $y$ 的加法和乘法标记，$a_2,b_2$ 分别表示 $x$ 的**原**加法和乘法标记，那么统一后的标记 $a_3,b_3$ 需要满足：

$$
\begin{aligned}
a_1a_3&=a_2\\
b_3a_1+b_1&=b_2
\end{aligned}
$$

解得：

$$
\begin{aligned}
a_3&=\frac{a_2}{a_1}\\
b_3&=\frac{b_2-b_1}{a_1}
\end{aligned}
$$

> 因为 $a_1$ 形如 $10^k$，所以只需要维护 $10^k$ 及其逆元即可，不需要 $O(\log V)$ 计算。同时这也保证了 $a_1$ 不是 $10^9+7$ 的倍数。

路径压缩也是个问题。现在的并查集不保证根的标记为 $\times10^0+0$，所以不能按照普通带权并查集的方式。对于可能重复添加根标记的问题，需要特判如果父亲就是连通块的根，就不更新标记。最后计算值时再统计父亲的标记。注意需要特判是否为并查集的根。最终时间复杂度 $O(n\alpha(n))$。

代码：

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
#define MAXN 200005
#define pw(x) ((x) >= 0 ? p[x] : pinv[-(x)])
#define val(x) ((x) == find(x) ? b[x] : (b[x]*pw(a[f[x]])+b[f[x]])%MOD)
const int MOD(1e9+7);
const int inv10(700000005);

int n, m;
int f[MAXN], siz[MAXN], p[MAXN], pinv[MAXN], a[MAXN], b[MAXN];

int find(int x){
    if (x ^ f[x]){
        int tp(f[x]); f[x] = find(f[x]); if (tp == f[x]) return f[x];
        a[x] += a[tp]; b[x] = (b[x]*pw(a[tp])+b[tp])%MOD;
    }
    return f[x];
}

signed main(){
    ios::sync_with_stdio(false);
    cin.tie(0); cout.tie(0);

    cin >> n >> m; iota(f+1, f+n+1, 1); for (int i(1); i<=n; ++i) siz[i] = 1;
    p[0] = pinv[0] = 1; for (int i(1); i<=n; ++i) p[i] = p[i-1]*10%MOD, pinv[i] = pinv[i-1]*inv10%MOD;
    for (int i(1), u, v; i<=m; ++i){
        cin >> u >> v; int fu(find(u)), fv(find(v)); if (fu == fv) continue; if (siz[fu] > siz[fv]) swap(fu, fv), swap(u, v);
        int valu(val(u)), valv(val(v));
        a[fu] += siz[fv]; b[fu] = (b[fu]*pw(siz[fv])+i*pw(siz[fv]-1)+valv) % MOD;
        a[fv] += siz[fu]; b[fv] = (b[fv]*pw(siz[fu])+i*pw(siz[fu]-1)+valu) % MOD;
        b[fu] = ((b[fu]-b[fv]+MOD)*pw(-a[fv])) % MOD; a[fu] -= a[fv]; siz[f[fu]=fv] += siz[fu];
    }
    for (int i(1); i<=n; ++i) cout << val(i) << '\n';

    return 0;
}
```
