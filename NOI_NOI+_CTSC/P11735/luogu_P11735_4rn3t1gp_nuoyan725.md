**注：本篇题解是对[这篇题解](https://www.luogu.com.cn/article/dmvkuk4j)更详细的讲解，感谢 [dalao](https://www.luogu.com.cn/user/413065) 让蒟蒻卡过这道毒瘤题目**

在知道通项公式是 $a_n=t \times (\frac{2}{5})^n$ 后，思路就应经很明显了。

我们使用**动态开点线段树**维护区间赋值、区间查询，那么具体如何实现呢？

最朴素的作法是对于线段树维护 5 个值（左右儿子，值，$t$ 的懒标记和 $p$ 的懒标记 ~~因为我太弱了~~），显然会 MLE，而且在下放标记的时候还需要快速幂，时间复杂度为 $O(m \log n \log V)$，其中 $V$ 为值域，考虑优化。

首先，我们用**光速幂**（本质上是根号分治的思想，用来处理底数和模数都应经固定而指数改变的情况）优化掉快速幂的 $\log V$。

其次，将右儿子的标号设置为左儿子标号 +1，可以节省五分之一的空间。

最后，我们令懒标记的值为这个区间开头的值，这样我们就能用这个值拓展到整个区间，还能再节省五分之一的空间。

上代码：

```cpp
#include <bits/stdc++.h>
using namespace std;
#define ll long long
constexpr int N = 5e6 + 10, mod = 1e9 + 9, A = 400000004, B = 333333338, M = 40000;
struct SEG
{
    int ls, dat, tag;
} seg[N];
int n, m, idx = 1, f[M], g[M];
void init()
{
    f[0] = g[0] = 1;
    for (int i = 1; i <= 31623; ++i)
        f[i] = 1ll * A * f[i - 1] % mod;
    for (int i = 1; i <= mod / 31623; ++i)
        g[i] = 1ll * g[i - 1] * f[31623] % mod;
}
int fp(int x)
{
    x %= (mod - 1);
    return 1ll * f[x % 31623] * g[x / 31623] % mod;
}
int Val(int t, int len)
{
    return 1ll * (1 - fp(len) + mod) % mod * t % mod * B % mod;
}
#define ls(x) seg[x].ls
#define rs(x) (seg[x].ls + 1)
#define mid ((l + r) >> 1)
void push_up(int x)
{
    seg[x].dat = seg[seg[x].ls].dat + seg[seg[x].ls + 1].dat;
    if (seg[x].dat >= mod)
        seg[x].dat -= mod;
}
void change(int x, int t, int l, int r)
{
    seg[x].tag = t, seg[x].dat = Val(t, r - l + 1);
}
void push_down(int x, int l, int r)
{
    if (!seg[x].tag)
        return;
    change(seg[x].ls, seg[x].tag, l, mid);
    change(seg[x].ls + 1, 1ll * seg[x].tag * fp(mid - l + 1) % mod, mid + 1, r);
    seg[x].tag = 0;
}
int updata(int x, int l, int r, int L, int R, int t, int cnt = 0)
{
    if (L <= l && r <= R)
        return change(x, t, l, r), r - l + 1;
    if (!seg[x].ls)
        seg[x].ls = ++idx, ++idx;
    push_down(x, l, r);
    if (L <= mid)
        cnt += updata(seg[x].ls, l, mid, L, R, t), t = 1ll * t * fp(cnt) % mod;
    if (mid < R)
        cnt += updata(seg[x].ls + 1, mid + 1, r, L, R, t);
    push_up(x);
    return cnt;
}
int query(int x, int l, int r, int L, int R, int res = 0)
{
    if (L <= l && r <= R)
        return seg[x].dat;
    if (!seg[x].ls)
    {
        return (Val(seg[x].tag, min(R - l + 1, r - l + 1)) - Val(seg[x].tag, max(L - l, 0)) + mod) % mod;
    }
    push_down(x, l, r);
    if (L <= mid)
        res += query(seg[x].ls, l, mid, L, R);
    if (mid < R)
        res += query(seg[x].ls + 1, mid + 1, r, L, R);
    return res % mod;
}
signed main()
{
    init();
    ios::sync_with_stdio(false), cin.tie(0);
    cin >> n >> m;
    int op, l, r, t, p, lans = 0;
    while (m--)
    {
        cin >> op >> l >> r;
        l ^= lans, r ^= lans;
        if (op == 1)
        {
            cin >> t >> p;
            updata(1, 1, n, l, r, 1ll * t * fp(p) % mod);
        }
        else
        {
            cout << (lans = query(1, 1, n, l, r)) << '\n';
        }
    }
    return 0;
}
```

若有错误，欢迎指出。
