
不是很难的套路乱炖题。

---

要求出现次数，故先建出所有 $s_i$ 的 ACAM，将每个字符串权值挂到其在字典树的终止节点上。

先考虑暴力怎么做。直接将询问的 $S$ 放到 Trie 图上跑，将求 $v_i$ 转化成 fail 树的子树和，然后就能求得每个 $s_i$ 的 $cnt_i\times v_i$。这样时间复杂度是 $O(\sum|S|(n+L))$ 的。

观察 $cnt_i$，发现对于一次询问，不同的 $cnt_i$ 只有 $O(|S|)$ 种。具体地，设 $S$ 在 Trie 图上匹配经过的节点集合为 $T$，建出 fail 树上点集 $T$ 的虚树。那么对于 $u\in T$ 及其虚树上父亲 $fa_u$，fail 树路径 $(u,fa_u)$ 中的所有节点除了 $fa_u$ 以外，所有点的子树和（即 $cnt_i$）都是相同的。

这样就把 fail 树剖成了 $O(|S|)$ 祖孙链，每条链的 $cnt_i$ 相同。二分第 $k$ 大的值 $x$，然后就是祖孙链上查询 $cnt_i\times v_i\ge x$ 即 $v_i\ge\left\lceil\frac{x}{cnt_i}\right\rceil$ 的 $v_i$ 个数。因为事先将权值挂在了节点上，所以直接树上主席树即可。

时间复杂度 $O(L\log V+\sum(|S|\log|S|+|S|\log|S|\log|V|))$。

```cpp
#include <bits/stdc++.h>
const int M = 1e5 + 10, L = 5e5 + 10;
const int LIM = 1000;

int _lg2[L];
inline void calc() {
    _lg2[0] = -1;
    for (int i = 1; i < L; i++) _lg2[i] = _lg2[i >> 1] + 1;
}

char str[L];
int n, m, val[M], qwq[L];

std::vector<int> vec[L];
int ch[L][26], fail[L], lst[L], tot = 1;
inline int Insert(char* str) {
    int len = strlen(str), cur = 1;
    for (int i = 0; i < len; i++) {
        int x = str[i] - 'a';
        if (!ch[cur][x]) ch[cur][x] = ++tot;
        cur = ch[cur][x];
    }
    lst[cur]++;
    return cur;
}

std::vector<int> g[L];
inline void Build() {
    std::queue<int> q;
    for (int i = 0; i < 26; i++) ch[0][i] = 1;
    q.push(1);
    while (!q.empty()) {
        int u = q.front(); q.pop();
        for (int i = 0; i < 26; i++) {
            if (!ch[u][i])
                ch[u][i] = ch[fail[u]][i];
            else
                fail[ch[u][i]] = ch[fail[u]][i], q.push(ch[u][i]);
        }
    }
    for (int i = 2; i <= tot; i++) g[fail[i]].push_back(i);
}

const int Sz = L * 30;
int lc[Sz], rc[Sz], sum[Sz], rt[L], cntnode = 0;
inline void Pushup(int k) {
    sum[k] = sum[lc[k]] + sum[rc[k]];
}
inline void Add(int& k, int p, int l, int r, int x, int v) {
    k = ++cntnode;
    lc[k] = lc[p], rc[k] = rc[p], sum[k] = sum[p] + v;
    if (l == r) return;
    int mid = (l + r) >> 1;
    if (x <= mid) Add(lc[k], lc[p], l, mid, x, v);
    else Add(rc[k], rc[p], mid + 1, r, x, v);
}
inline int Ask(int k, int l, int r, int L, int R) {
    if (L > R || !k) return 0;
    if (L <= l && r <= R) return sum[k];
    int mid = (l + r) >> 1;
    if (R <= mid) return Ask(lc[k], l, mid, L, R);
    if (L > mid)  return Ask(rc[k], mid + 1, r, L, R);
    return Ask(lc[k], l, mid, L, R) + Ask(rc[k], mid + 1, r, L, R);
}

int dfn[L], st[L][20], idx;
#define Min(u, v) (dfn[u] < dfn[v] ? u : v)
inline void Build_ST() {
    for (int k = 1; (1 << k) <= tot; k++)
        for (int i = 1; i + (1 << k) - 1 <= tot; i++)
            st[i][k] = Min(st[i][k - 1], st[i + (1 << (k - 1))][k - 1]);
}
inline int LCA(int u, int v) {
    if (u == v) return u;
    if ((u = dfn[u]) > (v = dfn[v])) std::swap(u, v);
    int k = _lg2[v - u++];
    return Min(st[u][k], st[v - (1 << k) + 1][k]);
}
inline void dfs(int u, int f) {
    rt[u] = rt[f];
    for (int v : vec[u]) Add(rt[u], rt[u], 0, LIM, v, 1);
    st[dfn[u] = ++idx][0] = f;
    for (int v : g[u]) dfs(v, u);
}

int dp[L], fa[L];
std::vector<int> t[L], A, B;
inline bool cmp(int A, int B) {
    return dfn[A] < dfn[B];
}
inline void VirtualTree() {
    std::sort(A.begin(), A.end(), cmp), B.push_back(A.front());
    for (int i = 1; i < (int)(A.size()); i++)
        B.push_back(LCA(A[i - 1], A[i])), B.push_back(A[i]);
    std::sort(B.begin(), B.end(), cmp);
    B.erase(std::unique(B.begin(), B.end()), B.end());
    for (int x : B) t[x].clear();
    for (int i = 1; i < (int)(B.size()); i++)
        t[LCA(B[i - 1], B[i])].push_back(B[i]);
}
inline void Dfs(int u, int f) {
    fa[u] = f;
    for (int v : t[u]) Dfs(v, u), dp[u] += dp[v];
}
inline int calc(int lim) {
    int ret = 0;
    for (int x : B) {
        if (!fa[x]) continue;
        if (lim % dp[x] == 0)
            ret += Ask(rt[x], 0, LIM, lim / dp[x], LIM) - Ask(rt[fa[x]], 0, LIM, lim / dp[x], LIM);
        else
            ret += Ask(rt[x], 0, LIM, lim / dp[x] + 1, LIM) - Ask(rt[fa[x]], 0, LIM, lim / dp[x] + 1, LIM);
    }
    return ret;
}

int tmp[L];
inline void Solve(char* str, int k) {
    A.clear(), B.clear();
    int len = strlen(str), cur = 1;
    A.push_back(cur);
    for (int i = 0; i < len; i++)
        A.push_back(cur = ch[cur][str[i] - 'a']), tmp[cur]++;

    VirtualTree();
    for (int x : B) dp[x] = tmp[x], tmp[x] = 0;
    Dfs(1, 0);

    int L = 1, R = 500000000, res = 0;
    while (L <= R) {
        int mid = (L + R) >> 1;
        if (calc(mid) >= k) res = mid, L = mid + 1;
        else R = mid - 1;
    }
    printf("%d\n", res);
}

int main() {
    calc();
    scanf("%d%d", &n, &m);
    for (int i = 1; i <= n; i++) {
        scanf(" %s", str), scanf("%d", &val[i]);
        vec[Insert(str)].push_back(val[i]);
    }
    Build(), dfs(1, 0), Build_ST();

    for (int i = 1, k; i <= m; i++) {
        scanf(" %s", str), scanf("%d", &k);
        Solve(str, k);
    }
    return 0;
}
```
