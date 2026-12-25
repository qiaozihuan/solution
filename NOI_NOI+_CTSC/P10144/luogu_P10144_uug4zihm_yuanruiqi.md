感谢本题赠予的 $100pts$ 让我混了个 Ag。

### 算法一

注意到每一次跳跃只需要关心 $h_i,2L-h_i,h_{i-1},2L-h_{i-1}$ 的相对大小关系，若两个 $L$ 的值对任意 $i$ 的上式关系不会有影响，则称它们是本质相同的。

枚举所有本质不同 $L$ 暴力计算，复杂度 $O(n^3)$，难以优化。

### 算法二

考虑一个二元组 $(u,v)$ 满足条件时，合法的 $L$ 的取值，注意到它是一段区间。

显然可以区间 DP。设 $f_{l,r,0/1}$ 为二元组 $(l,r)$ 满足条件，且 $r$ 点位于 $h_i$ 或 $2L-h_i$，$L$ 可以取值的范围。不妨用 $\&$ 和 $|$ 表示区间交和并。转移有

$$f_{l,r,0} = f_{l,r-1,1} \ \& \  (-\infty,\frac{h_{i-1}+h_{i}}{2})$$

$$f_{l,r,1} = f_{l,r-1,0} \ \& \ (\frac{h_{i-1}+h_i}{2},+\infty)$$

另外当 $h_{i-1}\lt h_i$ 时可以给 $f_{l,r,0}$ 并上 $f_{l,r-1,0}$；$h_{i-1}\gt h_i$ 时可以给 $f_{l,r,1}$ 并上 $f_{l,r-1,1}$。不难发现若 $h$ 连续出现 $3$ 次相同数字，$f_{l,r,0/1}$ 会成为空集，不影响正确性。

实现是可以将 DP 最高维消去，空间复杂度 $O(n)$，时间复杂度 $O(n^2)$ 但是可以当 DP 到空集时主动退出，可以通过纯随机数据，听说能多拿 $4$ 分。

### 算法三

首先对于任意区间 $a,b$，注意到 $a \ \& \ (b\ | \ c) = a \ \& \ b \ | \ a \ \& \ c$，也就是区间交并满足分配率，可以使用矩阵乘法刻画递推，线段树维护矩乘进行 DDP，以 $O(\log n)$ 复杂度获取对某一个二元组 $(l,r)$ 查询 DP 的值。

不难想到对于每个左端点，二分线段树或线段树上二分，找到结果不为空集的最大右端点。复杂度 $O(n\log^2 n)$ 或 $O(n\log n)$。

### 算法四

基于算法二的剪枝，我们注意到当 $l$ 递增时，DP 不为空集的最大右端点 $r$ 单调不降。保留算法二的主要过程的同时，使用双指针的思想，结合算法三。将左端点 $l$ 推到 $l + 1$ 时，以 $O(\log n)$ 的复杂度获取上一次最大右端点 $r$ 处 DP 的新值即线段树上 $(l+1,r)$。时间复杂度 $O(n\log n)$。

### 赛时代码

```cpp
#include <bits/stdc++.h>
using namespace std;
using i64 = long long;
constexpr int maxn = 500000 + 100;
constexpr i64 inf = 0x3f3f3f3f3f3f3f3f;
struct node
{
    i64 l, r;
    inline bool check() const
    {
        return l <= r;
    }
    node(i64 _l=0, i64 _r=0) : l(_l), r(_r) {}
} f[maxn][2];
node operator&(const node a, const node b)
{
    return node(max(a.l, b.l), min(a.r, b.r));
}
node operator|(const node a, const node b)
{
    if (!a.check()) return b;
    if (!b.check()) return a;
    return node(min(a.l, b.l), max(a.r, b.r));
}
void operator|=(node& a, const node b)
{
    if (!a.check()) return a = b, void();
    if (!b.check()) return;
    a.l = min(a.l, b.l);
    a.r = max(a.r, b.r);
}
i64 a[maxn];
struct matrix
{
    node a, b, c, d;
} t[maxn << 2];
inline matrix operator*(const matrix& a, const matrix& b)
{
    matrix c;
    c.a = (a.a & b.a) | (a.b & b.c);
    c.b = (a.a & b.b) | (a.b & b.d);
    c.c = (a.c & b.a) | (a.d & b.c);
    c.d = (a.c & b.b) | (a.d & b.d);
    return c;
}
void build(int rt, int l, int r)
{
    if (l == r)
    {
        t[rt].a = (a[r - 1] < a[r] ? node(-inf, inf) : node(1, 0));
        t[rt].b = node(-inf, (a[r - 1] + a[r]) / 2 - 1);
        t[rt].c = node((a[r - 1] + a[r]) / 2 + 1, inf);
        t[rt].d = (a[r - 1] > a[r]) ? node(-inf, inf) : node(1, 0);
        return;
    }
    int mid = (l + r) >> 1;
    build(rt << 1, l, mid);
    build(rt << 1 | 1, mid + 1, r);
    t[rt] = t[rt << 1 | 1] * t[rt << 1];
}
matrix query(int rt, int l, int r, int L, int R)
{
    if (L <= l && r <= R) return t[rt];
    int mid = (l + r) >> 1;
    if (L <= mid && mid < R) return query(rt << 1 | 1, mid + 1, r, L, R) * query(rt << 1, l, mid, L, R);
    if (L <= mid) return query(rt << 1, l, mid, L, R);
    return query(rt << 1 | 1, mid + 1, r, L, R);
}
int main()
{
    freopen("mirror.in", "r", stdin);
    freopen("mirror.out", "w", stdout);
    ios::sync_with_stdio(0);
    cin.tie(0);
    int n;
    cin >> n;
    for (int i=1;i<=n;++i) cin >> a[i], a[i] <<= 3;
    i64 ans = 0;
    build(1, 1, n);
    matrix b;
    b.b = b.d = node(1, 0);
    b.a = b.c = node(-inf, inf);
    int lstj = -1;
    for (int i=1;i<n;++i)
    {
        if (lstj <= i) f[i][0] = f[i][1] = node(-inf, inf), lstj = i;
        else
        {
            matrix x = query(1, 1, n, i + 1, lstj) * b;
            f[lstj][0] = x.a, f[lstj][1] = x.c;
        }
        int ok = 1;
        for (int j=lstj+1;j<=n;++j)
        {
            f[j][0] = f[j][1] = node(1, 0);
            if (a[j - 1] < a[j]) f[j][0] = f[j - 1][0];
            f[j][0] |= (node(-inf, (a[j - 1] + a[j]) / 2 - 1) & f[j - 1][1]);
            if (a[j] < a[j - 1]) f[j][1] = f[j - 1][1];
            f[j][1] |= (node((a[j - 1] + a[j]) / 2 + 1, inf) & f[j - 1][0]);
            if (f[j][0].check() || f[j][1].check());
            else
            {
                ok = 0;
                lstj = j - 1;
                break;
            }
        }
        if (ok) lstj = n;
        ans += lstj - i;
    }
    cout << ans << '\n';
    return 0;
}

```
