> 给定一棵 $n$ 个节点的无根树，边有边权。
>
> 给定 $k$，你需要选择 $k$ 个关键点 $x_1 \sim x_k$，最大化
> $$
> \sum_{1 \le i<j \le k} \text{dis}(x_i,x_j)
> $$
> 并输出。
>
> $n \le 10^5$，1 秒，512 MB。

考虑给定 $x_1 \sim x_k$ 如何计算答案。枚举边 $(u,v,w)$，设 $v$ 子树内有 $a_v$ 个关键点，则这条边会被统计 $a_v (k-a_v)$ 次，故答案为 $\sum w\times  a_v(k-a_v)$。

将 $a_u$ 作为 DP 状态，设 $f_{u,i}$ 为 $a_u=i$ 且仅考虑 $u$ 子树内部的答案。树形 DP 转移是逐子树加，枚举儿子 $v$ 设 $(u,v)$ 边权为 $w$，转移是 $(\max,+)$ 卷积
$$
f_{u,i+j} \gets f_{u,i} + f_{v,j}+j(k-j) \times w
$$
注意到 $j(k-j) \times w$ 是上凸的，而若干凸函数的加和与 $(\max,+)$ 卷积都是凸的，可以归纳证明 $f_{u,i}$ 关于 $i$ 上凸。

考虑 Slope Trick 维护差分数组。转移时先做 $f_{v,j} \gets f_{v,j}+j(k-j) \times w$ 的操作，再做凸函数的 $(\max,+)$ 卷积。

第一步差分后为 $\Delta f_{v,j} \gets \Delta f_{v,j} + (k-2j-1)w$，第二步由 Minkowski 和只要归并差分数组。使用平衡树维护一次函数，支持全局加等差数列，归并做启发式合并 / 有交合并。FHQ 实现的复杂度为 $O(n \log ^2 n)$。

```cpp line-numbers
const int N = 2e5 + 5;
int n, k;
vector<pair<int, int>> e[N];
 
struct node {
    node *l, *r; u32 sz, pri;
    i64 val, k, b;
    node(i64 v = 0) : l(nullptr), r(nullptr), sz(1), pri(rand32()), val(v), k(0), b(0) {}
    node* pushup() {return sz = 1 + (l ? l->sz : 0) + (r ? r->sz : 0), this;}
    void apply(i64 k1, i64 b1) {
        val += k1 * (l ? l->sz : 0) + b1;
        k += k1, b += b1;
    }
    void pushdown() {
        if (!k && !b) return;
        if (l) l->apply(k, b);
        if (r) r->apply(k, b + k * (l ? l->sz+1 : 1));
        k = b = 0;
    }
};
void split(node* rt, i64 v, node*& x, node*& y) {
    if (!rt) return x = y = nullptr, void();
    rt->pushdown();
    if (rt->val > v) x = rt, split(x->r, v, x->r, y);
    else y = rt, split(y->l, v, x, y->l);
    rt->pushup();
}
node* merge(node* x, node* y) {
    if (!x || !y) return x ? x : y;
    x->pushdown(), y->pushdown();
    return x->pri < y->pri ? (x->r = merge(x->r, y), x->pushup()) 
    : (y->l = merge(x, y->l), y->pushup());
}
void insert(node*& x, i64 v) {
    node *y, *z;
    split(x, v, y, z), x = merge(merge(y, new node(v)), z);
}
void join(node*& x, node*& y) {
    if (x->sz < y->sz) swap(x, y);
    auto dfs = [&](auto&& dfs, node *&rt) -> void {
        if (!rt) return;
        rt->pushdown();
        insert(x, rt->val), dfs(dfs, rt->l), dfs(dfs, rt->r);
        delete rt, rt = nullptr;
    };
    dfs(dfs, y), y = nullptr;
}
vector<i64> vec;
void sum(node *rt) {
    if (!rt) return;
    rt->pushdown();
    sum(rt->l), vec.emplace_back(rt->val), sum(rt->r);
}
node *rt[N]; int sz[N];
 
void dfs(int u, int fa, i64 w) {
    sz[u] = 1, rt[u] = new node;
    for (auto [v, w] : e[u]) {
        if (v == fa) continue;
        dfs(v, u, w), sz[u] += sz[v], join(rt[u], rt[v]);
    }
    rt[u]->apply(-2*w, (k-1)*w);
}
 
void _main() {
    cin >> n >> k;
    for (int i = 1, u, v, w; i < n; i++) {
        cin >> u >> v >> w;
        e[u].emplace_back(v, w), e[v].emplace_back(u, w);
    }
    dfs(1, -1, 0);
    vec.clear(), sum(rt[1]);
    cout << accumulate(vec.begin(), vec.begin() + k, 0LL) << '\n';
}
```
