:::epigraph[——Jcat]
2026/8/19
:::

## 题意

给定一棵以 $1$ 为根的树，每个点有权值 $a_i$。有 $q$ 次操作，每次操作为以下两种之一：

- `1 x y`：将 $x$ 子树内所有点的权值与 $y$ 取最大公因数（即 $a_i \leftarrow \gcd(a_i, y)$）。
- `2 x`：求 $x$ 子树内所有点权值的最小公倍数，对 $998244353$ 取模。

## 思考

首先，树上的子树操作可以通过 `dfn` 序转化为序列上的连续区间操作。问题即转化为：区间将每个数与 $y$ 取 $\gcd$，区间求 $\operatorname{lcm}$。

考虑操作 1 的性质。将一个数与 $y$ 取 $\gcd$，这个操作类似于区间取 $\min$。一个数每次取 $\gcd$ 后要么不变，要么至少变小一半，因此每个位置最多被有效修改 $O(\log V)$ 次。这启发我们使用势能线段树：如果在修改时发现当前区间的 $\operatorname{lcm}$ 与 $y$ 的 $\gcd$ 等于该区间的 LCM，说明该 $y$ 无法改变区间内任何数，可以直接剪枝返回。

再考虑查询操作。由于值域 $V \le 10^5$，我们可以从质因数分解的角度思考。对于任意质数 $p$，其在区间 $\operatorname{lcm}$ 中的幂次，等于该区间内所有数中 $p$ 的幂次的最大值。

$\sqrt{10^5} \approx 316$，因此我们将质数分为两类：

1. **小质数**（$\le 320$）：这样的质数只有 $66$ 个。可以在势能线段树中维护每个小质数在区间内的最大幂次。修改时分解 $y$ 并更新叶子节点，查询时对于每个小质数查询区间最大幂次并快速幂计算贡献。
2. **大质数**（$> 320$）：一个 $\le 10^5$ 的数最多包含一个大于 $320$ 的质因子。如果区间内某个数包含大质数 $p$，那么 $p$ 就会对 $\operatorname{lcm}$ 产生一次贡献。我们可以将大质数离散化，并用一棵维护 `bitset` 的线段树来记录区间内出现过哪些大质数。

对于小质数的势能线段树，由于真实的 $\operatorname{lcm}$ 会非常大，我们可以对其截断。当 $\operatorname{lcm}$ 超过 $10^{18}$ 时就记为 $10^{18}$，因为 $y \le 10^5$，只要 $\operatorname{lcm}$ 中保留了足够多的小质数幂次，截断并不会影响 $\gcd(\operatorname{lcm}, y)$ 的正确判断。

对于大质数的 `bitset` 线段树，也可以利用势能分析进行剪枝。如果区间中无大质数即 `bitset` 为空，或者仅包含 $y$ 的大质数 $p$，说明 $y$ 无法改变区间内的大质数状态，直接剪枝。

## 实现

两棵线段树分别维护小质数幂次与大质数出现情况。`Tree1` 维护区间 $\operatorname{lcm}$ 以及区间内每个小质数幂次的最大值。`Tree2` 维护区间大质数出现情况。查询时分别从两棵线段树获取小质数与大质数的贡献并计算乘积。

