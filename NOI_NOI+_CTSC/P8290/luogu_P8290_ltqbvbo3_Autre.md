这题有无聊 $O(n^2\log n)$ 做法，并且拿到了最优解。

首先将原问题弱化为，对于某个 $x$ 求所有值都在 $[x,x+K]$ 中的方案数和所有方案的权值和。这个问题可以用树 DP 在 $O(n^2)$ 的时间复杂度内简单地解决。

然后不难发现，每个点的方案数是一个关于 $x$ 的有常数段的一次分段函数。所以整棵树的方案数、权值和分别是关于 $x$ 的有 $O(n)$ 段的不超过 $n+1$ 和 $n+2$ 次的分段函数。

那么朴素的做法就是对每个段分别求出多项式在 $0,1,2,\cdots,n+1$ 处的点值表示，做前缀和（升为 $n+2$ 次），然后进行拉格朗日插值，即可求得 $x$ 取在该段内的答案。

---

如何优化到 $O(n^2\log n)$ 呢？

每个点的方案数函数只有 $O(1)$ 段，所以在计算 $x$ 在不同段中的答案时，所有点的方案数函数一共会改变 $O(n)$ 次。

所以我们用 top tree 维护答案，问题就变成 $O(n)$ 次单点修改信息，$O(n)$ 次全局查询。

具体地，我们对于每个簇维护：

- 簇路径（不包含上界点）的方案数
- 一个端点为上界点，另一个端点在簇内（不包含上界点）的所有路径的方案数之和（不算上界点的贡献）
- 一个端点为下界点，另一个端点在簇内（不包含上界点）的所有路径的方案数之和
- 一个端点为下界点，另一个端点在簇内（不包含上界点），经过上界点的所有路径的方案数之和（不算上界点的贡献）
- 两个端点在簇内（均不包含上界点），经过上界点的所有路径的方案数之和（不算上界点的贡献）
- 两个端点在簇内，不经过上界点的所有路径的方案数之和

上文中“不算上界点的贡献”意为设上界点的方案数为 $1$ 计算答案。这样可以最大限度地规避重复统计。

注意，上述六个信息均为关于 $x$ 的函数的点值表示。这样可以 $O(n)$ 地做加法和乘法。

于是两个簇可以 $O(n)$ 地 compress 或 rake。

两种合并的具体方式见代码。

