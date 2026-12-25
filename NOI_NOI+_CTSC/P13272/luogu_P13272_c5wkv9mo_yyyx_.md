- 2025.7.19 upd：增加了 $O(n^2\log n) \to O(n^2)$ 的优化方法。

玩一下这个样例，感觉这个“修改操作”结束后，序列可以被刻画为三种情况：

1. `0 0...0 0 x`，即一段始终满足 $h_{i-1}\le a_i$ 的序列，其中 $h_p$ 表示 $a_p$ 操作后的值；
2. `x 0 0...0 0`，即一段始终满足 $h_{i+1}<a_i$ 的序列；
3. 一段无操作的序列。

---

### 求 $\max F(D)$。

第三种情况没有贡献，dp 转移的时候注意一下就行了。

对于前两种情况，我们可以对于每个点 $i$，预处理出 $x = a_i$ 的所有形如一、二两种情况的区间。具体实现可以从每个点开始向左向右扩展，不满足限制后就 break。这里显然是 $O(n^2)$ 的。

下文称满足 $x = a_i$ 的第一种情况的区间集合为 $L_i$，第二种情况的区间集合为 $R_i$。

定义 $f_i$ 表示考虑到 $i$ 时 $1\sim i$ 整个区间的 $\max F(D)$。有以下转移：

- 不选，$f_i\gets \max(f_i,f_{i-1})$。

- 选第一种情况，$[p,i]\in L_i$，$f_i\gets \max(f_i, f_{p-1}+val(p,i))$。

  一般的，$val(p,i)=\sum_{j=p}^{i-1} b_j$。注意我们还有 $h_{i-1}=a_i$ 的情况，需要特判转移时 $val(p,i)=\sum_{j=p}^{i} b_j$（包含 $b_j$）。

- 选第二种情况，$[i,p]\in R_i$，$f_p\gets \max(f_p, f_{i-1}+\sum_{j=i+1}^{p} b_j)$。

- 两种情况同时存在，$[l,i]\in L_i$，$[i,r]\in R_i$，$f_r\gets \max(f_r,f_{l-1}+\sum_{j=l}^{r} b_j-b_i)$。应保证 $h_{i-1}+h_{i+1}<a_i$。

读者可能对一些转移的限制感到疑惑，这些限制将在求 $\sum G(D)$ 部分解释。

瓶颈在于上面**两种情况同时存在**的转移，直接枚举两个集合转移是 $O(n^3)$ 的。

我们发现，最严格的限制是 $h_{i-1}+h_{i+1}<a_i$。在满足该条件时，我们随意更换枚举顺序，转移成分都是一部分区间的 $\max (f_{l-1}+\sum_{j=l}^{i-1} b_j)$ 与 $\sum_{j=i+1}^{r} b_j$ 之和。

注意到这两个式子很单纯可爱！左式仅包含与 $l$ 相关的项，右式仅包含与 $r$ 相关的项，而转移限制又仅仅是 $h_{i-1}+h_{i+1}<a_i$。

对每个 $i$ 的 $L_i$ 内的区间按 $h_{i-1}$ 排序（不同的区间对应的 $h_{i-1}$ 显然不一定相同，读者自行思考），$R_i$ 内的区间按 $h_{i+1}$ 排序。

双指针外层维护 $R_i$ 当前的 $Rval=\sum_{j=i+1}^{r} b_j$，内层维护 $L_i$ 内已经合法的区间的 $Lval = \max(f_{l-1}+\sum_{j=l}^{i-1} b_j)$，转移即 $f_r\gets \max(f_r,Lval + Rval)$。其中 $r$ 为当前外层枚举到的区间 $[i,r]$ 中的 $r$。

瓶颈在于 $n$ 次排序，总复杂度 $O(n^2\log n)$。

---

### 求 $\sum G(D)$。

容易发现上述转移实际是枚举了所有情况，在求 $\max F(D)$ 时可以同步计算。

具体的，当转移形如 $f_i\gets f_j+\sum b_p$ 时，令 $g_i$ 表示考虑到 $i$ 时 $1\sim i$ 整个区间的 $\sum G(D)$。根据乘法原理，易得 $g_i\gets g_i + g_j\times \prod c_p$。另外的，$g_i\gets g_{i-1}$。

我们来考虑这样子计数为什么是对的。

根据乘法原理和 $g_i$ 定义，若当前位置不选，相当于继承 $1\sim i-1$ 的 $\sum G(D)$。若选择，相当于前面所有情况都与当前选择的贡献产生一次贡献。

然后是**不重不漏**的问题。

考虑以下序列：

`1 3 2 3 1`

容易找到合法区间 $[1,3]\in L_3,[1,3]\in R_1$。

如果对区间 $[1,3]\in R_1$ 的限制为 $h_{i+1}\le a_i$，那么就会产生两次贡献，他们的结果都会是把前面三个全部拿走。

所以我们钦定 $L_i$ 区间可以“伸向”$a_i$，而 $R_i$ 不能，避免算重。

另外的，在预处理 $L_i$ 区间时，若一次伸长后 $h_i = 0$，则直接退出。考虑 $h_i = 0$ 时延长序列其实等价于 $x = 0$，我们把它视作结尾。则其一定可以和另一个在后面与他相邻的合法区间拼出一个大区间。$h_i = 0$ 时不退出在上一问是没关系的，但在这一问会导致算重。

考虑另一个序列：

`1 3 4 3 1`

容易找到合法区间 $[1,3]\in L_3,[3,5]\in R_3,[1,5]\in L_5$。

若**两种情况同时存在**的转移条件为 $h_{i-1}+h_{i+1}\le a_i$，即包含 $a_i$，则 $[1,3]\in L_3,[3,5]\in R_3$ 在这里的转移，可以和 $[1,5]\in L_5$ 在**第一种情况**转移时，被多次统计。

