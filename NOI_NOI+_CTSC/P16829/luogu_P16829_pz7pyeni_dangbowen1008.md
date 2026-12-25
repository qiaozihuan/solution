省流：势能线段树+根号分治+带修莫队。为什么都在写 SegBeats。

## 1

看到以子树为对象的操作，套路地，处理出树每个节点的出入 `dfn` 序，这样以 $u$ 为根的子树就对应了序列上的一段区间 $[\text{in}[u],\text{out}[u]]$。这样便转换成了序列上的区间操作。

> 给定一个长度为 $n$ 的序列。$q$ 次操作：
>
> - 对于区间 $[l,r]$ 内的所有 $i$，将 $a_i$ 变为 $\gcd(a_i,x)$。
> - 查询 $\operatorname{lcm}(a_l,a_{l+1},\dots,a_r)$。
>
> $n,q,a_i,x \le 10^5$。

题目里给的操作是 $\gcd$ 和 $\operatorname{lcm}$，一看就非常有性质。

> 观察 1：对于一个 $a_i \le 10^5$，每次 $\gcd$ 后 $a_i$ 的值至少除以 $2$，则最多 $\log_2(a_i) \le 16$ 次就会变成 $1$。

> 观察 2：若 $a_i \mid x$，$\gcd(a_i,x)=a_i$。

