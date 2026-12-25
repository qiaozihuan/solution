好难。

用总方案数减去满足 $m$ 个限制的方案数。考虑一个暴力的树形 dp，设 $f_{u,S}$ 表示 $u$ 向祖先的 4 个点构成的数是 $S$（不含 $u$），$u$ 子树内的点的方案数。记录 $S$ 是为了保证 $u$ 不违反限制。转移比较显然，先合并子树，容易做到 $O(n|\Sigma|^{P-1})$，$P=5,|\Sigma|=10$。也许洛谷可以过，但是 USACO 官方题解写的说这个过不了。

模拟赛给了 $m\le 15$ 的一档分，容易想到容斥。考虑子集反演，如果钦定违反 $k$ 个限制，贡献系数就是 $(-1)^k$。这样可以做到 $O(m2^m)$。

接着容斥的思路，考虑带着容斥系数树形 dp，状态仍然是 $f_{i,S}$，但是可能的 $S$ 只有很少。因为这个 $S$ 的作用是用来判断能否钦定这个 $u$ 不合法（因为钦定子树的点不合法会确定子树点的祖先，有可能导致这个点无法违反限制），所以其实只需要记录，由 $u$ 子树内钦定的不合法的点所决定的从 $u$ 的父亲开始往上若干个点填什么值。限制一共有 $m$ 个，每个最多对上面 5 个点有限制，所以状态数是 $n+5m$ 的。因此，$S$ 一定是 $u$ 的祖先到根所填的数形成的字符串的一个前缀，当然也可以是空串。

转移就是合并子树的过程。发现直接合并子树一定是要枚举 $u$ 的 $S$ 和 $v$ 的 $T$，判断是否合法，然后类似背包去方案数相乘合并。但是这个复杂度是有可能变成平方的。考虑用 trie 去维护每一个 $f_u$。将对应的 $S$ 插入 trie。为了方便，设 $g_S$（$g$ 是一个 trie）表示和 $f_{u,S}$ 类似的状态，但是这里的 $S$ 把 $u$ 也记录上。这样一组 $(S,T)$ 合法就要求 $S$ 是 $T$ 的前缀或 $T$ 是 $S$ 的前缀。初始把 $u$ 的限制插入 trie，对应节点的 dp 值设为 $-1$，根节点 dp 值设为 $1$。转移就是两者乘积贡献到 $S,T$ 中长度更长的那个对应的状态。这个是可以用 trie 合并维护的，为保证合并的复杂度，当一边不存在时不能递归。此时要对另一边子树乘，类似线段树打 tag 即可。

$f_u$ 要求不包含 $u$，把 $f_u$ 设成 $g_u$ 的根的所有儿子合并起来的 trie 就行了。最后只没考虑子树对 $u$ 没有限制的时候 $u$ 的方案数，对 $f_u$ 根节点加上 $g$ 的根节点乘 $10$ 的结果即可。时间复杂度 $O(|\Sigma|(n+mP))$。

```cpp
#include <bits/stdc++.h>
using namespace std;

namespace z {

#define int long long
const int N = 5e5 + 5, mod = 1234567;
vector<int> p[N];
int n, m, cnt, f[N], rt[N], ch[N][11], tag[N];
vector<string> v[N];
void add(int &x, int y) {
    x += y;
    if(x >= mod) x -= mod;
}
void ins(int p, string s) {
    for(auto c : s) {
        if(!ch[p][c - '0']) ch[p][c - '0'] = ++cnt, tag[cnt] = 1;
        p = ch[p][c - '0'];
    }
    f[p] = mod - 1; // -1
}
void app(int u, int x) {
    f[u] = f[u] * x % mod;
    tag[u] = tag[u] * x % mod;
}
void pd(int u) {
    for(int i = 0; i < 10; i++) 
        if(ch[u][i]) app(ch[u][i], tag[u]);
    tag[u] = 1;
}
int merge1(int x, int y, int sx, int sy) {
    if(x > y) swap(x, y), swap(sx, sy);
    if(!y) return 0;
    if(!x) {
        app(y, sx);
        return y;
    }
    int sum = mod - sx * sy % mod;
    pd(x); pd(y);
    add(sx, f[x]); add(sy, f[y]); 
    add(sum, sx * sy % mod);
    for(int i = 0; i < 10; i++) ch[x][i] = merge1(ch[x][i], ch[y][i], sx, sy);
    f[x] = sum;
    return x;
}
int merge2(int x, int y) {
    if(!x || !y) return x + y;
    pd(x); pd(y);
    for(int i = 0; i < 10; i++) ch[x][i] = merge2(ch[x][i], ch[y][i]);
    add(f[x], f[y]);
    return x;
}
void dfs(int u) {
    for(auto v : p[u]) dfs(v);
    f[rt[u] = ++cnt] = 1; tag[cnt] = 1;
    for(auto s : v[u]) ins(rt[u], s);
    for(auto v : p[u]) rt[u] = merge1(rt[u], rt[v], 0, 0);
    int tmp = 0;
    for(int i = 0; i < 10; i++) tmp = merge2(tmp, ch[rt[u]][i]);
    if(!tmp) tag[tmp = ++cnt] = 1;
    f[tmp] = (f[rt[u]] * 10 + f[tmp]) % mod;
    rt[u] = tmp;
}
void main() {

    ios::sync_with_stdio(false);
    cin.tie(nullptr);cout.tie(nullptr);
    for(int i = 0; i < N; i++) tag[i] = 1;
    cin >> n >> m;
    for(int i = 2; i <= n; i++) {
        int x; cin >> x;
        p[++x].push_back(i);
    }
    for(int i = 1, x; i <= m; i++) {
        string s; cin >> x >> s;
        v[++x].push_back(s);
    }
    dfs(1);
    int ans = 1;
    for(int i = 1; i <= n; i++) ans = ans * 10 % mod;
    cout << (ans - f[rt[1]] + mod) % mod << '\n';

}

#undef int

}


int main()
{
    z::main();
    return 0;
}
```