这种情况即：**$L_i$ 中的区间本身等价于了 $L_j$ 和 $R_j$ 的区间并**。这种情况仅会在 $h_{i-1}+h_{i+1} = a_i$ 时出现，证明显然。故令转移条件为 $h_{i-1}+h_{i+1} < a_i$。

---

综上，总复杂度为 $O(n^2\log n)$，空间复杂度为 $O(n^2)$。

这个 $\log n$ 来自于 `std::sort`，常数小到可以轻松通过了。但是仍然存在一个简单的优化方法。

注意瓶颈部分。对于每个 $i$，区间长度按奇偶性分开，长度奇偶性相同的 $[x,i]\in L_i$ 和 $[i,y]\in R_i$，其 $h_{i-1}$ 和 $h_{i+1}$ 分别根据 $x$ 和 $y$ 单调不减。

具体的，若有长度奇偶性相同的区间 $[1,5],[1,3]$。

在 $[1,5]$ 中，$h_2 = a_2-a_3+a_4-a_5$；在 $[1,3]$ 中，$h_2' = a_2-a_3$。根据我们对合法区间的定义，显然有 $0\le a_4-a_5<a_2-a_3$，容易推广到所有情况。

那么我们根据长度奇偶性分开储存区间，最后将两个集合归并起来。每次复杂度是 $O(n)$ 的，总复杂度 $O(n^2)$。

以下是一份 $O(n^2\log n)$ 的实现，读者若理解该做法，改为 $O(n^2)$ 是容易的。

代码为了美观省略了 FastIO 和 Modint。

```cpp
#include <bits/stdc++.h>
using namespace std;
namespace __FastIO
{
}

namespace __StaticModInt32
{
};
using imt = __StaticModInt32::ModInt32<1000000007>;

// #define ONLINE_JUDGE
#ifdef ONLINE_JUDGE
#define cin __FastIO::InputHelper::get_instance()
#define cout __FastIO::OutputHelper::get_instance()
#define endl '\n'
#endif
const int N = 5e3 + 5;
typedef long long ll;
const ll inf = 1e18;

int n, a[N], b[N], c[N];
vector<tuple<ll, imt, int, int>> L[N], R[N];
ll f[N];
imt g[N];

void Main()
{
    cin >> n;
    for (int i = 1; i <= n; i++)
        cin >> a[i];
    for (int i = 1; i <= n; i++)
        cin >> b[i];
    for (int i = 1; i <= n; i++)
        cin >> c[i];
    for (int i = 1; i <= n; i++)
        L[i].clear(), R[i].clear();
    for (int i = 1; i <= n; i++)
    {
        ll val = b[i];
        int res = a[i];
        imt mul = c[i];
        for (int j = i + 1; j <= n; j++)
        {
            if (a[j] < res)
                break;
            L[j].emplace_back(val, mul, i, res);
            mul *= c[j];
            val += b[j];
            res = a[j] - res;
            if (!res)
                break;
        }
    }
    for (int i = n; i > 0; i--)
    {
        ll val = b[i];
        int res = a[i];
        imt mul = c[i];
        for (int j = i - 1; j > 0; j--)
        {
            if (a[j] <= res)
                break;
            R[j].emplace_back(val, mul, i, res);
            mul *= c[j];
            val += b[j];
            res = a[j] - res;
        }
    }
    for (int i = 1; i <= n; i++)
    {
        sort(L[i].begin(), L[i].end(), [](const auto &x, const auto &y)
             { return get<3>(x) < get<3>(y); });
        sort(R[i].begin(), R[i].end(), [](const auto &x, const auto &y)
             { return get<3>(x) > get<3>(y); });
    }
    fill(f + 1, f + n + 1, -inf);
    fill(g + 1, g + n + 1, 0);
    f[0] = 0;
    g[0] = 1;
    for (int i = 1; i <= n; i++)
    {
        f[i] = max(f[i], f[i - 1]);
        g[i] += g[i - 1];
        auto lit = L[i].begin();
        auto rit = R[i].begin();
        imt equal = 0;
        ll Max = -inf;
        while (rit != R[i].end())
        {
            while (lit != L[i].end() && get<3>(*lit) + get<3>(*rit) < a[i])
            {
                Max = max(Max, f[get<2>(*lit) - 1] + get<0>(*lit));
                equal += g[get<2>(*lit) - 1] * get<1>(*lit);
                ++lit;
            }
            f[get<2>(*rit)] = max(f[get<2>(*rit)], get<0>(*rit) + Max);
            g[get<2>(*rit)] += equal * get<1>(*rit);
            ++rit;
        }
        for (auto &[lval, lmul, lpos, lres] : L[i])
        {
            if (lres == a[i])
            {
                f[i] = max(f[i], f[lpos - 1] + lval + b[i]);
                g[i] += g[lpos - 1] * lmul * c[i];
            }
            else
            {
                f[i] = max(f[i], f[lpos - 1] + lval);
                g[i] += g[lpos - 1] * lmul;
            }
        }
        for (auto &[rval, rmul, rpos, rres] : R[i])
        {
            f[rpos] = max(f[rpos], f[i - 1] + rval);
            g[rpos] += g[i - 1] * rmul;
        }
    }
    cout << f[n] << ' ' << g[n] << endl;
}

signed main()
{
#ifdef ONLINE_JUDGE
    freopen("sequence.in", "r", stdin);
    freopen("sequence.out", "w", stdout);
#endif
    int TaskId = 0, TaskCnt = 1;
    cin >> TaskId >> TaskCnt;
    while (TaskCnt--)
        Main();

    return 0;
}
```
