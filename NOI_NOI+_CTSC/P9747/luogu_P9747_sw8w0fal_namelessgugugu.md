解法什么的不重要，主要是想展示调了好久的码风奇异的代码。

#### 题意

定义一个长度为 $m$ 的序列 $\{v_i\}$ 是合法的，当且仅当可以通过若干次以下操作使 $v_i$ 全部相同：

- 选择四个 $[1, m]$ 内整数 $l_1, r_1, l_2, r_2$（$l_1 \leq r_1, l_2 \leq r_2, r_1 - l_1 = r_2 - l_2$），满足 $\{v_i\}$ 的子串 $[l_1, r_1]$ 的所有元素的按位或等于子串 $[l_2, r_2]$ 的所有元素的按位或，然后将 $[l_1, r_1]$ 的元素复制下来，粘贴到 $[l_2, r_2]$ 上。允许这两个子串有交。

给定长为 $n$ 的整数序列 $\{a_i\}$，$q$ 次询问给定 $l, r$，求 $\{a_i\}$ 的子串 $[l, r]$ 内的最长合法子串长度。

$1 \leq n, q \leq 2 \cdot 10^6$。

#### 题解

先寻找序列合法的条件，注意到整个序列的按位或始终不改变（设其为 $x$），同时不会凭空出现新的数，因此序列最终全部变成 $x$，而且初始时至少有一个元素等于 $x$。

如果序列长度为 $1$，显然合法；否则如果有至少两个 $x$，不妨设为 $v_a = v_b = x$ 且 $a < b$，则令 $(l_1, r_1, l_2, r_2) = (1, a, b - a, b - 1)$ 就可以把两个 $x$ 放到一起，此后进行操作 $(b - 1, b, b, b+1)$ 和 $(b - 1, b, b - 2, b - 1)$ 就可以不断地扩张 $x$ 的范围，从而序列合法。

最棘手的情况是恰有一个 $v_a = x$，如果 $[1, a - 1]$ 或 $[a + 1, m]$ 的按位或有至少一个是 $x$，那么进行 $(2, a, 1, a - 1)$ 或 $(a, m - 1, a + 1, m)$ 就又可以创造出两个相邻的 $x$。

然而如果这俩的按位或都小于 $x$，是否可以通过其他操作让它们等于 $x$ 呢？答案是不行。设 $y$ 和 $z$ 分别表示 $x$ 之前和之后的元素按位或，如果一次操作不涉及 $x$ 位置的变动，那么 $y$ 和 $z$ 显然是不变的，否则以 $x$ 向后移为例，$x$ 后的元素变少了，所以 $z$ 不会变大，而 $x$ 前的元素虽然增加了，但是增加的都是前面已经有的，所以 $y$ 不会变，因此无论如何都不会让 $y$ 和 $z$ 变大到与 $x$ 相等。

整理一下，可以得到序列合法的充要条件：存在一个 $k \in [1, m]$ 满足 $v_k = x$，且 $\max\{x_{1, k - 1}, x_{k+1, m}\} = x$，其中 $x_{l, r}$ 表示子串 $[l, r]$ 的元素按位或。

回到原问题，如果只询问一次 $[1, n]$，则可以考虑枚举 $k \in [1, n]$，分别找到最小的 $l$ 和最大的 $r$ 满足 $x_{l, k} = x_{k, r} = a_k$，如果该区间合法则将 $r-l+1$ 计入答案。

而对于多组询问，如果某一个 $k$ 对应的 $[l, r]$ 被完全包含于询问区间 $[L, R]$，则应直接计入答案，这是容易实现的。否则需要额外检验 $[l, r] \cap [L, R]$ 是否合法，这似乎不太好办。

实际上有一个投机取巧的办法，如果 $[l, r] \not\subseteq [L, R]$，同时交集非空，则交集一定是 $[L, R]$ 的前缀或后缀，因此只需对每个询问的求最长合法前后缀。以前缀为例，注意对任何 $L$ 来说，$x_{L, r}$ 至多有 $\log V$ 段，而且对于两个按位或相同的前缀，更长的显然更容易合法，因此实际上只需要检验 $\log V$ 个前缀的合法性。

