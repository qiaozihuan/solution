注意到，只有形如 `hi...hihe` 或者是 `hi..his` 才会变长，并且规律比较明显。现对单个这样的串考虑，设它为 `hi...hihe` 且长度为 $2l$。

一个例子：
```
hihihihe
hihihishe (+1)
hihihershe (+1)
hihishersshe (+2)
hihersherssshe (+2)
hishersshersssshe (+3)
hershersssherssssshe (+3)
shersshersssshersssssshe (+4)
...
```

在前 $2l$ 步内斜率隔 $2$ 加一，后面斜率稳定在 $l$。

因此我们可以用等差数列 sgt 在 $O(n\log n + q\log^2n)$ 的复杂度内查出某个位置在某个时间位于哪一个串，并且位于第几位。

接下来考虑怎么求某个位置某个时间的值。其实只用分两步：先判断是否在前面的 `hi` 内，然后判断以下串的第 $x$ 位是多少（设为 $c(\mathit{pos}, \mathit{ofs}, x)$）：

$$
\underbrace{\texttt{ss..s}}_{\mathit{pos}}\texttt{her}\underbrace{\texttt{ss..s}}_{\mathit{ofs}}\texttt{her}\underbrace{\texttt{ss..s}}_{\mathit{ofs} + 2}\texttt{...}
$$

二分查询在哪个 $\texttt{hers}\dots$ 里面即可。

据说可以优化到单 $\log$，但是还算难写。

