## P5298 [PKUWC2018] Minimax

题解里都是线段树合并，但是我不会怎么办？

------

题面的答案表达式看着很奇怪，并且难以化成期望状物，因此确定了出题人要我们把所有 $D_i$ 都求出来。

第一步和其他题解都差不多，令 $P_{u,i}$ 表示 $u$ 节点权值为 $i$ 的概率。

* u 节点为叶子：$P_{u,p_i}=1,P_{u,other}=0$；
* u 节点只有一个儿子：$P_{u,i}=P_{v,i}$；
* u 节点有两个儿子：
  * 权值为 $i$ 的叶子在左儿子 $lc$：$P_{u,i}=P_{lc,i}[p_u\times\sum_{j<k}P_{rc,j}+(1-p_u)\times\sum_{j>k}P_{rc,j}]$；
  * 权值为 $i$ 的叶子在右儿子 $rc$：$P_{u,i}=P_{rc,i}[p_u\times\sum_{j<k}P_{lc,j}+(1-p_u)\times\sum_{j>k}P_{lc,j}]$；
  * 权值为 $i$ 的点叶子不在以 $u$ 为根的子树内：$P_{u,i} = 0$。

看起来很像一个线段树合并状物，但是不是所有人都会线段树合并怎么办？

---

![](https://cdn.luogu.com.cn/upload/image_hosting/v1bqw790.png)

把每个叶子结点按权值大小排序后大概长上面那个样子（不妨假设左部点比右部点少），由 OIer 的敏感度想到把上面数量较小的左部点一个一个插进数量较多的右部点集合中，然后长成一个树上启发式合并状物。

假如我已经用线段树维护了右部点每个点的概率，那么左部点的新概率可以用线段树查询暴力计算然后加入线段树。

![](https://cdn.luogu.com.cn/upload/image_hosting/r03t2hlr.png)

红色的是新节点，绿色的是两次查询操作。这一步先用临时数组记下来。

----

右部点新概率怎么求呢？

![](https://cdn.luogu.com.cn/upload/image_hosting/py9w0pgg.png)

发现对于每一段红色线段内，右部点都只需乘上一个相同的数，弄一个**区间乘**线段树即可。乘完之后再把上面的左部点新概率一个一个**单点加**进去。

----

如果轻儿子访问完要如何保存结果呢，写一个向下递归的函数（代码中的 `solve` 函数），如果区间和不为 $0$，就认为这个区间内每个数都是 $0$，直接不访问了。如果递归到底，就把值记在数组（代码中的 `P[]`）里。清空的话就是区间 $[1,m]$ 乘上一个 $0$。

---

树上启发式合并时间复杂度 $O(n\log n)$，线段树操作 $O(\log n)$，总复杂度 $O(n\log^2n)$，虽然 18 年过不了，但是评测机先生，时代变了。空间复杂度 $O(n)$，因为不用动态开点。

~~喜提最劣解~~。

---

`siz[i]` 记录以 $i$ 为根的子树中**叶子节点**数量；

`Siz[i]` 记录以 $i$ 为根的子树中**节点**数量；

`a[i]` 记录 **dfs 序**第 $i$ 大的叶子节点的 **dfs 序**；

`b[i]` 记录轻儿子中**权值**第 $i$ 大的**节点编号**；

 `vis[i]` 记录第 $i$ 个节点是否是叶子节点；

`Tmp[b[i]]` 记录第 $b_i$ 个节点的新概率（$b_i$ 节点属于轻儿子那一边）。

```cpp
// I love Furina forever!
# include <bits/stdc++.h>
# define maxn 300100
# define mod 998244353
# define inf 0x3f3f3f3f
# define mem(a, val) memset(a, val, sizeof(a))
# define Mod(x) (x >= mod ? x - mod : x)
# define MoD(x) (x < 0 ? x + mod : x)
# define rep(i, j, k) for(int i = j; i <= k; ++i)
# define per(i, j, k) for(int i = j; i >= k; --i)
# define go(i, u) for(int i = head[u], v = to[i]; i; i = nxt[i], v = to[i])
using namespace std;

int n, Inv = 796898467;
int head[maxn], to[maxn], nxt[maxn], Tot;
int Val[maxn], Val1[maxn], p[maxn], val[maxn], m;
int siz[maxn], Siz[maxn], son[maxn], light[maxn];
int dfn[maxn], idfn[maxn], stp;
int P[maxn], a[maxn], b[maxn], Tmp[maxn];
bool vis[maxn];

inline void add_edge(int u, int v) {nxt[++Tot] = head[u]; to[Tot] = v; head[u] = Tot;}
inline void MOD(int &x, int y) {x = (x + y >= mod ? x + y - mod : x + y);}
inline bool cmp1(int x, int y) {return val[x] < val[y];}
void dfs2(int u) {dfn[u] = ++stp; idfn[stp] = u; if(son[u]) dfs2(son[u]); if(light[u]) dfs2(light[u]);}
void dfs1(int u) {
    Siz[u] = 1; if(vis[u] == 0) {siz[u] = 1; return;}
    go(i, u) {
        dfs1(v), siz[u] += siz[v], Siz[u] += Siz[v];
        if(!son[u]) son[u] = v;
        else if(siz[v] > siz[son[u]]) light[u] = son[u], son[u] = v;
        else light[u] = v;
    }
}

namespace Segment_Tree {
    # define ls (p << 1)
    # define rs (p << 1 | 1)
    # define mid (pl + pr >> 1)
    int tree[maxn << 2], tag1[maxn << 2], tag2[maxn << 2];

    inline void push_up(int p) {tree[p] = Mod(tree[ls] + tree[rs]);}
    inline void push_down(int p) {
        if(tag1[p] != 1) {
            int x = tag1[p]; tag1[p] = 1;
            tag1[ls] = 1ll * x * tag1[ls] % mod; tag1[rs] = 1ll * x * tag1[rs] % mod;
            tag2[ls] = 1ll * x * tag2[ls] % mod; tag2[rs] = 1ll * x * tag2[rs] % mod;
            tree[ls] = 1ll * tree[ls] * x % mod; tree[rs] = 1ll * tree[rs] * x % mod;
        }
        if(tag2[p]) MOD(tag2[ls], tag2[p]), MOD(tag2[rs], tag2[p]), MOD(tree[ls], tag2[p]), MOD(tree[rs], tag2[p]), tag2[p] = 0;
    }

    inline void add(int p, int pl, int pr, int pos, int x) {
        if(pl == pr) MOD(tree[p], x), MOD(tag2[p], x);
        else push_down(p), (pos <= mid ? add(ls, pl, mid, pos, x) : add(rs, mid + 1, pr, pos, x)), push_up(p);
    }

    inline void mul(int p, int pl, int pr, int l, int r, int x) {
        if(l <= pl && pr <= r) tree[p] = 1ll * tree[p] * x % mod, tag1[p] = 1ll * tag1[p] * x % mod, tag2[p] = 1ll * tag2[p] * x % mod;
        else {
            push_down(p);
            if(l <= mid) mul(ls, pl, mid, l, r, x);
            if(r > mid) mul(rs, mid + 1, pr, l, r, x);
            push_up(p);
        }
    }

    inline int query(int p, int pl, int pr, int l, int r) {
        if(l <= pl && pr <= r) return tree[p];
        push_down(p); int res = 0;
        if(l <= mid) res += query(ls, pl, mid, l, r);
        if(r > mid) res += query(rs, mid + 1, pr, l, r);
        return res % mod;
    }

    inline void solve(int p, int pl, int pr) {
        if(pl == pr) {P[pl] = tree[p]; return;}
        push_down(p); if(tree[ls]) solve(ls, pl, mid); if(tree[rs]) solve(rs, mid + 1, pr);
    }
} using namespace Segment_Tree;

void Dfs(int u) {
    if(!son[u]) {add(1, 1, m, val[u], 1); return;}
    if(!light[u]) {Dfs(son[u]); return;}
    int s1 = son[u], s2 = light[u];
    Dfs(s2);
    solve(1, 1, m); mul(1, 1, m, 1, m, 0);
    Dfs(s1);
    int preSum = 0, nxtSum = 1, L = lower_bound(a + 1, a + m + 1, dfn[s2]) - a, R = lower_bound(a + 1, a + m + 1, dfn[s2] + Siz[s2]) - a - 1;
    int num = R - L + 1; b[num + 1] = n + 1;
    rep(i, 1, num) {
        b[i] = idfn[a[i + L - 1]]; int c = val[b[i]];
        int tmp1 = 1ll * p[u] * (c == 1 ? 0 : query(1, 1, m, 1, c - 1)) % mod;
        int tmp2 = 1ll * MoD(1 - p[u]) * (c == m ? 0 : query(1, 1, m, c + 1, m)) % mod;
        Tmp[b[i]] = 1ll * P[c] * Mod(tmp1 + tmp2) % mod;
    }
    sort(b + 1, b + num + 1, cmp1);
    rep(i, 1, num + 1) {
        int c = val[b[i]];
        int tmp1 = 1ll * p[u] * preSum % mod, tmp2 = 1ll * MoD(1 - p[u]) * nxtSum % mod, tmp = Mod(tmp1 + tmp2);
        if(val[b[i - 1]] + 1 <= val[b[i]] - 1) mul(1, 1, m, val[b[i - 1]] + 1, val[b[i]] - 1, tmp);
        preSum = Mod(preSum + P[c]), nxtSum = MoD(nxtSum - P[c]);
    }
    rep(i, 1, num) add(1, 1, m, val[b[i]], Tmp[b[i]]);
}

signed main() {
    ios::sync_with_stdio(0); cin.tie(0); cout.tie(0);
    cin >> n;
    rep(i, 1, n) {int x; cin >> x; add_edge(x, i); vis[x] = 1;}
    rep(i, 1, n) {cin >> Val[i]; if(vis[i] == 0) Val1[++m] = Val[i], a[m] = i; else p[i] = 1ll * Val[i] * Inv % mod;}
    dfs1(1); dfs2(1); val[n + 1] = m + 1;
    sort(Val1 + 1, Val1 + m + 1); rep(i, 1, n) if(vis[i] == 0) val[i] = lower_bound(Val1 + 1, Val1 + m + 1, Val[i]) - Val1;
    rep(i, 1, m) a[i] = dfn[a[i]]; sort(a + 1, a + m + 1);
    Dfs(1);
    solve(1, 1, m);
    int ans = 0;
    rep(i, 1, m) {
        int u = idfn[a[i]], c = val[u], real_val = Val1[c], possi = P[c];
        int tmp1 = 1ll * c * real_val % mod, tmp2 = 1ll * P[c] * P[c] % mod;
        ans = Mod(ans + 1ll * tmp1 * tmp2 % mod);
    }
    cout << ans << '\n';
    return 0;
}
```