```cpp line-numbers
#include <bits/stdc++.h>
using namespace std;
#define mod 998244353

const int N = 1e5 + 10;
const long long V = 1e18;

int n, q;
int a[N], A[N];

// 求 dfn 序
// lo[i]:i子树内最小 dfn 序，即序列上左端点
// hi[i]:i子树内最大 dfn 序，即序列上右端点
vector<int> g[N];
int tot, lo[N], hi[N];
void dfs(int u, int fa){
    lo[u] = hi[u] = ++ tot;
    A[tot] = a[u];
    for(auto v : g[u]){
        if(v == fa) continue;
        dfs(v, u);
        hi[u] = max(hi[u], hi[v]);
    }
}

bool vis[N];
int pri[N], lth;
void init(){
    for(int i = 2; i <= 320; i ++){
        if(!vis[i]) pri[++ lth] = i;
        for(int j = 1; j <= lth && i * pri[j] <= 320; j ++){
            vis[i * pri[j]] = true;
            if(i % pri[j] == 0) break;
        }
    }
}

struct Tree1{
    struct node{
        long long lcm;
        int8_t max[70]; // 每个质数的最大指数
    } tr[N << 2];
    #define lc(x) (x << 1)
    #define rc(x) (x << 1 | 1)
    #define mid ((l + r) >> 1)
    
    long long lcm(long long x, long long y){
        __int128 v = (__int128)x / __gcd(x, y) * y;
        if(v >= V) return V;
        return (long long)v;
    }
    void push_up(int x){
        tr[x].lcm = lcm(tr[lc(x)].lcm, tr[rc(x)].lcm);
        for(int i = 1; i <= lth; i ++){
            tr[x].max[i] = max(tr[lc(x)].max[i], tr[rc(x)].max[i]);
        }
    }
    void build(int x, int l, int r){
        if(l == r){
            tr[x].lcm = a[l];
            int t = a[l];
            for(int i = 1; i <= lth; i ++){
                tr[x].max[i] = 0;
                while(t % pri[i] == 0){
                    tr[x].max[i]++;
                    t /= pri[i];
                }
            }
            return;
        }
        build(lc(x), l, mid);
        build(rc(x), mid + 1, r);
        push_up(x);
    }
    void modify(int x, int l, int r, int L, int R, const int8_t vm[70], int v){
        if(l == r){
            for(int i = 1; i <= lth; i ++){
                if(tr[x].max[i] > vm[i]){
                    tr[x].max[i] = vm[i];
                }
            }
            tr[x].lcm = __gcd(tr[x].lcm, 1ll *v);
            return;
        }
        if(L <= l && r <= R && __gcd(tr[x].lcm, 1ll * v) == tr[x].lcm) return;
        if(L <= mid) modify(lc(x), l, mid, L, R, vm, v);
        if(R > mid) modify(rc(x), mid + 1, r, L, R, vm, v);
        push_up(x);
    }
    int query(int x, int l, int r, int L, int R, int p){
        if(L <= l && r <= R) return tr[x].max[p];
        int res = 0;
        if(L <= mid) res = max(res, query(lc(x), l, mid, L, R, p));
        if(R > mid) res = max(res, query(rc(x), mid + 1, r, L, R, p));
        return res;
    }
} t1;

int cur;
bool pr[N]; // pr[i]:i 是否是大质数
int pc[N], pw[N]; // pc[i]:大质数 i 的编号  pw[i]:编号为 i 的大质数

struct Tree2{
    bitset <10000> tr[N << 2];
    #define lc(x) (x << 1)
    #define rc(x) (x << 1 | 1)
    #define mid ((l + r) >> 1)
    
    void push_up(int x){
        tr[x] = tr[lc(x)] | tr[rc(x)];
    }
    void build(int x, int l, int r){
        if(l == r){
            if(A[l] != 1) tr[x].set(pc[A[l]]);
            return;
        }
        build(lc(x), l, mid);
        build(rc(x), mid + 1, r);
        push_up(x);
    }
    bool check(int x, int p){
        int cnt = tr[x].count();
        if(cnt == 0) return false;
        if(p == 0) return true;
        return !(cnt == 1 && tr[x][p]);
    }
    void modify(int x, int l, int r, int L, int R, int p){
        if(l == r){
            if(A[l] != 1 && A[l] != pw[p]){
                tr[x].reset(pc[A[l]]);
                A[l] = 1;
            }
            return;
        }
        if(L <= mid && check(lc(x), p)) modify(lc(x), l, mid, L, R, p);
        if(R > mid && check(rc(x), p)) modify(rc(x), mid + 1, r, L, R, p);
        push_up(x);
    }
    bitset <10000> query(int x, int l, int r, int L, int R){
        if(L <= l && r <= R) return tr[x];
        bitset <10000> res;
        if(L <= mid) res |= query(lc(x), l, mid, L, R);
        if(R > mid) res |= query(rc(x), mid + 1, r, L, R);
        return res;
    }
} t2;

long long qpow(long long base, int exp){
    long long res = 1;
    while(exp){
        if(exp & 1) res = res * base % mod;
        base = base * base % mod;
        exp >>= 1;
    }
    return res;
}

int main(){
    cin.tie(0)->sync_with_stdio(0);
    cin >> n >> q;
    init();
    for(int i = 1; i <= n; i ++){
        cin >> a[i];
    }
    for(int i = 1; i < n; i ++){
        int x, y;
        cin >> x >> y;
        g[x].push_back(y);
        g[y].push_back(x);
    }
    dfs(1, 0);
    for(int i = 1; i <= n; i ++){
        a[i] = A[i];
    }
    for(int i = 1; i <= n; i ++){
        for(int j = 1; j <= lth; j ++){
            while(A[i] % pri[j] == 0){
                A[i] /= pri[j];
            }
        }
        if(A[i] != 1) pr[A[i]] = true;
    }
    for(int i = 1; i < N; i ++){
        if(pr[i]){
            pc[i] = ++ cur;
            pw[cur] = i;
        }
    }
    t1.build(1, 1, n);
    t2.build(1, 1, n);
    for(int i = 1; i <= q; i ++){
        int op, x, y;
        cin >> op;
        if(op == 1){
            cin >> x >> y;
            int l = lo[x], r = hi[x];
            int8_t vm[70] = {0};
            int t = y;
            for(int j = 1; j <= lth; j ++){
                while(t % pri[j] == 0){
                    vm[j] ++;
                    t /= pri[j];
                }
            }
            t1.modify(1, 1, n, l, r, vm, y);
            int p = (t == 1) ? 0 : pc[t];
            t2.modify(1, 1, n, l, r, p);
        }
        else{
            cin >> x;
            int l = lo[x], r = hi[x];
            long long res = 1;
            for(int j = 1; j <= lth; j ++){
                int p = t1.query(1, 1, n, l, r, j);
                res = res * qpow(pri[j], p) % mod;
            }
            bitset <10000> ret = t2.query(1, 1, n, l, r);
            for(int j = ret._Find_first(); j < ret.size(); j = ret._Find_next(j)){
                res = res * pw[j] % mod;
            }
            cout << res << '\n';
        }
    }
    return 0;
}
```