```cpp
#include <algorithm>
#include <iostream>
#include <vector>
using namespace std;

using ll = long long;

constexpr int MAXN = 200'005;
constexpr ll MAXX = 1e12l;

int n, q, m;

string s;

struct Seg
{
    /**
     * t = 1: hi...hihe
     * t = 2: hi...his
     * t = 3: other letters (don't become longer)
     */
    int t;
    int len;
    int st;
};
vector<Seg> v;

void parseS()
{
    int las = 0;
    for (int i = 1; i <= n; i++)
    {
        if (s[i] == 'e' && s[i - 1] == 'h')
        {
            int j = i - 1;
            while (j - 2 > las && s[j - 2] == 'h' && s[j - 1] == 'i')
            {
                j -= 2;
            }
            if (j > las + 1)
            {
                v.push_back(Seg{3, j - las - 1, las + 1});
            }
            v.push_back(Seg{1, i - j + 1, j});
            las = i;
        }
        else if (s[i] == 's')
        {
            int j = i;
            while (j - 2 > las && s[j - 2] == 'h' && s[j - 1] == 'i')
            {
                j -= 2;
            }
            if (j > las + 1)
            {
                v.push_back(Seg{3, j - las - 1, las + 1});
            }
            v.push_back(Seg{2, i - j + 1, j});
            las = i;
        }
    }
    if (las != n)
    {
        v.push_back(Seg{3, n - las, las + 1});
    }
}

struct Func
{
    ll k, b;

    inline Func &operator+=(const Func f)
    {
        k += f.k;
        b += f.b;
        return *this;
    }

    inline Func operator+(const Func f) const
    {
        return {k + f.k, b + f.b};
    }

    inline ll calc(ll p) const
    {
        return k * p + b;
    }

    inline operator bool() const
    {
        return k || b;
    }
};

struct Tree
{
    Func f;
    int ls, rs;
} t[MAXN << 6];
int idx = 0;
int rt[MAXN];

int add(int s, int l, int r, int ql, int qr, Func f)
{
    int p = ++idx;
    t[p] = t[s];
    if (ql <= l && r <= qr)
    {
        t[p].f += f;
        return p;
    }
    int mid = (l + r) >> 1;
    if (mid >= ql)
    {
        t[p].ls = add(t[s].ls, l, mid, ql, qr, f);
    }
    if (mid < qr)
    {
        t[p].rs = add(t[s].rs, mid + 1, r, ql, qr, f);
    }
    return p;
}

Func query(int p, int l, int r, int q)
{
    if (!p)
    {
        return {0, 0};
    }
    if (l == r)
    {
        return t[p].f;
    }
    int mid = (l + r) >> 1;
    if (mid >= q)
    {
        return t[p].f + query(t[p].ls, l, mid, q);
    }
    else
    {
        return t[p].f + query(t[p].rs, mid + 1, r, q);
    }
}

inline ll gLen(int rt, int t)
{
    return query(rt, 1, n, min(t, n)).calc(t);
}

inline char gshers(ll p, ll ofs, ll pres)
{
    if (p <= pres)
    {
        return 's';
    }
    p -= pres;
    ofs++;
    ll l = 0, r = 1e8;
    while (l < r)
    {
        ll mid = (l + r + 1) >> 1;
        if ((ofs + mid + 1) * mid >= p)
        {
            r = mid - 1;
        }
        else
        {
            l = mid;
        }
    }
    return " hers"[min(p - (ofs + l + 1) * l, 4ll)];
}

inline void solve(int Tid)
{
    cin >> n >> q;
    cin >> s;
    s = " " + s;
    v.clear();
    parseS();
    m = v.size();
    for (int i = 1; i <= m; i++)
    {
        rt[i] = rt[i - 1];
        if (v[i - 1].t == 1)
        {
            ll l = v[i - 1].len / 2 - 1, t = 1;
            ll len = v[i - 1].len;
            for (ll j = 1; j <= l; j++)
            {
                // j*t + b = len, b = len - j*t
                rt[i] = add(rt[i], 1, n, t, t + 1, {j, len - j * t});
                len += 2 * j;
                t += 2;
            }
            // (l + 1) * t + b = len
            rt[i] = add(rt[i], 1, n, t, n, {l + 1, len - (l + 1) * t});
        }
        else if (v[i - 1].t == 2)
        {
            ll l = (v[i - 1].len - 1) / 2, t = 1;
            ll len = v[i - 1].len;
            for (ll j = 0; j < l; j++)
            {
                rt[i] = add(rt[i], 1, n, t, t + 1, {j, len - j * t});
                len += 2 * j + 1;
                t += 2;
            }
            // l * t + b = len
            rt[i] = add(rt[i], 1, n, t, n, {l, len - l * t});
        }
        else if (v[i - 1].t == 3)
        {
            rt[i] = add(rt[i], 1, n, 1, n, {0, v[i - 1].len});
        }
    }
    while (q--)
    {
        ll k, x;
        cin >> k >> x;
        k++;
        int l = 1, r = m + 1;
        while (l < r)
        {
            int mid = (l + r) >> 1;
            if (gLen(rt[mid], k) < x)
            {
                l = mid + 1;
            }
            else
            {
                r = mid;
            }
        }
        if (l == m + 1)
        {
            cout << "0\n";
            continue;
        }
        ll dif = x - gLen(rt[l - 1], k);
        if (v[l - 1].t == 1)
        {
            if (k <= v[l - 1].len - 2)
            {
                int p = v[l - 1].len - (k + 1) / 2 * 2;
                if (p >= dif)
                {
                    cout << (dif % 2 ? 'h' : 'i') << '\n';
                }
                else
                {
                    cout << gshers(dif - p, (k + 1) % 2 + 1, (k + 1) % 2) << '\n';
                }
            }
            else
            {
                cout << gshers(dif, k - v[l - 1].len + 2, k - v[l - 1].len + 1) << '\n';
            }
        }
        else if (v[l - 1].t == 2)
        {
            if (k <= v[l - 1].len - 2)
            {
                int p = v[l - 1].len - 1 - k / 2 * 2;
                if (p >= dif)
                {
                    cout << (dif % 2 ? 'h' : 'i') << '\n';
                }
                else
                {
                    cout << gshers(dif - p, k % 2 + 1, k % 2) << '\n';
                }
            }
            else
            {
                cout << gshers(dif, k - v[l - 1].len + 2, k - v[l - 1].len + 1) << '\n';
            }
        }
        else if (v[l - 1].t == 3)
        {
            cout << s[v[l - 1].st + dif - 1] << '\n';
        }
    }
}

int main()
{
    ios::sync_with_stdio(0);
    cin.tie(0);
    int Tid, t;
    cin >> Tid >> t;
    while (t--)
    {
        solve(Tid);
    }
    return 0;
}
```
