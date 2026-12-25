[Blog](https://www.cnblogs.com/zhr0102/p/19749909)

正着考虑构造出方案很不好做，我们考虑从最终的结果观察方案的形态。

假设最终方案的前 $x$ 个篮子全部被放满，那么我们可以将这些篮子按照前 $x$ 个、后 $n - x$ 个分为两部分。现在我们重新分配糖果的位置，为了使得前 $x$ 个篮子里每个篮子都有 $k$ 个糖果，我们只需要使得前 $x$ 个篮子中一共有 $kx$ 个糖果即可。原因在于我们可以一层一层地去叠放糖果，同一个人最多只会给这 $kx$ 个糖果贡献 $x$ 个，因此不会有人重复放到一个篮子里。

上面的分析启示我们从“前 $x$ 个篮子放置糖果总数 $S$”的角度分析问题。注意到前 $x$ 个篮子可能的放置糖果总数 $S$ 是一个区间 $[l, r]$，我们只需要判断 $kx \in [l, r]$ 是否成立即可。

> 对“前 $x$ 个篮子可能的放置糖果总数是一个区间 $[l, r]$”的证明：    
> 称前 $x$ 个篮子在集合 $A$ 中，其余的篮子在集合 $B$ 中。     
> 假设当前的方案里 $A$ 集合放置了 $r$ 个糖果，那么我们尝试找到 $A$ 集合里的任意一个人的任意一块糖果，如果这个人在 $B$ 集合里仍有未放置糖果的篮子，就将 $A$ 集合里的这颗糖果放进 $B$ 集合里，使得 $S\gets S-1$。     
> 如果所有人在 $B$ 集合里都没有未放置糖果的篮子，此时就对应着 $S$ 的最小值 $l$。因为要贪心地使得 $A$ 集合内的糖果数最少，就得尽可能把糖果放入 $B$ 集合中。

对于固定的 $x$，贪心地构造出 $S$ 的上下界 $l, r$，如果要使得 $S$ 最大，就把糖果尽可能地向 $A$ 集合中放置，反之同理。

可以得到 $r = \sum_{i = 1}^n \min\{a_i, x\}, l = \sum_{i = 1}^n\max\{0, a_i - (m - x)\}$。

代入 $S = kx$，解不等式，移项后得：

$$\left\{\begin{matrix}\sum_{i = 1}^n \min\{a_i, x\} -kx \ge 0 \\\sum_{i = 1}^n\max\{0, a_i - (m - x)\} - kx \le 0\end{matrix}\right.$$

把左侧的式子当做函数进行分析，观察它们在 $x\in [0, m]$ 时的单调性。以第一个式子为例，当 $x\gets x+1$ 时，$kx$ 增大了 $k$，而前半部分的和式增大了 $\mathrm{cnt}_{a_i > x}$。注意到 $\mathrm{cnt}_{a_i > x}$ 单调不升，因此总体的增量单调不升，整体的函数图像从 $(0, 0)$ 开始呈单峰状，直到临界点 $x'$ 后函数值小于 $0$。我们可以二分出这个临界点，就可以求出 $x$ 最大值的一个约束条件。

第二个不等式也是同样的分析方式，只是要加一个换元操作，令 $t = m - x$ 进行分析。得到结论：可以二分出第一个 $t$ 使得 $\sum_{i = 1}^n \max\{0, a_i - t\}-k(m-t) \le 0$，然后进而求出 $x$ 最大值的另一个约束条件。

两个约束条件取最小值即为答案。

最后的数据结构部分可以使用二分 + BIT 维护前缀后缀的个数和与数值和，时间复杂度 $O(n\log n \log V)$。如果使用权值线段树上二分优化，则可以做到时间复杂度 $O(n\log V)$，但是需要动态开点，常数和代码难度都比较大。

代码采用了二分 + BIT 的做法。

```cpp
#include <bits/stdc++.h>
#include <bits/extc++.h>
#define fi first
#define se second
#define eb(x) emplace_back(x)
#define pb(x) push_back(x)
#define lc(x) (tr[x].ls)
#define rc(x) (tr[x].rs)
using namespace std;
using namespace __gnu_pbds;
typedef long long ll;
typedef unsigned long long ull;
typedef unsigned int uint;
typedef long double ldb;
typedef __int128 i128;
using pi = pair<int, int>;
using pl = pair<ll, ll>;
const int N = 1e6 + 10, AMX = 1000000;
const ll inf = 0x3f3f3f3f3f3f3f3f;
ll n, q, a[N];
inline int lowbit(int x)
{
    return (x & (-x));
}
struct BIT_prefix{
    ll sm[N], tot[N];
    inline void update(int x, int typ)
    {
        ll val = x;
        while(x <= AMX)
        {
            if(typ == -1)
            {
                sm[x] -= val;
                tot[x]--;
            }
            else
            {
                sm[x] += val;
                tot[x]++;
            }
            x += lowbit(x);
        }
    }
    inline pl query(ll p)
    {
        if(p <= 0) return {0, 0};
        p = min(p, ll(AMX));
        ll smval = 0, totval = 0;
        while(p)
        {
            smval += sm[p];
            totval += tot[p];
            p -= lowbit(p);
        }
        return {smval, totval};
    }
} tr_1;

struct BIT_suffix{
    ll sm[N], tot[N];
    inline void update(int x, int typ)
    {
        ll val = x;
        while(x)
        {
            if(typ == -1)
            {
                sm[x] -= val;
                tot[x]--;
            }
            else
            {
                sm[x] += val;
                tot[x]++;
            }
            x -= lowbit(x);
        }
    }
    inline pl query(ll p)
    {
        if(p > AMX) return {0, 0};
        p = max(p, 1ll);
        ll smval = 0, totval = 0;
        while(p <= AMX)
        {
            smval += sm[p];
            totval += tot[p];
            p += lowbit(p);
        }
        return {smval, totval};
    }
} tr_2;

inline void solve(ll m, ll k)
{
    ll x = inf;
    ll l = 0, r = m + 1, mid;
    while(l < r)
    {
        mid = (l + r) >> 1;
        pl res = tr_1.query(mid);
        if(res.fi + (n - res.se) * mid - k * mid < 0) r = mid;
        else l = mid + 1;
    }
    x = min(x, l - 1);

    l = 0, r = m + 1;
    while(l < r)
    {
        mid = (l + r) >> 1;
        pl res = tr_2.query(mid);
        if(res.fi - res.se * mid - k * (m - mid) <= 0) r = mid;
        else l = mid + 1;
    }    
    x = min(x, m - l);
    cout << x << "\n";
}

int main()
{
    // freopen("P15681.in", "r", stdin);
    // freopen("P15681.out", "w", stdout);
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    int cid;
    cin >> cid >> n >> q;
    for(int i = 1; i <= n; i++)
    {
        cin >> a[i];
        tr_1.update(a[i], 1);
        tr_2.update(a[i], 1);
    }
    while(q--)
    {
        ll op, x, y;
        cin >> op >> x >> y;
        if(op == 1)
        {
            tr_1.update(a[x], -1);
            tr_2.update(a[x], -1);
            a[x] = y;
            tr_1.update(a[x], 1);
            tr_2.update(a[x], 1);
        }
        else solve(x, y);
    }
    return 0;
}
```
