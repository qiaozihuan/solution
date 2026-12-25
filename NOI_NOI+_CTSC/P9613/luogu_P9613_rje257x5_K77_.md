## P9613 [CERC2019] K==S 题解

### 题意

给定 $Q$ 个由小写字母组成的禁用短语，求长度为 $N$ 的字符串中，不包含任何禁用短语作为子串的字符串数量。答案对 $10^9+7$ 取模。

数据范围：$1 \le N \le 10^9$，$1 \le Q \le 100$，$\sum |S_i| \le 100$。

### 分析

#### 1. 建 AC 自动机

将每个禁用短语插入 Trie 树，并构建 fail 指针。在构建过程中，如果一个节点通过 fail 链能到达某个禁用短语的结尾，那么该节点也应被标记为危险节点（`bad`）。在转移时，任何时刻都不应进入危险节点。

#### 2. 朴素 DP 与矩阵优化

设 $dp_{\ell}[v]$ 表示长度为 $\ell$ 的合法字符串，当前在 AC 自动机的状态 $v$（$v$ 安全）的方案数。初始 $dp_0[0] = 1$（根节点）。转移时，枚举字符 $c$，从 $u$ 走到 $v = trie[u][c]$，若 $v$ 安全则累加：
$$
dp_{\ell}[v] = \sum_{u \text{ 安全}} dp_{\ell-1}[u] \cdot [trie[u][c] = v]。
$$

由于 $N$ 最大可达 $10^9$，直接 DP 不可行。注意到该转移只依赖上一层状态，且状态总数 $sz \le 101$（Trie 节点数不超过模式串总长度加一），因此可以使用矩阵快速幂加速。

定义矩阵 $M \in \mathbb{Z}^{sz \times sz}$，其中
$$
M[v][u] = 
\begin{cases}
1 & \text{若从 } u \text{ 通过某字符可到达 } v \text{ 且 } u,v \text{ 均安全} \\
0 & \text{否则}
\end{cases}
$$
则状态向量满足 $\mathbf{V}_{\ell} = M \cdot \mathbf{V}_{\ell-1}$。于是 $\mathbf{V}_{N} = M^N \cdot \mathbf{V}_0$，其中 $\mathbf{V}_0$ 仅有 $\mathbf{V}_0[0]=1$。最终答案为 $\sum_{v \text{ 安全}} \mathbf{V}_N[v]$。

#### 3. 正确性

AC 自动机的状态转移与字符串一一对应，且危险状态代表出现了禁用短语，必须避免。

转移矩阵的每个元素只取 $0$ 或 $1$（因为每个字符对应一条边，边是唯一的）。矩阵乘法等同于 DP 的一步转移。

矩阵快速幂将 $N$ 次转移压缩到 $O(\log N)$ 次矩阵乘法，在 $sz$ 很小的情况下高效可行。

### 复杂度分析

- 构建 AC 自动机：$O(\sum |S_i| \cdot |\Sigma|)$，其中 $|\Sigma|=26$。
- 矩阵快速幂：矩阵大小为 $sz \times sz$，时间复杂度 $O(sz^3 \log N)$。
- 总复杂度 $O(sz^3 \log N)$，空间 $O(sz^2)$。



### 代码实现

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const ll mod=1000000007;
const ll maxn=1e6+5;
int trie[maxn][30],fail[maxn];
int cnt;
int bad[maxn];
void insert(string s) {
    ll now=0;
    for (char c:s) {
        ll ch=c-'a';
        if (!trie[now][ch]) trie[now][ch]=++cnt;
        now=trie[now][ch];
    }
    bad[now]=1;
}
void build() {
    queue<ll> q;
    for (ll i=0;i<26;i++) if (trie[0][i]) q.push(trie[0][i]);
    while (!q.empty()) {
        ll now=q.front();q.pop();
        bad[now]|=bad[fail[now]];
        for (ll i=0;i<26;i++) {
            if (trie[now][i]) {
                fail[trie[now][i]]=trie[fail[now]][i];
                q.push(trie[now][i]);
            }
            else trie[now][i]=trie[fail[now]][i];
        }
    }
}
struct nd {
    ll n;
    vector<vector<ll>> a;
    nd(ll _n) {
        n=_n;
        a.resize(n,vector<ll>(n,0));
    }
    nd operator * (const nd &b) const {
        nd res(n);
        for (ll i=0;i<n;i++)
            for (ll k=0;k<n;k++) if (a[i][k])
                for (ll j=0;j<n;j++) if (b.a[k][j])
                    res.a[i][j]=(res.a[i][j]+a[i][k]*b.a[k][j])%mod;
        return res;
    }
};
nd qpow(nd a,ll b) {
    nd res(a.n);
    for (ll i=0;i<a.n;i++) res.a[i][i]=1;
    while (b) {
        if (b&1) res=res*a;
        a=a*a;b>>=1;
    }
    return res;
}
void solve() {
    ll n,m;
    cin>>n>>m;
    for (ll i=1;i<=m;i++) {
    	ll L;cin>>L;
        string s;cin>>s;
		insert(s);
    }
    build();
    ll sz=cnt+1;
    nd M(sz+1);
    for (ll u=0;u<sz;u++) {
        if (bad[u]) continue;
        ll sum=0;
        for (ll c=0;c<26;c++) {
            ll v=trie[u][c];
            if (!bad[v]) M.a[v][u]++;
        }
    }
    M=qpow(M,n);
    ll ans=0;
    for (int v=0;v<sz;v++) {
        if (!bad[v]) ans=(ans+M.a[v][0])%mod;
    }
    cout<<ans<<endl;
}
int main() {
    ios::sync_with_stdio(0);
    ll t=1;
    while (t--) solve();
}
```

### 参考资料

- 本文的模板参考了 [AC自动机+矩阵快速幂优化DP](https://www.cnblogs.com/blogofacceptedK77/p/22320831)。
