# P12523 [Aboi Round 1] Nomad 题解

[P12523 题目传送门](https://www.luogu.com.cn/problem/P12523)。

## 题外话

注意卡常！！！

能不重复的工作就不重复。

## 思路

首先，我们观察题目中给出的修改：
$$
f(x) = x^2+ 2x
$$
学过初中数学的你一定看出来这跟 $(x + 1)^2 = x^2 + 2x + 1$ 很相似，但是目前不知道怎么应用，所以先观察查询的形式。

查询的要求是：查询给定区间内的所有**非空子序列**的元素之**积**的和。这个查询的答案是其他题目也可能用到，其结果的表达式为 $\prod_{i = l}^{r}{(a_i + 1)} - 1$，本质是在乘法展开时选择乘（$a_i$）以及不乘的两种情况，减一则是因为要求非空，即减去什么都不选的子序列的情况。这时你发现，存储 $a_i + 1$ 更利于答案查询，只需要区间求积即可（本题数据量大，实现优化在下文）。这时，你就发现，刚才我们考虑的 $(x + 1)^2$ 就有用了，你在一开始就改为存储 $a_i + 1$，这样在进行一次操作后变成 $a_{i} ^ {2} + 2a_i$，但我们要存储的是 $a_i + 1$，所以实际你应该存储 $a_i^2 + 2a_i+1 = (a_i + 1) ^ 2$，所以一次操作变为了对这个数进行平方。

此时我们的修改操作就变为：对区间内的元素进行 $k$ 次平方操作，而查询操作则变成了区间求积。这样单次查询和修改都是 $O(区间长度)$ 的时间复杂度，不优。考虑将平方的底数全部统一，就可以用线段树进行优化，这样修改就变为区间乘法（对于每个指数都同时乘上 $2^k$），查询就变为区间加法（底数相同的乘法指数相加）。因为模数 ``1e9 + 7`` 是质数，其原根 $g$ 的阶为 $\delta_p(g) = \mathrm{\varphi}(p) = p - 1$，即 $1 \sim p - 1$ 的所有数都被包含，这样就可以用 BSGS 将 $a_i + 1$ 转化为 $a_i + 1 \equiv g^{x_i} \pmod p$ ，以一个固定的原根 $g$ 用来存储每个数字，用线段树存储其次数 $x_i$ 即可，初始的 $x_i$ 要用 BSGS 求解。

## 注意

建议使用洛谷模板题：[【模板】基于值域预处理的快速离散对数](https://www.luogu.com.cn/problem/P11175) 进行优化。

存次数 $x_i$ 时，先统一计算 $2^k$，再用线段树存储。

## Code

```cpp
#include <bits/stdc++.h>
#include<ext/pb_ds/assoc_container.hpp>
#include<ext/pb_ds/hash_policy.hpp>
using namespace __gnu_pbds;
#define ll long long
#define rc ((t << 1) | 1)
#define lc (t << 1)
#define ull unsigned ll
using namespace std;
#define IOSIZE (1 << 20)
char buf[IOSIZE], *p1 = buf, *p2 = buf;
#define gc() (p1 == p2 && (p2 = (p1 = buf) + fread(buf, 1, IOSIZE, stdin), p1 == p2) ? EOF : *p1++)
inline int read() { int x = 0; char c = '%'; while (c < '0' || c > '9') c = gc(); while (c >= '0' && c <= '9') x = x * 10 + c - '0', c = gc(); return x; }
ll tim(ll a, ll b, ll m) {
  ull c = (ull)a * (ull)b - (ull)((long double)a / m * b + 0.5L) * (ull)m;
  if (c < (ull)m) return c;
  return c + m;
}
const ll p = 1e9 + 7;
int n, q, type;
ll a[1000005];
gp_hash_table<ll, ll> to;

// 线段树开始
struct node
{
    int l, r;
    ll sum, tim;
}tr[4000005];
void up(int t)
{
    tr[t].sum = (tr[lc].sum + tr[rc].sum) % (p - 1);
}
void init(int t, int l, int r)
{
    tr[t].tim = 1;
    tr[t].l = l;
    tr[t].r = r;
    if (l < r)
    {
        int mid = ((l + r) >> 1);
        init(lc, l, mid);
        init(rc, mid + 1, r);
        up(t);
    }
    else
    {
        tr[t].sum = a[l];
    }
}
int qx, qy;
ll qk;
ll qpow(ll a, ll b, ll p)
{
    ll ans = 1;
    while (b)
    {
        if (b & 1)
            ans = tim(ans, a, p);
        b >>= 1;
        a = tim(a, a, p);
    }
    return ans;
}
void add_t(int t, ll add)
{
    tr[t].tim = tim(tr[t].tim, add, p - 1); // (tr[t].add * add) % (p - 1);
    tr[t].sum = tim(tr[t].sum, add, p - 1); // (tr[t].k * add % (p - 1));
}
void down(int t)
{
    if (tr[t].tim != 1)
    {
        add_t(lc, tr[t].tim);
        add_t(rc, tr[t].tim);
        tr[t].tim = 1;
    }
}
void add(int t)
{
    // printf("t = %d\n", t);
    if (qx <= tr[t].l && tr[t].r <= qy)
    {
        add_t(t, qk);
    }
    else
    {
        int mid = ((tr[t].l + tr[t].r) >> 1);
        down(t);
        if (qx <= mid)
            add(lc);
        if (qy > mid)
            add(rc);
        up(t);
    }
}
ll ans;
ll res;
void get(int t)
{
    if (qx <= tr[t].l && tr[t].r <= qy)
    {
        ans = (ans + tr[t].sum) % (p - 1);
    }
    else
    {
        int mid = ((tr[t].l + tr[t].r) >> 1);
        down(t);
        if (qx <= mid)
            get(lc);
        if (qy > mid)
            get(rc);
    }
}
// 线段树结束

namespace bsgs
{
    ll B, P, M, P_1, inv;
    vector<ll> ind;
    vector<int> pri;
    vector<bool> is;
    unordered_map<ll, ll> to;
    ll BSGS(ll);
    void init(ll P0, ll B0)
    {
        P = P0;
        B = B0;
        inv = qpow(qpow(5, B, p), p - 2, p);
        M = ceill(sqrtl(P));
        is.resize(M + 5);
        ind.resize(M + 5);
        ll k = 1;
        for (int i = 0; i < B; i ++)
        {
            to[k] = i;
            k = tim(k, 5, P);
        }
        is[0] = is[1] = 1;
        P_1 = BSGS(P - 1);
        for (ll i = 2; i <= M + 1; i ++)
        {
            if (!is[i])
            {
                pri.push_back(i);
                ind[i] = BSGS(i);
            }
            for (int j = 0; j < pri.size() && i * pri[j] <= M + 1; j ++)
            {
                is[i * pri[j]] = 1;
                ind[i * pri[j]] = (ind[i] + ind[pri[j]]) % (P - 1);
                if (i % pri[j] == 0)
                    break;
            }
        }
    }
    ll BSGS(ll b)
    {
        ll k = b;
        for (ll i = 0; i <= P / B; i ++)
        {
            if (to.count(k))
            {
                ll res = to[k] + i * B;
                if (res >= 0)
                    return res;
            }
            k = tim(k, inv, P);
        }
        printf("No Solution!\n"); // 调试错误
        return -1;
    }
    ll get(ll b)
    {
        if (b <= M)
            return ind[b];
        ll r = P % b, k = P / b;
        if (r < b - r)
            return ((P_1 + get(r)) % (P - 1) - ind[k] + P - 1) % (P - 1);
        else
            return (get(b - r) - ind[k + 1] + P - 1) % (P - 1);
    }
}
int main()
{
    n = read();
    q = read();
    type = read();
    bsgs::init(p, sqrtl(p * sqrtl(p) / log(p)));
    for (int i = 1; i <= n; ++ i)
    {
        a[i] = read() + 1;
        a[i] = bsgs::get(a[i]);
    }
    init(1, 1, n);
    while (q --)
    {
        int op = read();
        if (op == 1)
        {
            qx = read();
            qy = read();
            qk = read();
            qk = qpow(2, qk, p - 1);
            add(1);
        }
        else
        {
            qx = read();
            qy = read();
            ans = 0;
            get(1);
            ans = ((qpow(5, ans, p) - 1 + p) % p);
            if (type)
                res ^= ans;
            else
                printf("%lld\n", ans);
        }
    }
    if (type)
        printf("%lld\n", res);
    return 0;
}
```
