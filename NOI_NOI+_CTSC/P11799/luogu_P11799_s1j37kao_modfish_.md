下面是十分复杂且比较电波（？的 DP。我相信其他题解的会更简单，请酌情观看。

## 思路
考虑交换求和顺序：

$$\sum_{k=0}^m\sum_{i=1}^n\sum_{j=1}^n\min(a_i\oplus k,a_j\oplus k)$$

考虑内层求和如何计算。不妨考虑每个数 $i$ 的贡献。不难推得，令数列 $b_k$ 表示 $a_i\oplus k$ 构成的序列，$b_{k,i}=a_i\oplus k$。并记 $rk_{k,i}$ 表示 $b_{k,i}$ 在 $b_k$ 中大小的排名（从小往大排）。那么有：

$$
\begin{aligned}
&\sum_{i=1}^n\sum_{j=1}^n\min(a_i\oplus k,a_j\oplus k)\\=&\sum_{i=1}^n(a_i\oplus k)\times(2(n-rk_{k,i})+1))\\=&(2n+1)\sum_{i=1}^nb_{k,i}-2\sum_{i=1}^nrk_{k,i}b_{k,i}
\end{aligned}
$$

考虑建出 Trie 树在上面 DP。

我们定义一个二元组 $(k,i)$ 为一个单元，定义其权值 $\text{val}(k,i)=(2n+1)b_{k,i}-2rk_{k,i}b_{k,i}$。我们要求的即为每一个单元的权值和。

这个权值与 $i$ 的相关性不大，或者说计算一个 $i$ 的权值，不需要事先知道其余 $i$ 的权值。我们考虑将 $k$ 视作对 0-1 Trie 的每一个节点的左右子树的一种翻转方案。在一棵独立的子树内，我们计算所有可能的翻转方案中，$i$ 的权值之和，通过 DP 转移即可得到答案。

先不考虑 $m$ 的限制。设 $f_x,g_x,q_x,h_x$ 分别表示：

- $f_x$ 表示对 $x$ 这棵子树进行翻转的方案数（对于每一个 $i$ 都要计算并加和）。
- $g_x$ 表示对 $x$ 这棵子树进行翻转的所有方案中，所有 $b_{k,i}$ 的总和。
- $q_x$ 表示对 $x$ 这棵子树进行翻转的所有方案中，所有 $rk_{k,i}$ 的总和。
- $h_x$ 表示对 $x$ 这棵子树进行翻转的所有方案中，所有 $rk_{k,i}b_{k,i}$ 的总和。

下面讨论如何转移。

对于 $f_x$，显然，左右子树都会产生贡献，而左右子树是否互换会给方案翻倍。故：

$$f_x=2(f_{lc}+f_{rc})$$

对于 $g_x$，分成不翻转左右子树，与翻转左右子树两种情况进行转移：

$$g_x=(g_{lc}+g_{rc}+pw\times f_{rc})+(g_{lc}+pw\times f_{lc}+g_{rc})$$

其中 $pw$ 表示 0-1 Trie 上这一节点的二进制位值。第一个括号表示不翻转，此时右子树的左边多出来了一棵左子树，故所有单元的 $b_{k,i}$ 都多出了 $pw$，故要加上。第二个括号表示翻转，意义类似。

$q_x$ 类似于 $g_x$：

$$ q_x=(q_{lc}+q_{rc}+siz_{lc}\times f_{rc})+(q_{lc}+siz_{rc}\times f_{lc}+q_{rc})$$

其中 $siz_x$ 表示 $x$ 的子树内有多少个被插入的 $a_i$。转移原理与 $g_x$ 相同，若不翻转，右子树中每个单元的 $rk_{k,i}$ 会多出 $siz_{lc}$，所以要加上。

而 $h_x$ 较为复杂。我们先思考：假设我们要给下式中：

$$\sum rk_{k,i}b_{k,i}$$

的 $rk_{k,i}$ 与 $b_{k,i}$ 分别加上 $\Delta r$ 与 $\Delta b$，则其变为：

$$\sum rk_{k,i}b_{k,i}+\Delta r\sum b_{k,i}+\Delta b\sum rk_{k,i}+\Delta r\Delta b\sum1$$

于是根据以上原理可以导出如下转移：

$$h_x=(h_{lc}+h_{rc}+pw\times q_{rc}+siz_{lc}\times g_{rc}+pw\times siz_{lc}\times f_{rc})\\+(h_{lc}+pw\times q_{lc}+siz_{rc}\times g_{lc}+pw\times siz_{rc}\times f_{lc}+h_{rc})$$

以第一个括号为例，$h_{rc}$ 对应 $\sum rk_{k,i}b_{k,i}$，$siz_{lc}$ 对应 $\Delta r$，$pw$ 对应 $\Delta b$，$g_{rc}$ 对应 $\sum b_{k,i}$，$q_{rc}$ 对应 $\sum rk_{k,i}$，$f_{rc}$ 对应 $\sum1$。

于是转移完成了。那么问题来了，有 $m$ 的限制有如何呢？

翻转一个节点的左右子树，就是在决定 $k$ 的这一位是否为 $1$。所以只要多设一维状态即可：

