不删除莫队板子。可撤销并查集是不可删但可撤的好例子。

> 现有 $n$ 个点，点有点权 $a_i$。给定 $m$ 条边 $u_i \leftrightarrow v_i$，进行 $q$ 次询问，给定 $l,r$，仅保留标号 $\in [l,r]$ 的边，任取 $i,j \in [1,n]\land i\ne j$，若 $(i,j)$ 连通则权值为 $a_i \times a_j$，否则权值为 $0$，求权值期望，取模 $10^9+7$。
>
> $n,q \le 10^5$，$m \le 2\times 10^5$，2.5 秒，512 MB。

不妨求解 $\sum \limits_{i \rightsquigarrow j} a_ia_j$，除以 $n(n-1)$ 得到期望。容斥掉 $i \ne j$ 的限制变为 $\sum\limits_{x=1}^k \left(\sum\limits_{i \in C_x} a_i\right)^2-\sum\limits_{i=1}^n a_i^2$，其中 $C_1 \sim C_k$ 是连通块。

对询问莫队，并查集维护连通块权值和。加边时合并连通块，删去原贡献再算出新贡献即可。

删除是困难的，使用不删除莫队，可撤销并查集支持撤销过程即可。

:::::info[不删除莫队]

下面介绍普通莫队的不删除改造，特指 $2$ 自由度莫队。

对序列分块，特判左右端点同块的询问。将询问 $[l,r]$ 分解为 $[l,R_i] \cup [L_{i+1},r]$，其中 $[l,R_i]$ 是左侧散块，长度不超过块长 $B$。

将所有询问离线，以左端点所在块为第一关键字，右端点数值为第二关键字升序排序。

顺次扫描所有块，维护指针 $r$ 升序扫描 $L_{i+1} \to r$。对左端点落在当前块内的询问，移动 $r$ 直到询问端点。用临时指针 $l$ 降序扫描 $R_i \to l$，求出答案后删去这部分修改，删除退化为撤销。

排序规则保证了正确性，指针 $l$ 每次扩展都被撤销，$r$ 单调不降。注意不能使用奇偶性排序构造。

取 $B=\frac{n}{\sqrt{q}}$ 得最优复杂度 $O(q \log q+n\sqrt{q})$。

对于广义莫队，可以使用线段树分治，多一个 $\log$ 得到普通莫队的不删除改造。

:::::

复杂度 $O(q\log q+m\sqrt{q}\log n)$ 可以通过。

```cpp line-numbers
const int N = 2e5 + 5;
int n, m, q; 
mint a[N], ans[N];
pair<int, int> e[N];
int cnt, L[N], R[N], bel[N];

struct dsu {
    int fa[N], sz[N]; 
    mint ans, sum[N];
    void init() {
        iota(fa+1, fa+n+1, 1), fill(sz+1, sz+n+1, 1);
        copy(a+1, a+n+1, sum+1), ans = 0;
        for (int i = 1; i <= n; i++) ans += a[i]*a[i];
    }
    int find(int x) {return x == fa[x] ? x : find(fa[x]);}
    stack<int> st;
    void unite(int x, int y) {
        x = find(x), y = find(y);
        if (x == y) return;
        if (sz[x] < sz[y]) swap(x, y);
        ans -= sum[x]*sum[x] + sum[y]*sum[y];
        sz[x] += sz[y], fa[y] = x, sum[x] += sum[y];
        ans += sum[x]*sum[x], st.emplace(y);
    }
    void undo(int k) {
        while ((int)st.size() > k) {
            int y = st.top(), x = fa[y]; st.pop();
            ans -= sum[x]*sum[x];
            sum[x] -= sum[y], fa[y] = y, sz[x] -= sz[y];
            ans += sum[x]*sum[x] + sum[y]*sum[y];
        }
    }
    int step() {return st.size();}
} U;

int q0;
struct node {
    int l, r, id;
} qry[N];

mint bf(int l, int r) {
    for (int i = l; i <= r; i++) {
        auto [u, v] = e[i];
        U.unite(u, v);
    }
    mint res = U.ans;
    U.undo(0); return res;
}

void _main() {
    cin >> n >> m >> q;
    for (int i = 1; i <= n; i++) cin >> a[i];
    mint sum = 0, tot = 1LL*n*(n-1);
    for (int i = 1; i <= n; i++) sum += a[i] * a[i];
    for (int i = 1; i <= m; i++) cin >> e[i];
    const int B = m / sqrt(q) + 5;
    for (int i = 1; i <= m; i += B) {
        cnt++, L[cnt] = i, R[cnt] = min(m, i+B-1);
        fill(bel + L[cnt], bel + R[cnt] + 1, cnt);
    }
    U.init();
    for (int i = 1, l, r; i <= q; i++) {
        cin >> l >> r;
        if (bel[l] == bel[r]) {
            ans[i] = bf(l, r); continue;
        }
        qry[++q0] = {l, r, i};
    }
    sort(qry + 1, qry + q0 + 1, [](const node& a, const node& b) {
        return bel[a.l] != bel[b.l] ? bel[a.l] < bel[b.l] : a.r < b.r;
    });
    auto add = [&](int i) {U.unite(e[i].fi, e[i].se);};
    for (int b = 1, i = 1; b <= cnt; b++) {
        U.undo(0);
        for (int r = R[b]; i <= q0 && bel[qry[i].l] == b; i++) {
            auto [ql, qr, id] = qry[i];
            while (r < qr) add(++r);
            int k = U.step();
            for (int l = R[b]; l >= ql; l--) add(l);
            ans[id] = U.ans; U.undo(k);
        }
    }
    for (int i = 1; i <= q; i++) cout << (ans[i] - sum) / tot << '\n';
} 
```