这启发我们使用**势能线段树**（[板子题](https://www.luogu.com.cn/problem/CF438D)）。简单来说，我们建立一棵普通的线段树维护 $\operatorname{lcm}$，但是每次修改 $x$，我们都修改到叶子，除非当前节点代表的区间内，$x$ 是所有 $a_i$ 的倍数（根据观察 2，此时修改不会产生任何影响），我们就回溯。

可以使用维护的 $\operatorname{lcm}$ 来方便地判断 $x$ 是不是所有 $a_i$ 的倍数。只要判断是不是 $\operatorname{lcm}$ 的倍数即可。

> 问题 1：为了判断 $x \bmod \operatorname{lcm} = 0$，我们必须维护区间的 $\operatorname{lcm}$。但哪怕只有几十个数，它们的真实 $\operatorname{lcm}$ 也可能会大到连 `__int128` 都存不下。

观察到每次操作 $x \le 10^5$，则如果 $\operatorname{lcm} > 10^5$，则 $x$ 一定不是它的倍数。我们维护 $\min(\operatorname{lcm},10^5+1)$ 就可以解决这个问题。

> 问题 2：好极了，但是我们无法求得真实的区间 $\operatorname{lcm}$ 对 $998244353$ 取模的值。

好像我们就必须维护真实的 $\operatorname{lcm}$ 了。考虑 Python，可以获得 [45pts](https://www.luogu.com.cn/record/280887769)。 或许换成其它支持高精度的语言可以卡过去？

## 2

我们能否绕过问题 2，不去维护真实的 $\operatorname{lcm}$？

经过仔细思考，发现：当然是可以的。

对于一个给定的数 $a_i$，它的质因数分解为 $\prod p_i^{e_i}$。多个数 $S=\{a_l,a_{l+1},...,a_r\}$ 的 $\operatorname{lcm}$，实际上就是对每个质因子取**最高次幂**：

$$
\operatorname{lcm}(S) = \prod p_i^{\max(e_i)}
$$
这样，线段树的每个节点便可以去维护当前区间的 $\operatorname{lcm}$ 的质因数分解。修改时，在叶子节点重构。`push_up` 时，当前节点的 $e_i$ 是两个子节点的 $e_i$ 取 $\max$。

> 问题 3：$[1,10^5]$ 中有 $9592$ 个质数。每个节点（共 $4n$ 个）开这个长度的 `int` 数组，所需空间为 $4 \times 10^5 \times 9592 \times 4 \ \text{bytes} \approx 14.2 \ \text{GB}$。爆空间。

> 问题 4：每次合并时的常数为 $9592$。疑似会爆时间。

## 3

赛时到这里不会了。赛后发现了[这道题](https://www.luogu.com.cn/problem/CF1422F)，发现可以直接复用思路。

我们能否不去维护所有的 $9592$ 个可能的质因子？

> 观察 3：一个数 $x$ 至多只有**一个**质因子大于 $\sqrt{x}$。

于是考虑**根号分治**。

### 对于 $\le \sqrt{a_i}$ 的小质因子：

因为 $\sqrt{a_i} \approx 316$，而 $[1,316]$ 中只有 $65 \ll 9592$ 个质数，我们可以直接在每个节点维护。

### 对于 $> \sqrt{a_i}$ 的大质因子：

根据上面的观察，对于一个 $a_i$，它最多只有**一个**大质因子，我们把它记为 $p_i$。

考虑把它的贡献从小质因子**拆开来算**。则区间的 $\operatorname{lcm}$ 即为小质因子的 $\operatorname{lcm} \times$ 大质因子的 $\operatorname{lcm}$（因为它们互质）。

观察修改操作对 $p_i$ 的影响。它要么是不变（$x$ 恰好是它的倍数），要么直接被抹除。

如何区间求 $p$ 的 $\operatorname{lcm}$？因为 $p_i$ 是质数，则两两之间要么互质（此时乘起来），要么相同（此时只算一个）。这等价于求区间不同元素的乘积。而修改时的抹除操作就相当于修改为 $1$，这样就不会造成贡献。

>给定一个长度为 $n$ 的序列 $p$。
>
>- 单点修改为 $1$。
>- 求区间所有不同元素的乘积。

**带修莫队**即可。具体地，对于修改操作，在每次势能线段树在线修改叶子节点时，如果 $p_i$ 被抹除了，我们暂时记录下这一事件。对于查询操作，我们先求出区间所有小质因子算出的 $\operatorname{lcm}$。

之后再把所有对于大质因子 $p$ 的修改与查询离线下来，一起带修莫队。

## Code

时间复杂度 $O(N^{5/3} + P \cdot (N \log(\max A) + Q) \log N)$，其中 $P=65$。

跑得很快，显示的总用时只有 [1.86s](https://www.luogu.com.cn/record/281144421)，现在在最优解第一页。

使用了 AI 优化代码风格。

:::success[Code]

```cpp
#include <bits/stdc++.h>
using namespace std;

constexpr int N = 1e5 + 5, MOD = 998244353, MAXA = 1e5 + 5, SQRTA = 316, INF = 100001;

int ksm(int a, int b) {
    int res = 1;
    for (; b; b >>= 1, a = 1ll * a * a % MOD)
        if (b & 1) res = 1ll * res * a % MOD;
    return res;
}
int inv(int x) { return ksm(x, MOD - 2); }

vector<int> primes; // 存储 65 个小质数
int Inv[MAXA];      // 全局逆元预处理

struct Factor {
    int p;              // 大质因子 (>316)，若无大质因子则为 1
    array<int, 65> exp; // 小质因子的最高次幂
} fac[MAXA];

void init() {
    bitset<SQRTA + 5> is_prime;
    is_prime.set(); is_prime.reset(0); is_prime.reset(1);
    for (int i = 2; i <= SQRTA; i++) {
        if (is_prime[i]) {
            primes.push_back(i);
            for (int j = i * i; j <= SQRTA; j += i) is_prime.reset(j);
        }
    }
    for (int i = 1; i < MAXA; i++) {
        Inv[i] = inv(i);
        int tmp = i;
        fac[i].exp.fill(0);
        for (int j = 0; j < primes.size(); j++) {
            while (tmp % primes[j] == 0) {
                fac[i].exp[j]++;
                tmp /= primes[j];
            }
        }
        fac[i].p = tmp; // 剩下的至多只有一个大质数
    }
}

// 树结构与 DFS 序
vector<int> G[N];
int a[N], ap[N], in[N], out[N], timer;

void dfs(int u, int fa) {
    in[u] = ++timer; ap[timer] = a[u];
    for (int v : G[u]) if (v != fa) dfs(v, u);
    out[u] = timer;
}

namespace Mo {
    int B, n, ans_big = 1, cnt[MAXA], ans[N];
    int a[N]; // DFS 序上每个位置的大质数 p_i
    
    struct Query {
        int l, r, t, id, ans_small;
        bool operator<(const Query& o) const {
            if (l / B != o.l / B) return l < o.l;
            if (r / B != o.r / B) return (l / B) & 1 ? r < o.r : r > o.r;
            return (r / B) & 1 ? t < o.t : t > o.t;
        }
    };
    vector<Query> Q;
    vector<array<int, 2>> updates; // 记录大质数的单点修改事件：{位置, 新质数}

    void init(int _n) { n = _n; B = ceil(pow(n, 2.0 / 3.0)); updates.push_back({0, 0}); }
    
    // 维护区间不同大质数的乘积（忽略 1 的影响）
    void add(int x) { if (!cnt[x]++) ans_big = 1ll * ans_big * x % MOD; }
    void del(int x) { if (!--cnt[x]) ans_big = 1ll * ans_big * Inv[x] % MOD; }
    
    void apply_update(int t, int L, int R) {
        int p = updates[t][0], &cc = updates[t][1];
        if (L <= p && p <= R) { del(a[p]); add(cc); }
        swap(cc, a[p]);
    }
    
    void solve() {
        sort(Q.begin(), Q.end());
        int L = 1, R = 0, T = 0;
        for (auto q : Q) {
            while (L > q.l) add(a[--L]);
            while (R < q.r) add(a[++R]);
            while (L < q.l) del(a[L++]);
            while (R > q.r) del(a[R--]);
            while (T < q.t) apply_update(++T, L, R);
            while (T > q.t) apply_update(T--, L, R);
            ans[q.id] = 1ll * ans_big * q.ans_small % MOD; // 大质数贡献 * 小质数贡献
        }
    }
}

namespace Sgt {
    struct Node {
        int lcm;
        array<int, 65> exp;
    } t[N << 2];
    
    #define ls (p << 1)
    #define rs (p << 1 | 1)
    
    // 超过 1e5 统一视为 100001
    int get_lcm(int a, int b) { return min(1ll * a / std::gcd(a, b) * b, 1ll * INF); }

    void push_up(int p) {
        t[p].lcm = get_lcm(t[ls].lcm, t[rs].lcm);
        for (int i = 0; i < primes.size(); i++)
            t[p].exp[i] = max(t[ls].exp[i], t[rs].exp[i]);
    }
    
    void build(int p, int l, int r) {
        if (l == r) {
            t[p].lcm = ap[l]; t[p].exp = fac[ap[l]].exp;
            return;
        }
        int mid = (l + r) >> 1;
        build(ls, l, mid); build(rs, mid + 1, r);
        push_up(p);
    }
    
    void update(int p, int l, int r, int ql, int qr, int v) {
        if (v % t[p].lcm == 0) return; // v 是当前区间所有数的倍数，操作无效
        if (l == r) {
            int old_p = fac[ap[l]].p;
            ap[l] = std::gcd(ap[l], v);
            int new_p = fac[ap[l]].p;
            
            t[p].lcm = ap[l]; 
            t[p].exp = fac[ap[l]].exp;
            
            // 联动莫队：若大质数被抹除，记录下单点修改事件
            if (old_p != new_p) Mo::updates.push_back({l, new_p});
            return;
        }
        int mid = (l + r) >> 1;
        if (ql <= mid) update(ls, l, mid, ql, qr, v);
        if (qr > mid)  update(rs, mid + 1, r, ql, qr, v);
        push_up(p);
    }
    
    void query(int p, int l, int r, int ql, int qr, array<int, 65>& res) {
        if (ql <= l && r <= qr) {
            for (int i = 0; i < primes.size(); i++) res[i] = max(res[i], t[p].exp[i]);
            return;
        }
        int mid = (l + r) >> 1;
        if (ql <= mid) query(ls, l, mid, ql, qr, res);
        if (qr > mid)  query(rs, mid + 1, r, ql, qr, res);
    }
    #undef ls
    #undef rs
}

int main() {
    ios::sync_with_stdio(false); cin.tie(nullptr);
    init();
    
    int n, q; cin >> n >> q;
    for (int i = 1; i <= n; i++) cin >> a[i];
    for (int i = 1; i < n; i++) {
        int u, v; cin >> u >> v;
        G[u].push_back(v); G[v].push_back(u);
    }
    dfs(1, 0);

    for (int i = 1; i <= n; i++) Mo::a[i] = fac[ap[i]].p;
    Mo::init(n);
    Sgt::build(1, 1, n);

    for (int i = 1; i <= q; i++) {
        int op, x, y; cin >> op >> x;
        if (op == 1) {
            cin >> y;
            Sgt::update(1, 1, n, in[x], out[x], y);
        } else {
            array<int, 65> res = {0};
            Sgt::query(1, 1, n, in[x], out[x], res);
            
            int ans_small = 1;
            for (int j = 0; j < primes.size(); j++) {
                if (res[j]) ans_small = 1ll * ans_small * ksm(primes[j], res[j]) % MOD;
            }
            // 将小质数答案与查询区间一同扔进莫队
            Mo::Q.push_back({in[x], out[x], (int)Mo::updates.size() - 1, (int)Mo::Q.size(), ans_small});
        }
    }
    
    Mo::solve();
    for (int i = 0; i < Mo::Q.size(); i++) {
        cout << Mo::ans[i] << '\n';
    }
    return 0;
}
```
::::