设 $f_{x,0/1},g_{x,0/1},q_{x,0/1},h_{x,0/1}$。其中 $0$ 表示：当前所有翻转方案的 $k$ 均无限制；$1$ 表示：当前所有翻转方案的 $k$ **在该子树所代表的二进制位以下**是不超过 $m$ **在该子树所代表的二进制位以下**的值的。

第 $0$ 维的转移同上，第 $1$ 维的只需稍作修改，详请见代码。

因为这是在 0-1 Trie 上 DP，所以时间复杂度为 $O(n\log V)$，其中 $V$ 为值域。

## 代码

```cpp
#include <bits/stdc++.h>
#define ll long long

using namespace std;

const int maxn = 2e5 + 5, p = 998244353;

ll a[maxn], f[maxn * 40][2], g[maxn * 40][2], h[maxn * 40][2], q[maxn * 40][2];

namespace trie{
int lc[maxn * 40], rc[maxn * 40], tot = 0;
ll val[maxn * 40], siz[maxn * 40];
void update(int &x, int d, ll v){
    if(!x) x = ++ tot;
    siz[x] ++;
    if(!d){
        val[x] = v;
        return;
    }
    if((v >> d - 1) & 1) update(rc[x], d - 1, v);
    else update(lc[x], d - 1, v);
}
void DP(int x, int d, ll m){
    if(!d){
        f[x][0] = f[x][1] = siz[x], g[x][0] = g[x][1] = h[x][0] = h[x][1] = 0, q[x][0] = q[x][1] = (siz[x] * (siz[x] + 1) / 2) % p;
        return;
    }
    if(lc[x]) DP(lc[x], d - 1, m);
    if(rc[x]) DP(rc[x], d - 1, m);
    ll pw = (1ll << (ll)d - 1) % p;
    f[x][0] = (f[lc[x]][0] + f[rc[x]][0]) * 2 % p;
    g[x][0] = (g[lc[x]][0] + (g[lc[x]][0] + pw * f[lc[x]][0] % p) + (g[rc[x]][0] + pw * f[rc[x]][0] % p) + g[rc[x]][0]) % p;
    q[x][0] = (q[lc[x]][0] + (q[lc[x]][0] + siz[rc[x]] * f[lc[x]][0] % p) + (q[rc[x]][0] + siz[lc[x]] * f[rc[x]][0] % p) + q[rc[x]][0]) % p;
    h[x][0] = (h[lc[x]][0] + (h[lc[x]][0] + pw * q[lc[x]][0] % p + siz[rc[x]] * g[lc[x]][0] % p + pw * siz[rc[x]] % p * f[lc[x]][0] % p) + (h[rc[x]][0] + pw * q[rc[x]][0] % p + siz[lc[x]] * g[rc[x]][0] % p + pw * siz[lc[x]] % p * f[rc[x]][0]) + h[rc[x]][0]) % p;
    if((m >> d - 1) & 1){
        f[x][1] = (f[lc[x]][0] + f[rc[x]][0]) % p;
        f[x][1] = (f[x][1] + f[lc[x]][1] + f[rc[x]][1]) % p;
        g[x][1] = (g[lc[x]][0] + (g[rc[x]][0] + pw * f[rc[x]][0] % p)) % p;
        g[x][1] = (g[x][1] + (g[lc[x]][1] + pw * f[lc[x]][1] % p) + g[rc[x]][1]) % p;
        q[x][1] = (q[lc[x]][0] + (q[rc[x]][0] + siz[lc[x]] * f[rc[x]][0] % p)) % p;
        q[x][1] = (q[x][1] + (q[lc[x]][1] + siz[rc[x]] * f[lc[x]][1] % p) + q[rc[x]][1]) % p;
        h[x][1] = (h[lc[x]][0] + (h[rc[x]][0] + pw * q[rc[x]][0] % p + siz[lc[x]] * g[rc[x]][0] % p + pw * siz[lc[x]] % p * f[rc[x]][0] % p)) % p;
        h[x][1] = (h[x][1] + (h[lc[x]][1] + pw * q[lc[x]][1] % p + siz[rc[x]] * g[lc[x]][1] % p + pw * siz[rc[x]] % p * f[lc[x]][1] % p) + h[rc[x]][1]) % p;
    }else{
        f[x][1] = (f[lc[x]][1] + f[rc[x]][1]) % p;
        g[x][1] = (g[lc[x]][1] + (g[rc[x]][1] + pw * f[rc[x]][1] % p)) % p;
        q[x][1] = (q[lc[x]][1] + (q[rc[x]][1] + siz[lc[x]] * f[rc[x]][1] % p)) % p;
        h[x][1] = (h[lc[x]][1] + (h[rc[x]][1] + pw * q[rc[x]][1] % p + siz[lc[x]] * g[rc[x]][1] % p + pw * siz[lc[x]] % p * f[rc[x]][1] % p)) % p;
    }
}
}

int main(){
    int n;
    ll m;
    scanf("%d %lld", &n, &m);
    int rt = 0;
    for(int i = 1; i <= n; i ++){
        scanf("%lld", &a[i]);
        trie::update(rt, 32, a[i]);
    }
    trie::DP(rt, 32, m);
    ll ans = (g[rt][1] * (2 * n + 1) % p + p - h[rt][1] * 2 % p) % p;
    printf("%lld\n", ans);
    return 0;
}
```