具体实现上，在预处理 $k$ 对应的 $[l, r]$ 时，可以从小到大枚举，同时记录 $lst_i$ 表示上一次出现二进制下第 $i$ 位为 $1$ 的位置，可以同时求出 $l$ 和 $l'$，这里 $l'$ 指的是最大的满足 $x_{l', k-1} = a_k$ 的位置，同理可以求出 $r$ 和 $r'$，$l'$ 和 $r'$ 可以用来快速判断给定 $l, r, k$ 时一个区间是否合法。

同时，预处理每个 $L$ 对应的 $x_{L, r}$ 有哪些段，这可以通过 $L+1$ 时的分段情况来递推，注意每一段要顺带记录一下等于区间按位或的值的位置。

对于一组询问，利用预处理的信息求出最长合法前后缀，再跑一遍二位偏序求出完全包含的最长合法串。

时间复杂度 $O(n \log nV)$，空间复杂度 $O(n + \log V)$。

#### 代码

~~我就是为了这碟醋包了这盘饺子。~~

一些代码中的细节是，树状数组交换了修改和查询以实现单点修改求后缀 $\max$ 而不是求前缀 $\max$，以及为了避免可能出现的对 $a_k = 0$ 的情况的分讨，直接在一开始令 $a_i \gets 2a_i + 1$。

```cpp
#include <algorithm>
#include <cstdio>
#include <cstring>
#include <utility>
#include <vector>
#define FILEIO(filename) (freopen(filename ".in", "r", stdin), freopen(filename ".out", "w", stdout))
typedef long long ll;
typedef unsigned long long ull;
using std::vector, std::pair;
class Main
{
    private:
    int n, q;
    vector<int> a, lim[2];
    vector<vector<int>> pt;
    vector<vector<pair<int, int>>> qry;
    struct Bit : public vector<int>
    {
        using vector<int>::vector;
        void update(int x, int v)
        {
            for (++x; x; x &= x - 1)
                (*this)[x] = std::max((*this)[x], v);
            return;
        }
        int query(int x)
        {
            int res = 0;
            for (++x; x < (int)size(); x += x & -x)
                res = std::max(res, at(x));
            return res;
        }
    } T;
    bool check(int l, int r, int k)
    {
        return r - l <= 1 || lim[0][k] >= l || lim[1][k] < r;
    }
    vector<int> fix(vector<int> id)
    {
        vector<int> res;
        int sum = 0;
        for (int i = (int)id.size() - 1; i >= 0; --i)
        {
            int x = id[i];
            if (x < 0 || x >= n || (sum | a[x]) > sum || (sum == a[x] && (res.empty() || a[res.back()] < sum)))
                res.push_back(x);
            if (x >= 0 && x < n)
                sum |= a[x];
        }
        std::reverse(res.begin(), res.end());
        return res;
    }
    void init(void)
    {
        lim[0].resize(n), lim[1].resize(n);
        vector<int> el(n), lst(31, -1);
        for (int i = 0; i < n; ++i)
        {
            lim[0][i] = i;
            for (int j = 0; j < 31; ++j)
                if((a[i] >> j) & 1)
                    lim[0][i] = std::min(lim[0][i], lst[j]), lst[j] = i;
                else
                    el[i] = std::max(el[i], lst[j] + 1);
        }
        lst = vector<int>(31, n);
        pt.resize(n + 1);
        for (int i = n - 1; i >= 0; --i)
        {
            int er = n;
            lim[1][i] = i;
            for (int j = 0; j < 31;++j)
                if((a[i] >> j) & 1)
                    lim[1][i] = std::max(lim[1][i], lst[j]), lst[j] = i;
                else
                    er = std::min(er, lst[j]);
            if(check(el[i], er, i))
                pt[er].push_back(el[i]);
        }
        return;
    }

    public:
    void solve(void)
    {
        scanf("%d%d", &n, &q);
        a.resize(n);
        for (int i = 0; i < n; ++i)
            scanf("%d", &a[i]), a[i] = (a[i] << 1) | 1;
        init();
        qry.resize(n + 1);
        for (int i = 0, l, r; i < q; ++i)
        {
            scanf("%d%d", &l, &r), --l;
            qry[l].push_back({r, i});
            qry[r].push_back({l, i});
        }
        vector<int> ans(q), now({-1});
        T.resize(n + 1);
        for (int i = 1; i <= n; ++i)
        {
            now.push_back(i - 1);
            now = fix(now);
            for (int l : pt[i])
                T.update(l, i - l);
            for (auto [l, id] : qry[i])
                if (l < i)
                {
                    ans[id] = std::max(ans[id], T.query(l));
                    int sum = 0;
                    for (int j = (int)now.size() - 1; j > 0 && now[j] >= l; --j)
                    {
                        sum |= a[now[j]];
                        if (sum == a[now[j]])
                        {
                            int tmp = std::max(l, now[j - 1] + 1);
                            if (check(tmp, i, now[j]))
                                ans[id] = std::max(ans[id], i - tmp);
                        }
                    }
                }
        }
        now = {n};
        for (int i = n - 1; i >= 0; --i)
        {
            now.push_back(i);
            now = fix(now);
            for (auto [r, id] : qry[i])
                if (r > i)
                {
                    int sum = 0;
                    for (int j = (int)now.size() - 1; j > 0 && now[j] < r; --j)
                    {
                        sum |= a[now[j]];
                        if (sum == a[now[j]])
                        {
                            int tmp = std::min(r, now[j - 1]);
                            if (check(i, tmp, now[j]))
                                ans[id] = std::max(ans[id], tmp - i);
                        }
                    }
                }
        }
        for (int x : ans)
            printf("%d\n", x);
        return;
    }
};
int main(void)
{
    int Test, Sub;
    scanf("%d%d", &Test, &Sub);
    while (Test--)
    {
        Main prog = {};
        prog.solve();
    }
    return 0;
}
```