```cpp
#include<algorithm>
#include<iostream>
#include<vector>
#include<queue>

const int N = 200, P = 1e9+7, T = N*2;
int n, l[N], r[N], s[N], sn[N], id[N], fc[N+2], ifc[N+2], deg, rt;
int ls[T], rs[T], f[T], w[T], bu[T], bv[T], tp[T], tt = 1;
std::vector<std::pair<int, bool>>g[N];
std::vector<std::tuple<int, int, int>>a;
void inline gm(int&x) { if (x >= P) x -= P; }
int sm(int l, int r) { return (l+r)*(r-l+P*2ll+1)/2%P; }
struct poly {
    std::vector<int>a, b;
    void init(int c=0) { a.resize(deg+1, c), b.resize(deg+1, c); }
    void fill(int x=0, int y=0) {
        std::fill_n(a.begin(), deg+1, x);
        std::fill_n(b.begin(), deg+1, y);
    }
    poly operator+(const poly&o)const{
        poly res; res.init();
        for (int i=0; i<=deg; i++) {
            gm(res.a[i] = a[i] + o.a[i]),
            gm(res.b[i] = b[i] + o.b[i]);
        }
        return res;
    }
    poly operator*(const poly&o)const{
        poly res; res.init();
        for (int i=0; i<=deg; i++)
            res.a[i] = 1ll*a[i]*o.a[i]%P,
            res.b[i] = (1ll*a[i]*o.b[i]+1ll*b[i]*o.a[i])%P;
        return res;
    }
} fp[T], fa[T], fb[T], fx[T], fy[T], fo[T];
int calc(const std::vector<int>&a, int x) {
    static int pr[N+2], sf[N+2];
    int sm = 0; *pr = sf[deg] = 1;
    for (int i=0; i<deg; i++)
        pr[i+1] = 1ll*pr[i]*(x-i+P)%P;
    for (int i=deg; i; i--)
        sf[i-1] = 1ll*sf[i]*(i-x+P)%P;
    for (int i=0; i<=deg; i++)
        sm = (sm+1ll*a[i]*pr[i]%P*sf[i]%P
            *ifc[i]%P*ifc[deg-i])%P;
    return sm;
}
void dfs(int u, int f=-1) { s[u] = 1, sn[u] = -1;
    for (auto&[v, fl] : g[u]) if (v != f) {
        dfs(v, u), fl = 1, s[u] += s[v];
        if (!~sn[u] || s[v] > s[sn[u]]) sn[u] = v;
    }
}
void inline cp(int f) {
    int u = ls[f], v = rs[f];
    fp[f] = fp[u] * fp[v];
    fa[f] = fa[u] + fp[u] * fa[v];
    fb[f] = fb[v] + fp[v] * fb[u] + fp[id[bv[u]]] * fx[v];
    fx[f] = fx[u] * fp[v];
    fy[f] = fy[u] + fx[u] * fa[v];
    fo[f] = fo[u] + fo[v] + fb[u] * fa[v] + fp[id[bv[u]]] * fy[v];
}
void inline rk(int f) {
    int u = ls[f], v = rs[f];
    fp[f] = fp[u], fb[f] = fb[u];
    fa[f] = fa[u] + fa[v];
    fx[f] = fx[u] + fp[u] * fa[v];
    fy[f] = fy[u] + fy[v] + fa[u] * fa[v];
    fo[f] = fo[u] + fo[v];
}
int mg(int u, int v, int op=0) {
    f[ls[tt] = u] = f[rs[tt] = v] = tt;
    bu[tt] = bu[u], bv[tt] = bv[op?u:v];
    tp[tt] = op, w[tt] = w[u] + w[v];
    fp[tt].init(), fa[tt].init(), fb[tt].init();
    fx[tt].init(), fy[tt].init(), fo[tt].init();
    return tt++;
}
int nw(int u, int v) {
    bu[tt] = u, bv[tt] = v, w[tt] = 1, tp[tt] = -1;
    fp[tt].init(), fa[tt].init(), fb[tt].init();
    fx[tt].init(), fy[tt].init(), fo[tt].init();
    return id[v] = tt++;
}
namespace Build {
    struct cmp{bool operator()(int x, int y){return w[x]>w[y];}};
    int o[T], p[T+1], t[T], ct;
    int dc(int l=0, int r=ct) {
        if (r - l == 1) return o[l];
        for (int i=l, k=p[l]+p[r]>>1; i<r; i++)
            if (p[i] > k) return mg(dc(l, i), dc(i, r));
        return mg(dc(l, r-1), o[r-1]);
    }
    int bd(int rt) {
        if (!~sn[rt]) return -1;
        std::priority_queue<int, std::vector<int>, cmp>q;
        for (int u=rt, x, y; ~sn[u]; u=sn[u]) {
            for (auto[v, fl] : g[u]) if (fl && v != sn[u])
                x = nw(u, v), y = bd(v), q.push(~y?mg(x, y):x);
            for (; q.size() > 1; q.push(mg(x, y, 1)))
                x = q.top(), q.pop(), y = q.top(), q.pop();
            if (t[u] = nw(u, sn[u]), q.size())
                t[u] = mg(t[u], q.top(), 1), q.pop();
        }
        for (ct=0; ~sn[rt]; rt=sn[rt], ct++)
            p[ct+1] = p[ct] + w[o[ct]=t[rt]];
        return dc();
    }
}
void sv(int k, int&sma, int&smb) {
    int lst = -1e9; sma = smb = 0;
    for (int u=0; u<tt; u++) if (~tp[u]) tp[u] ? rk(u) : cp(u);
        else fp[u].fill(), fa[u].fill(), fb[u].fill(),
            fx[u].fill(), fy[u].fill(), fo[u].fill();
    for (auto[t, p, op] : a) { int u = id[p];
        auto res = fo[rt] + (fa[rt] + fy[rt]) * *fp + *fp;
        for (int i=1; i<=deg; i++)
            gm(res.a[i] += res.a[i-1]), gm(res.b[i] += res.b[i-1]);
        sma = ((sma+calc(res.a, t))%P-calc(res.a, lst)+P)%P;
        smb = ((smb+calc(res.b, t))%P-calc(res.b, lst)+P)%P;
        if (!op) fp[u].fill();
        else if (op == 1) for (int i=0; i<=deg; i++)
            fp[u].a[i] = (i+k-l[p]+1+P)%P, fp[u].b[i] = sm(l[p], i+k);
        else if (op == 2) for (int i=0; i<=deg; i++)
            fp[u].a[i] = k+1, fp[u].b[i] = sm(i, i+k);
        else if (op == 3) fp[u].fill(r[p]-l[p]+1, sm(l[p], r[p]));
        else for (int i=0; i<=deg; i++)
            fp[u].a[i] = (r[p]-i+1+P)%P, fp[u].b[i] = sm(i, r[p]);
        fa[u] = fb[u] = fo[u] = fp[u];
        for (lst=t; u=f[u], ~u;) tp[u] ? rk(u) : cp(u);
    }
}
int main() {
    int k, sma1, sma2, smb1, smb2;
    std::cin >> n >> k, *fc = ifc[deg=n+1] = 1;
    for (int i=1; i<=deg; i++) fc[i] = 1ll*fc[i-1]*i%P;
    for (int a=fc[deg], b=P-2; b; a=1ll*a*a%P, b/=2)
        if (b & 1) ifc[deg] = 1ll*ifc[deg]*a%P;
    for (int i=deg; i; i--) ifc[i-1] = 1ll*ifc[i]*i%P;
    for (int i=0; i<n; i++)
        if (std::cin >> l[i] >> r[i], r[i] - l[i] > k)
            a.emplace_back(l[i]-k-1, i, 1), a.emplace_back(l[i], i, 2),
            a.emplace_back(r[i]-k, i, 4), a.emplace_back(r[i], i, 0);
        else if (r[i] - l[i] == k) a.emplace_back(l[i]-k-1, i, 1),
            a.emplace_back(l[i], i, 4), a.emplace_back(r[i], i, 0);
        else a.emplace_back(l[i]-k-1, i, 1), a.emplace_back(r[i]-k, i, 3),
            a.emplace_back(l[i], i, 4), a.emplace_back(r[i], i, 0);
    for (int i=1, u, v; i<n; i++) std::cin >> u >> v,
        g[--u].emplace_back(--v, 0), g[v].emplace_back(u, 0);
    std::sort(a.begin(), a.end(), [](auto x, auto y)
        {return std::get<0>(x)<std::get<0>(y);});
    dfs(0), f[rt = Build::bd(0)] = *tp = *f = -1;
    fp->init(), fa->init(), fb->init(), fx->init(), fy->init(), fo->init();
    sv(k, sma1, smb1), sv(k-1, sma2, smb2);
    printf("%d\n%d", (sma1-sma2+P)%P, (smb1-smb2+P)%P);
}
```