### 复杂度分析

$n$ 取最大时 $[1, n]$ 内小质数个数为 $P = 66$，大质数为 $M \le 9592$。线段树大小为 $4N$。

**时间复杂度：**
- 预处理：线性筛与分解质因数 $O(N \sqrt{V} + N P)$。
- `Tree1` 修改：每个数最多被有效修改 $O(\log V)$ 次。每次到叶子节点需遍历 $P$ 个小质数，并在树上定位耗费 $O(\log N)$。总修改时间 $O(N \log V \log N \cdot P)$。
- `Tree2` 修改：每个节点的大质数最多被删除 $1$ 次。每次合并 `bitset` 与 `check` 耗费 $O(\frac{M}{w})$。总修改时间 $O(N \log N \cdot \frac{M}{w})$。
- 查询操作：每次查询 $P$ 个小质数需 $O(P \log N)$；查询合并大质数 `bitset` 需 $O(\log N \cdot \frac{M}{w})$。单次查询时间 $O(\log N (P + \frac{M}{w}))$。
- 综上，总时间复杂度约为 $O((N \log V + q) \log N \cdot (P + \frac{M}{w}))$。

**空间复杂度：**
- `Tree1` 节点存 `long long` 与 $P$ 个 `int8_t`，空间约 $4N \times 74 \text{ Bytes} \approx 30\text{ MB}$。
- `Tree2` 节点存 `bitset<10000>`（占 $1250$ 字节），空间约 $4N \times 1250 \text{ Bytes} \approx 500\text{ MB}$。
- 总空间复杂度 $O(N (P + \frac{M}{w}))$。由于 `bitset` 线段树的存在，空间常数巨大，但在本题给定的良心测试环境下可以擦边通过。

## 探究

此外，针对前文提到的 `Tree2` 空间开销过大的问题，若遇到内存限制 $\le 256\text{MB}$ 的情况，可以考虑放弃维护 `bitset` 线段树。转而在 DFS 序列上对大质数维护一个支持单点修改、区间查询的动态开点线段树，或者直接通过树状数组套 `set` 记录每个大质数在区间内的出现情况，从而将空间复杂度降至 $O(N \log N)$ 级别。限于篇幅，具体实现留给读者自行探究。
