大力分讨。

首先我们要写出暴力的程序，然后尝试总结一些性质。

:::info[暴力]
```cpp
bool stamem;

#include <iostream>
#include <vector>
#include <queue>
#include <map>
using namespace std;

map<vector<int>, int> mp;

bool endmem;

void bfs(int s)
{
    vector<int> v{s};
    mp[v] = 0;
    queue<vector<int>> q;
    q.push(v);
    while (!q.empty())
    {
        vector<int> f = q.front();
        q.pop();
        for (size_t i = 0; i < f.size(); i++)
        {
            if (f[i] < 2)
            {
                continue;
            }
            for (size_t j = 0; j < f.size() + 2; j++)
            {
                if (i == j)
                {
                    continue;
                }
                for (size_t k = 0; k < f.size() + 2; k++)
                {
                    if (i == k || j == k)
                    {
                        continue;
                    }
                    vector<int> nf = f;
                    nf.push_back(0);
                    nf.push_back(0);
                    nf[i] -= 2, nf[j]++, nf[k]++;
                    sort(nf.begin(), nf.end(), greater<int>());
                    while (!nf.empty() && !nf.back())
                    {
                        nf.pop_back();
                    }
                    if (!mp.count(nf))
                    {
                        mp[nf] = mp[f] + 1;
                        q.push(nf);
                    }
                }
            }
        }
    }
}

int query(vector<int> v)
{
    sort(v.begin(), v.end(), greater<int>());
    if (!mp.count(v))
    {
        int s = 0;
        for (int i : v)
        {
            s += i;
        }
        bfs(s);
    }
    return mp.count(v) ? mp[v] : -1;
}

#define MAXN 300005

int n, q;

int a[MAXN];

void solve()
{
    cin >> n >> q;
    for (int i = 1; i <= n; i++)
    {
        cin >> a[i];
    }
    while (q--)
    {
        int l, r;
        cin >> l >> r;
        cout << query(vector<int>(a + l, a + r + 1)) << '\n';
    }
}

int main()
{
#ifdef OFFLINE
    fprintf(stderr, "%.3fMiB\n", abs(&stamem - &endmem) / 1048576.);
#endif
    int t;
    cin >> t;
    while (t--)
    {
        solve();
    }
    return 0;
}

```
:::

一个性质是，答案是 `-1` 当且仅当 $r = l + 1$，且两个 $a_i$ 一个是 $1$，一个是 $2$。这个可以通过枚举所有 $\sum a_i = S$ 的情况，看看可以达到的情况数是否为 $S$ 的划分数。

然后讨论 $r = l + 1$ 的情况。设两个 $a_i$ 为 $u, v$，其中 $u \lt v$，则可以得到以下表格：

```
   1 2  3 4 5 6 7 8 9 10
1  1 -1 3 4 5 5 5 5 5 5
2    2  3 4 4 4 4 4 4 4
3       3 3 3 3 3 3 3 3
4         4 5 5 5 5 5 5
5           5 5 5 5 5 5
6             6 6 6 6 6
7               7 7 7 7
8                 8 8 8
9                   9 9
10                    10
```

显然，只需要把 $u = 1, 2, 4$ 特判掉，其他输出 $u$ 即可。

接下来默认 $r \ge l + 2$。

---

考虑这样一个问题：假设至少有三个非空箱子，我们已经固定了最后把泡面放到了哪个箱子，其他箱子的和为 $s$，最大值为 $m$。我们要多少次才能把这 $s$ 个泡面都移动到当前箱子呢？

如果 $s$ 为偶数，答案至少为 $\frac{s}{2}$。

如果 $s$ 为奇数，则我们要先将目标盒子的一个泡面拿到 $s$ 里面使得 $s$ 变为奇数。因此此时答案至少为 $\frac{s + 3}{2}$。

对于最大值，显然每次操作只能让它减 $1$，因此答案还至少为 $m$。

因此这个问题可以 $O(1)$ 解决。

---

那么我们要选择最终放到哪个箱子。最终的箱子应当本来就尽量多，所以猜测我们只会选择最大值或严格次大值。

最大值肯定能作为一个备选答案。考虑什么时候有别的值比最大值优。设最大值、另外一个值对应的 $s, m$ 分别为 $s_1, s_2, m_1, m_2$。则有 $m_1 \le m_2$，$s_1 \le s_2$。因此如果另外一个值更优，需要在 $s$ 上更优。

