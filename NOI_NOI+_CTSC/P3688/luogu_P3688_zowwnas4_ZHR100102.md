[Blog](https://www.cnblogs.com/zhr0102/p/19190880)

注意到这个树状数组等效于求的是后缀和，于是题意被转化为询问 $[l - 1, r - 1], [l, r]$ 的和是否相等。显然相等时满足 $a_{l - 1} = a_r$。

一个常见的错误思路是维护每个位置当前为 $0/1$ 的概率，然后用矩阵维护一下修改，查询的时候把 $l - 1, r$ 位置的贡献统计上即可。

但是这实际上是错误的，例如如果我们只对区间 $[l, r]$ 进行一次修改，那么 $\bm{a_x, a_y(l\le x \le y \le r)}$ **各自为 $\bm{0/1}$ 的概率则不是独立的**。因为我只进行了一次修改，$a_x = 1$ 时 $a_y = 0$ 的概率就为 $1$，而 $a_x = 0$ 时概率又不同了。因此不能简单地相乘。

这也启发我们使用 $(x, y)$ 点对来表示最终的答案，**刻画在二维平面上**。设 $f(x, y)$ 表示最终 $a_x\ne a_y$ 的概率（使用不等关系作定义的原因是方便初始化）。把点对画在平面上，并强制 $x < y$，可以画出如下图的情景：

![](https://cdn.luogu.com.cn/upload/image_hosting/9m3a24tq.png)



对区间 $[l, r]$ 进行一次操作，发现会对上述三种不同颜色的区间造成影响。我们对每个部分分别进行讨论，并定义常量 $p$ 表示 $\dfrac{1}{r - l+1}$ 的值：
- 蓝色矩形：此时 $x < L_1$，一定不会被反转。而 $L_2\le y\le R_2$，有 $p$ 的概率被反转。可以列出转移式：$f'(x, y) = p\times (1 - f(x, y)) + (1 - p)\times f(x, y)$。
- 黄色矩形：同理，此时 $x$ 被反转的概率也为 $p$，可得：$f'(x, y) = p\times (1 - f(x, y)) + (1 - p)\times f(x, y)$。
- 红色三角：三角形不好处理，我们把它**转化为矩形**来覆盖，只要我们不查询 $y = x$ 下方的区域即可。此时 $L_1\le x \le R_1, L_2\le y \le R_2$，而 $x, y$ 都不被反转的概率为 $\dfrac{\frac{(r - l)(r - l - 1)}{2}}{\frac{(r - l + 1)(r-l)}{2}} = \dfrac{r - l - 1}{r - l +1}$，因此有一个被反转的概率为 $1 - \dfrac{r - l - 1}{r - l +1} = \dfrac{2}{r - l+1} = 2p$。更新为：$f'(x, y) = 2p\times (1 - f(x, y)) + (1 - 2p) \times f(x, y)$。

注意到这三种修改都是通过有一个反转的概率去计算新的值的，所以我们可以使用一个函数计算去简化代码。

那么如何维护信息的合并？感性理解发现**操作是无序的**，任意顺序执行的操作最终导致的概率都相同，因此直接上标记永久化即可。

特别注意 $l = 1$ 的情况，九条为了避免越界把 $0$ 特判了一下，同时这个特判也导致了我们在求后缀和的时候需要特判。这种情况可以归纳为求 $[1, r], [r, n]$ 和相等的概率。我们使用内层线段树再多记录一次，然后根据已加入的区间个数分类讨论即可。具体可以看代码里的分类讨论。

使用**动态开点的线段树套线段树**即可做到时间复杂度 $O(n\log^2n)$。

```cpp
#include <bits/stdc++.h>
#define fi first
#define se second
#define eb(x) emplace_back(x)
#define pb(x) push_back(x)
#define lc(x) (tr[x].ls)
#define rc(x) (tr[x].rs)
using namespace std;
typedef long long ll;
typedef unsigned long long ull;
typedef long double ldb;
using pi = pair<int, int>;
const int N = 100005;
const ll mod = 998244353;
int n, m;
ll qpow(ll a, ll b)
{
    ll res = 1;
    while(b)
    {
        if(b & 1) res = (res * a) % mod;
        b >>= 1;
        a = (a * a) % mod;
    }
    return res;
}
void combine(int &x, ll f)
{
    x = int(((1ll * x * (1 - f) % mod + 1ll * (1 - x) * f % mod) % mod + mod) % mod);
}
struct NodeY{
    int ls, rs, val;
};
struct SegY{
    NodeY tr[500 * N];
    int idx = 0, root2;
    void update(int &p, int l, int r, int ql, int qr, int f)
    {
        if(!p) p = ++idx;
        if(ql <= l && r <= qr)
        {
            combine(tr[p].val, f);
            return;
        }
        int mid = (l + r) >> 1;
        if(ql <= mid) update(lc(p), l, mid, ql, qr, f);
        if(qr >= mid + 1) update(rc(p), mid + 1, r, ql, qr, f);
    }
    int query(int p, int l, int r, int pos)
    {
        if(p == 0) return 0;
        if(l == pos && r == pos) return tr[p].val;
        int mid = (l + r) >> 1;
        int res = tr[p].val;
        if(pos <= mid) combine(res, query(lc(p), l, mid, pos));
        else combine(res, query(rc(p), mid + 1, r, pos));
        return res;
    }
}segy;
struct NodeX{
    int ls, rs, root;
};
struct SegX{
    NodeX tr[4 * N];
    int idx = 0, root;
    void update(int &p, int l, int r, int ql, int qr, int qx, int qy, int f)
    {
        if(!p) p = ++idx;
        if(ql <= l && r <= qr)
        {
            segy.update(tr[p].root, 0, n, qx, qy, f);
            return;
        }
        int mid = (l + r) >> 1;
        if(ql <= mid) update(lc(p), l, mid, ql, qr, qx, qy, f);
        if(qr >= mid + 1) update(rc(p), mid + 1, r, ql, qr, qx, qy, f);
    }
    int query(int p, int l, int r, int qx, int qy)
    {
        if(!p) return 0;
        int res = segy.query(tr[p].root, 0, n, qy);
        if(l == qx && r == qx) return res;
        int mid = (l + r) >> 1;
        if(qx <= mid) combine(res, query(lc(p), l, mid, qx, qy));
        else combine(res, query(rc(p), mid + 1, r, qx, qy));
        return res;
    }
}segx;
int main()
{
    //freopen("sample.in", "r", stdin);
    //freopen("sample.out", "w", stdout);
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    cin >> n >> m;
    int qcnt = 0;
    while(m--)
    {
        int op, l, r;
        cin >> op >> l >> r;
        if(op == 1)
        {
            ll p = qpow(r - l + 1, mod - 2);
            segx.update(segx.root, 0, n, 0, l - 1, l, r, p);
            if(r + 1 <= n)
                segx.update(segx.root, 0, n, l, r, r + 1, n, p);
            segx.update(segx.root, 0, n, l, r, l, r, 2 * p % mod);
            segy.update(segy.root2, 0, n, l, r, p);
            qcnt ^= 1;
        }
        else
        {
            if(l == 1)
            {
                if(qcnt) cout << segy.query(segy.root2, 0, n, r) << "\n";
                else cout << ((1 - segy.query(segy.root2, 0, n, r)) % mod + mod) % mod << "\n";
                continue;
            }
            l--;
            cout << ((1 - segx.query(segx.root, 0, n, l, r)) % mod + mod) % mod << "\n";
        }
    }
    return 0;
}
```