显然需要 $s_1$ 是奇数且 $s_2$ 是偶数，且 $s_1 = s_2 - 1$，才可能满足 $\frac{s_1 + 3}{2} \gt \frac{s_2}{2}$。

因此另一个备选答案只能是严格次大值。

---

至于构造，如果 $s$ 是偶数，那么每次选择剩余数的最大值、次大值放入目标桶即可。

如果 $s$ 是奇数，那么第一次选择目标桶和最大值，放入最小值的桶即可。

---

至于实现，我们只需维护区间最大值、次大值、严格次大值即可。复杂度单 $\log$。

:::success[代码]
```cpp
bool stamem;

#include <iostream>
using namespace std;

#define MAXN 300005

using ll = long long;

int n, q;

ll a[MAXN], sa[MAXN];

struct Tree
{
    ll mx, se, sr;

    Tree operator+(const Tree &b) const
    {
        Tree res = {mx, se, 0};
        if (b.mx > mx)
        {
            res.mx = b.mx;
            res.se = max(mx, b.se);
        }
        else
        {
            res.se = max(se, b.mx);
        }
        res.sr = max(res.mx == mx ? sr : mx, res.mx == b.mx ? b.sr : b.mx);
        return res;
    }
} t[MAXN << 2];

#define ls (p << 1)
#define rs (p << 1 | 1)

void pushup(int p)
{
    t[p] = t[ls] + t[rs];
}

void build(int p, int l, int r)
{
    if (l == r)
    {
        t[p] = {a[l], 0, 0};
        return;
    }
    int mid = (l + r) >> 1;
    build(ls, l, mid);
    build(rs, mid + 1, r);
    pushup(p);
}

Tree query(int p, int l, int r, int ql, int qr)
{
    if (ql <= l && r <= qr)
    {
        return t[p];
    }
    int mid = (l + r) >> 1;
    Tree res{};
    if (mid >= ql)
    {
        res = res + query(ls, l, mid, ql, qr);
    }
    if (mid < qr)
    {
        res = res + query(rs, mid + 1, r, ql, qr);
    }
    return res;
}

void solve()
{
    cin >> n >> q;
    for (int i = 1; i <= n; i++)
    {
        cin >> a[i];
        sa[i] = a[i] + sa[i - 1];
    }
    build(1, 1, n);
    while (q--)
    {
        int l, r;
        cin >> l >> r;
        if (l == r)
        {
            cout << "0\n";
            continue;
        }
        if (r == l + 1)
        {
            ll u = a[l], v = a[r];
            if (u > v)
            {
                swap(u, v);
            }
            if (u == 1)
            {
                if (v == 2)
                {
                    cout << "-1\n";
                    continue;
                }
                cout << min<ll>(v, 5) << '\n';
                continue;
            }
            if (u == 2)
            {
                cout << min<ll>(v, 4) << '\n';
                continue;
            }
            if (u == 4)
            {
                cout << min<ll>(v, 5) << '\n';
                continue;
            }
            cout << u << '\n';
            continue;
        }
        Tree cur = query(1, 1, n, l, r);
        ll su = sa[r] - sa[l - 1];
        ll sum = su - cur.mx;
        ll res = max(cur.se, (sum + 1) / 2 + (sum & 1));
        cur.se = cur.mx;
        cur.mx = cur.sr;
        sum = su - cur.mx;
        res = min(res, max(cur.se, (sum + 1) / 2 + (sum & 1)));
        cout << res << '\n';
    }
}

bool endmem;

int main()
{
#ifdef OFFLINE
    fprintf(stderr, "%.3fMiB\n", abs(&stamem - &endmem) / 1048576.);
#endif
    ios::sync_with_stdio(0);
    cin.tie(0);
    int t;
    cin >> t;
    while (t--)
    {
        solve();
    }
    return 0;
}

// 1 X 3 4 5 5 5 5 5 5
// . 2 3 4 4 4 4 4 4 4
// . . 3 3 3 3 3 3 3 3
// . . . 4 5 5 5 5 5 5
// . . . . 5 5 5 5 5 5
// . . . . . 6 6 6 6 6
// . . . . . . 7 7 7 7
// . . . . . . . 8 8 8
// . . . . . . . . 9 9
// . . . . . . . . . T
:::

:::warning[小插曲]
上述代码在我本地需要花费十秒才能运行完，但是洛谷直接过了。

我把读入换成了 `fread` 快读，在本地就只需要一秒了，但是洛谷上只快了 `200ms` 都不到。
:::
